Monaco offers a variety of options for generating a solution.
For listing a quick and brief list of these options, you can always run the command line:

`dotnet new monaco-solution -h`

Which will return the following output:

    Monaco Solution Template (C#)
    Author: One Beyond
    Description: Solution template for .NET projects
    Options:
      -e|--excludecommon                Exclude all the Common.* projects from the solution generated
                                        bool - Optional
                                        Default: false
    
      -in|--includeFilesSupport         Include support for Azure BlobStorage and file handling structure
                                        bool - Optional
                                        Default: false
    
      -p:i|--includeMassTransitSupport  Include support for MassTransit and integration events
                                        bool - Optional
                                        Default: false
    
      -p:in|--includeApiGateway         Include API Gateway project with YARP implementation
                                        bool - Optional
                                        Default: false
    
      -d|--disableAuth                  Disable Authentication and Authorization implementation for the solution
                                        bool - Optional
                                        Default: false
    
      --includeKeycloakConfig           Include Keycloak JSON configuration file for generating new realm
                                        bool - Optional
                                        Default: false
    
      -k|--keycloakRealm                Name to be used for the generated Keycloak Realm configuration
                                        string - Optional
                                        Default: monaco-template


Below there's some detail about each of the options listed above.

- `--excludecommon` / `-e`

  This option will exclude all the `Common.*` projects from the solution generated and will only leave the specific implementation projects.

  Useful when the common libraries have been separated into another repository and you only need to implement a new solution with no common libraries.
	
  ![Common Projects Exclude](images/common-projects-exclude.png)
	
- `--includeFilesSupport` / `-in`

  This option will include a helper library project for simpler handling of the Azure Blob Storage files and will provide some structure for handling files through the app: Domain entities, Application features and API endpoints.

- `--includeMassTransitSupport` / `-p:i`

  This option will include support for setting up MassTransit on the Application and at the API configuration level in order to allow to send integration messages from this solution. A new library will also be included to expose the messages classes to publish via MassTransit.

  A default bus configuration will point to a local RabbitMQ broker when running in Development configuration, while in any other configuration (ie. Release), it will point towards an Azure Service Bus.
	
- `--includeApiGateway` / `-p:in`

  This option will include a web app project with an API Gateway that leverages YARP for its implementation.

  Useful if you need to have more than 1 API in your solution and you want to perform an easy implementation of an API Gateway.
	
- `--disableAuth` / `-d`

  This option will exclude all authentication and authorization configuration in the API project. It will also remove the HttpsRedirection from the middleware.
  
  Useful if you want to generate the API project for residing behind an API Gateway and you don't want to include the authentication/authorization overhead in the internal APIs (normally because the API GW will take care of that). It will also assume HTTPS termination by the API GW.

- `--includeKeycloakConfig`

  This option will include a default Keycloak configuration file in the solution with some pre-configured clients and permissions.

  Useful if you want to quickly setup the API with an identity provider like Keycloak.

- `--keycloakRealm` / `-k`
This option will set the Keycloak Realm name if the Keycloak configuration has been included by the previous parameter.
This helps customize the Keycloak configuration beyond its default values.
