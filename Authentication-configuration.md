# Authentication 
The API framework contains currently the following authentications.

## 1. Provide username and password

The most common scenario is to provide username and password configuration with your application.

**Sample**

``` c#
var sample = new ApiWrapper()
    .SetBaseUrl("http://testingendpoint/api/")
	.SetBasicAuthentication("username", "password")

```

## 2. Ready to pass into the authentication header
In order to provide the authentication, you will have already generated an authentication header.
The intention for usage is to generate and store authentication information outside of the application, like an Azure Key Vault without any interaction.

**Sample**
``` c#
var sample = new ApiWrapper()
    .SetBaseUrl("http://testingendpoint/api/")
    .SetBasicAuthentication("Basic VGVBaRRlD3Q6bkQ2NGxXVjZraDAw")
```
### Replacing authentication encryption implementation

If there is a need to update the implementation for encryption the method **OverrideUserAuthenticationEncryption** can be used.

```c#
      var sample = new ApiWrapper()
                .OverrideUserAuthenticationEncryption(new TestEncryption())
                .SetBasicAuthentication("user", "password");
```