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

