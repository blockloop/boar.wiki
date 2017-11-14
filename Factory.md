Registering routes with Boar is similar to HTTP frameworks, but instead of a HandlerFunc you provide a HandlerProviderFunc. A HandlerProviderFunc is a func that takes a boar.Context and provides a HandlerFunc. 

Why?

HTTP Handlers often require two kinds of information: constant and variable. Constant values are values that are steady throughout the lifecycle of the application such as database connections, gRPC clients, HTTP clients, etc. These are created based on some configuration provided at startup and are passed around through the application.

Variable values are often based on request information. Variable values include things like loggers and authentication. Authentication must be parsed from the request and often passed along to the handler. Many times this adds another parameter to the handler func via some wrapper. 

Boar does not pretend to know every version of constant and variable values, nor does it pretend to be able to provide options for feeding this information to handlers. This is why Boar uses a [Factory Pattern](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)). When you register a route with boar you provide it with a func that will be used to _build_ the handler upon receiving an HTTP request.

## Example

```go
type myFactory struct {}

func (f *myFactory) CreateUserHandler(c boar.Context) (boar.Handler, error) {
    user, err := auth.ParseFromRequest(c.Request())
    if err != nil {
        return nil, err
    }
    if user == nil {
        return nil, boar.ErrUnauthorized
    }
    
    // create contextual logging for the handler
    ll := log.WithFields(log.F{
        "request.id": uuid.New(),
        "user.id": user.ID,
    })

    return &createUser{
        auth: auth, // pass the auth information to the handler
        log: ll,
    }, nil
}
```

Next: [Router](https://github.com/blockloop/boar/wiki/Router/)
