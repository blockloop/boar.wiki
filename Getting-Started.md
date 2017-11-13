Boar is a structured HTTP micro framework. While the following structure is recommended, it is certainly not required. 

```
.
├── main.go
├── clients/
├── middleware/
├── store/
└── handlers/
    └── factory.go
```

`main.go` - this is where you setup your application. The amount of setup you keep in main is up to you. Some like to use `func main()` as the setup orchestrator and others like to abstract it into another package. 


`clients/` - this is where you would put your external client implementations. If you are interacting with an external service then you should wrap that with your own interface and place the implementation here. 

`middleware` - this is where you will keep your custom http middleware for Boar. 

`store/` - this is where you would put your datastore interfaces. I recommend creating an interface for all of your databases. If you have a database that you use to store Users then you should have a Users interface with funcs like `GetUserByID(id uint64)`, etc. This keeps the datastore invisible to the rest of the application and allows you to inject datastores for testing. If your application is relatively small then use one store and call it `Store`, [monolith first](https://www.martinfowler.com/bliki/MonolithFirst.html) style. Once you've outgrown a single store then break them into smaller pieces if necessary.

`handlers/` - this is where you will keep your HTTP handlers. Each handler should have it's own file. For Boar, each handler will be it's own _private_ struct. 

`handlers/factory.go` - Boar uses a [factory pattern](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)) for creating handlers. Each HTTP request uses an new instance of your handler for isolation purposes. Your factory will expose a function for each handler.