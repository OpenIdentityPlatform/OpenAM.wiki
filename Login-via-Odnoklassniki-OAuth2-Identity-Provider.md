## Create Odnoklassniki Applicaton
Create Odnoklassniki application as described here https://apiok.ru/dev/app/create. After you create application you'll receive: Application ID, Application Key and Aplication Secret.

## Setup OpenAM
### Legacy UI
Login into console. Goto __Access Control__ then select target realm. Goto __Authentication__
#### Create Authentication Module
Under section __Module Instances__ create new __Authentication Module__.
Enter new module instance name, for example __facebook__. Authentication module type is __OAuth 2.0 / OpenID Connect__

Then select module, you've just created from module list and enter following settings:

|Setting|Value|
|-------|-----|
|Client Id| Your Odnoklassniki Application Id |
|Client Secret| Your Odnoklassniki Application Secret |
|Authentication Endpoint URL| https://connect.ok.ru/oauth/authorize |
|Access Token Endpoint URL | https://api.ok.ru/oauth/token.do |
|User Profile Service URL | https://api.ok.ru/api/users/getCurrentUser|
|Scope | _Here you should enter scope, according to Odnoklassniki  [documentation](https://apiok.ru/ext/oauth/permissions)_ for example __VALUABLE_ACCESS;LONG_ACCESS_TOKEN__ |
|OAuth2 Access Token Profile Service Parameter name| access_token|
|Proxy URL| _[Your OpenAM URL]/oauth2c/OAuthProxy.jsp_ for example: https://openam.example.com/openam/oauth2c/OAuthProxy.jsp |
|Account Provider|org.forgerock.openam.authentication.modules.common.mapping.DefaultAccountProvider|
|Account Mapper|org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper|
|Account Mapper Configuration|Attribute configuration that will be used to map the account of the user authenticated in the OAuth 2.0 Provider to the local data store in the OpenAM. Example: <br>id=facebook-id <br> email=mail|
|Attribute Mapper| org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper |
|Attribute Mapper Configuration| Attribute configuration that will be used to map the user info obtained from the OAuth 2.0 Provider to the local user data store in the OpenAM. Example: <br> last_name=sn<br>last_name=facebook-lname<br>email=mail<br>first_name=givenname<br>first_name=facebook-fname<br>name=cn<br>email=facebook-email<br>id=facebook-id |

You can setup remaining attributes on your own, depending your authentication process requirement and press __Save__ and then __Back to Authentication__

#### Create Authentication Chain
Under section __Authentication Chaining__ create new Authentication Chain, enter its name, for example, __facebook__ and add recently created module __facebook__

Your authentication chain should look like this:

|Instance|Criteria|Options|
|--------|--------|-------|
|facebook|Required|&nbsp;|

### Test your Authentication Chain
Goto [Your OpenAM URL]/UI/Login?org=[your org]&service=[facebook auth chain], for example, http://example.openam.com/openam/UI/Login?org=/&service=facebook and you should see facebook authentication dialog
