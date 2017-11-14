Handlers in Boar are structs. Each new HTTP request creates a new instance of the struct using the factory pattern for isolation purposes. A Boar Handler is an interface. There are no requirements for the handler other than `Handle(boar.Context) error`. HTTP Handlers are where Boar shines. Many things are provided out of the box.

1. JSON Body parsing
1. Query string parsing
1. URL Path parameter parsing

To take advantage of these features you create a field on your handler. 

1. `Body` field will be filled with the JSON body of the HTTP request (if present)
1. `Query` field will be filled with query string parameters
1. `URLParams` field will be filled with path parameters provided during route registration

## Example

```go
type listUsers struct {
    Query struct {
        Page    int
        PerPage int
    }
}

func (h *listUsers) Handle(c boar.Context) error {
    c.WriteJSON(http.StatusOK, boar.JSON{
        "QuerySent": h.Query,
    })
}
```

Handle is only executed when a valid request is received. If non integer values are sent for Page and PerPage then Boar will automatically respond with a 400 status code indicating the issue. 

`Body` and `URLParams` both work the same way as Query. 

```
curl -D /dev/stderr http://localhost:3000/?Page=1&PerPage=10

HTTP/1.1 200 OK
Content-Type: application/json
Date: Tue, 14 Nov 2017 02:24:32 GMT
Content-Length: 58

{
    "QuerySent": {
      "Page": 1,
      "PerPage": 10
    }
}
```

```
curl http://localhost:3000/?Page=abcd&PerPage=1a

HTTP/1.1 400 Bad Request
Content-Type: application/json
Date: Tue, 14 Nov 2017 02:24:32 GMT
Content-Length: 129

{
  "errors": {
    "query": [
      "abcd is not a valid int for Page",
      "abcd is not a valid int for PerPage"
    ]
  }
}

```

## Validation

Lets say you want to limit the values for your field. Boar comes with [govalidator](https://github.com/asaskevich/govalidator/tree/v7). Body, Query, and URLParams are all run through govalidator when they are present. Any validation issues are also sent back to the client with 400 status code


```go
type listUsers struct {
    Query struct {
        Name    string `valid:"alpha,required"`
    }
}
```

```
curl http://localhost:3000/?Name=1234

HTTP/1.1 400 Bad Request
Content-Type: application/json
Date: Tue, 14 Nov 2017 02:24:32 GMT
Content-Length: 129

{
  "errors": {
    "query": [
      "Name: 1234 does not validate as alpha"
    ]
  }
}
```

```
curl http://localhost:3000/

HTTP/1.1 400 Bad Request
Content-Type: application/json
Date: Tue, 14 Nov 2017 02:24:32 GMT
Content-Length: 129

{
  "errors": {
    "query": [
      "Name: non zero value required"
    ]
  }
}
```