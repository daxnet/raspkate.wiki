There are two types of configuration in Raspkate:

- **Service Configuration**: The configuration used by the Raspkate service, which can be defined in app/web.config file. It is also applicable when the configuration object instance has been passed into the Raspkate service instance
- **Module Configuration**: This is the configuration for each Raspkate Module, which by convention is defined in the `settings.json` file under each module's root directory. This `settings.json` file contains the key-value pair contents in JSON format indicating the settings that would be used by the current module

## Service Configuration ##
Service configuration can either be specified in app/web.config file, or be given to the Raspkate service instance during its initialization in code. Following diagram illustrated the object hierarchy that represents the Raspkate service configuration.

![](https://raw.githubusercontent.com/wiki/daxnet/raspkate/img/ServiceConfiguration.png)

A Raspkate service configuration will consist of the following attributes and elements:

| Name    | Category      | Type                    | Mandatory | Comments                                                                                                                                                                                        |
|---------|---------------|-------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Prefix  | XML Attribute | String                  | Yes       | Represents the address on which HttpListener should listen to.For more information please refer to https://msdn.microsoft.com/en-us/library/system.net.httplistener.prefixes%28v=vs.110%29.aspx |
| Modules | XML Element   | ModuleElementCollection | Yes       | Defines the paths that will contain Raspkate modules.                                                                                                                                           |

The `ModuleElement` object shown in above diagram contains the following attributes:

| Name       | Type    | Mandatory | Comments                                                                                                                         |
|------------|---------|-----------|----------------------------------------------------------------------------------------------------------------------------------|
| Path       | String  | Yes       | Specifies the folder path in which the Raspkate modules will be contained.                                                       |
| IsRelative | Boolean | No        | Indicates whether the Path specifies the path that is relative to the root directory of Raspkate service. Default value is True. |

Following is a typical example of an app/web.config file which contains the definition for the Raspkate service configuration.

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
      <configSections>
        <section name="raspkateConfiguration" type="Raspkate.Config.RaspkateConfiguration, Raspkate"/>
      </configSections>
      <raspkateConfiguration xmlns="urn:Raspkate.Config" prefix="http://127.0.0.1:9023/">
        <modules>
          <add path="modules"/>
        </modules>
      </raspkateConfiguration>
    </configuration>

And the configuration can also be specified by code before the Raspkate service is initialized:

    var config = new RaspkateConfiguration { foo = bar }; // Specify your configuration options
	var service = new RaspkateServer(config); // Initialize the service instance
	service.Start(); // Start the service

The default implementation of the Raspkate service is using the `app.config` file. You may choose to use code initialization when you are going to work with Raspkate as a small embedded component of your application.

## Module Configuration ##

