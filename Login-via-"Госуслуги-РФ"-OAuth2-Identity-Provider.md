## Register at ESIA
At first, you need go to http://esia.pro/integraciya_esia_kommers pass complete all organizational and technical steps to register account and receive Application ID, Secret Key and Certificate.

## Setup OpenAM

### System Properties
Setup your system properties.

|Property| Value|
|--------|------|
|org.forgerock.openam.authentication.modules.oauth2.service.esia.Signer.keyPath| path to secret key file, for example, __/etc/openam/openam.key__|
|org.forgerock.openam.authentication.modules.oauth2.service.esia.Signer.certPath| path to certificate, for example, __/etc/openam/openam.crt__|

### Legacy UI
Login into console. Goto __Access Control__ then select target realm. Goto __Authentication__
#### Create Authentication Module
Under section __Module Instances__ create new __Authentication Module__.
Enter new module instance name, for example __esia__. Authentication module type is __OAuth 2.0 / OpenID Connect__

Then select module, you've just created from module list and enter following settings:
_(for production use  https://esia.gosuslugi.ru instead https://esia-portal1.test.gosuslugi.ru)_:

|Setting|Value|
|-------|-----|
|Client Id| Your Application Id |
|Client Secret| Your Application Id|
|Authentication Endpoint URL| https://esia-portal1.test.gosuslugi.ru/aas/oauth2/ac |
|Access Token Endpoint URL | https://esia-portal1.test.gosuslugi.ru/aas/oauth2/te |
|User Profile Service URL | https://esia-portal1.test.gosuslugi.ru/rs/prns |
|Scope | _Here you should enter scope, ESIA  [documentation](http://minsvyaz.ru/ru/documents/4243/)_ for example __fullname birthdate gender__ |
|OAuth2 Access Token Profile Service Parameter name| access_token|
|Proxy URL| _[Your OpenAM URL]/oauth2c/OAuthProxy.jsp_ for example: https://openam.example.com/openam/oauth2c/OAuthProxy.jsp |
|Account Provider|org.forgerock.openam.authentication.modules.common.mapping.DefaultAccountProvider|
|Account Mapper|org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper|
|Account Mapper Configuration|oid=uid|
|Attribute Mapper| org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper |
|Attribute Mapper Configuration| Attribute configuration that will be used to map the user info obtained from the OAuth 2.0 Provider to the local user data store in the OpenAM. Example: <br> oid=uid<br>remote-json=sn |
|Custom Properties|Here you can set settings if you want to get user organization info<br>esia-org-scope - scope for organization  org_shortname org_fullname [esia-org-info-url] - endpoint for organization https://esia-portal1.test.gosuslugi.ru/rs/orgs/|

You can setup remaining attributes on your own, depending your authentication process requirement and press __Save__ and then __Back to Authentication__

#### Create Authentication Chain
Under section __Authentication Chaining__ create new Authentication Chain, enter its name, for example, __esia__ and add recently created module __esia__

Your authentication chain should look like this:

|Instance|Criteria|Options|
|--------|--------|-------|
|facebook|Required|&nbsp;|

### Test your Authentication Chain
Goto [Your OpenAM URL]/UI/Login?org=[your org]&service=[facebook auth chain], for example, http://example.openam.com/openam/UI/Login?org=/&service=esia and you should see ESIA authentication dialog
