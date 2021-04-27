| name                             | default value (if any) | usage                                                                                                     |
The messaging-services can be configured in your `application.properties` file. The following properties can be used:

|----------------------------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| daps.token.url                   |                        | URL where TokenManagerService tries to get a DAT from                                                     |
| daps.key.url.kid                 |                        | takes a map of DAPS JWKS URLs and KIDs, used as PublicKeys to check incoming DATs                         |
| shacl.validation                 | false                  | specifies if shacl validation of messages should be performed                                             |
| daps.mode                        |                        | which DAPS should be used (can be "orbiter" or "aisec")                                                   |
| configuration.path               |                        | path to a config.json file containing JSON-LD representation of a ConfigurationModel                      |
| configuration.keyStorePassword   |                        | password for the Keystore specified in ConfigurationModel                                                 |
| configuration.keyAlias           |                        | alias of the private key to be used by the Connector (for example for signing request when getting a DAT) |
| configuration.trustStorePassword |                        | password for the Truststore specified in ConfigurationModel                                               |