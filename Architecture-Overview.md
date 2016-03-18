It could be very helpful to be aware of the high level architecture of Raspkate, especially when you want to do some configuration and customization on Raspkate. If you are not interested in this, feel free to skip this chapter and go to the next one.

Following figure illustrated the high level architecture of Raspkate.


![High Level Architecture](https://raw.githubusercontent.com/wiki/daxnet/raspkate/img/ArchitectureOverview.png)

Generally Raspkate is built on top of .NET Framework, it consists of the Raspkate Server, which is implemented with .NET HttpListener, a bunch of modules that can handle HTTP requests, as well as a configuration file which contains the information determine how Raspkate Server would behave during its initialization and runtime execution processes. Each module can contain one or more handlers, they are responsible for handling different types of HTTP requests. Handlers can have its own settings, which by convention is defined in the `settings.json` file in a key-value style.

On top of Raspkate, there could be any type of mordern web browsers that communicate with Raspkate by sending HTTP requests and get get the result from HTTP responses.

To be more specific:

- **Raspkate Server**: This is the core component that provides the services
	- HTTP Listener: The .NET Framework HttpListener instance that accepts the request and delegates the execution to registered handlers
	- Modules: A bunch of registered modules that contain one or more handlers that can handle a particular type of HTTP request
	- Configuration: The configuration file or data for the Raspkate server
- **Modules**: A list of modules registered to the server that will hold a list of handlers that can be registered to the server and serve different types of HTTP requests
- **Configuration**: Configuration for the Raspkate service

Base on this architectural design:
- You can change the settings for each individual handler
- You can extend the modules to allow Raspkate to be able to handle different types of HTTP requests
- You can extend the Controllers to implement your own RESTful APIs

Anyway, let's start from next chapter to see how we could achieve the goals above.

