Boar has not reinvented any wheel here. For now, Boar uses [httprouter](https://github.com/julienschmidt/httprouter). `boar.NewRouter()` creates a wrapper around a new httprouter. Boar also allows you to create a new `boar.Router` with your own version of httprouter if you want to customize. 

Along with httprouter, boar.Router provides you the ability to add middleware via `Use(...)`. Middleware will be executed on all handlers.

## Examples

```go
r := boar.NewRouter()
r.Use(middlewares.Auth, middlewares.CSRF)
r.Get("/user/:id", factory.ListUserByID)
```


See the [godoc](https://godoc.org/github.com/blockloop/boar#Router) on Router for more details.