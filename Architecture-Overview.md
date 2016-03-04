It could be very helpful to be aware of the high level architecture of Raspkate, especially when you want to do some configuration and customization on Raspkate. If you are not interested in this, feel free to skip this chapter and go to the next one.

Following figure illustrated the high level architecture of Raspkate.


![High Level Architecture](https://raw.githubusercontent.com/wiki/daxnet/raspkate/img/ArchitectureOverview.png)

Generally Raspkate is built on top of .NET Framework, it consists of the Raspkate Server, which is implemented with .NET HttpListener, a bunch of handlers that can handle HTTP requests, as well as a configuration file which contains the information determine how Raspkate Server would behave during its initialization and runtime execution processes. Each handler can have one or more properties specified, they are key-value pairs defining additional parameters to be used by this particular handler. Properties can be configured in the Raspkate Servier's configuration file, which will be addressed in more detail in next chapters.

On top of Raspkate, there could be any type of mordern web browsers that communicate with Raspkate by sending HTTP requests and get get the result from HTTP responses.

To be more specific:

- **Raspkate Server**: This is the core component that provides the services
	- HTTP Listener: The .NET Framework HttpListener instance that accepts the request and delegates the execution to registered handlers
	- Handlers: A bunch of registered handlers that can handle a particular type of HTTP request
	- Configuration: The configuration file or data for the Raspkate server
- **Handlers**
	- File Handler: Handles HTTP requests that request for static files and returns the content of the file in an HTTP response
	- Controller Handler: Handles HTTP requests that request for a RESTful API execution. The execution result will be attached to an HTTP response in JSON format
- **Properties**: It is a list of key-value pairs that defines parameters to be used by a particular handler

Base on this architectural design:
- You can change the settings for each individual handler
- You can extend the handlers to allow Raspkate to be able to handle different types of HTTP requests
- You can extend the Controllers to implement your own RESTful APIs

Anyway, let's start from next chapter to see how we could achieve the goals above.

