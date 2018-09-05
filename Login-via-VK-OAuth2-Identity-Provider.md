## Create  Applicaton
Goto https://vk.com/apps?act=manage and create new VKontakte Application
Goto Application Setting. There will be your app App Id and App Secret.

## Setup OpenAM
### Legacy UI
Login into console. Goto __Access Control__ then select target realm. Goto __Authentication__
#### Create Authentication Module
Under section __Module Instances__ create new __Authentication Module__.
Enter new module instance name, for example __vkontakte__. Authentication module type is __OAuth 2.0 / OpenID Connect__

Then select module, you've just created from module list and enter following settings:

|Setting|Value|
|-------|-----|
|Client Id| Your VKontakte Application App Id |
|Client Secret| Your VKontakte Application App Secret |
|Authentication Endpoint URL| https://oauth.vk.com/authorize |
|Access Token Endpoint URL | https://oauth.vk.com/access_token |
|User Profile Service URL | https://api.vk.com/method/users.get |
|Scope | _Here you should enter scope, according to VKontakte  [documentation](https://vk.com/dev/permissions)_ for example __email__ |
|OAuth2 Access Token Profile Service Parameter name| access_token|
|Proxy URL| _[Your OpenAM URL]/oauth2c/OAuthProxy.jsp_ for example: https://openam.example.com/openam/oauth2c/OAuthProxy.jsp |
|Account Provider|org.forgerock.openam.authentication.modules.common.mapping.DefaultAccountProvider|
|Account Mapper|org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper|
|Account Mapper Configuration|Attribute configuration that will be used to map the account of the user authenticated in the OAuth 2.0 Provider to the local data store in the OpenAM. Example: <br>id=uid|
|Attribute Mapper| org.forgerock.openam.authentication.modules.common.mapping.JsonAttributeMapper |
|Attribute Mapper Configuration| Attribute configuration that will be used to map the user info obtained from the OAuth 2.0 Provider to the local user data store in the OpenAM. Example: <br> last_name=givenName <br> id=uid |

You can setup remaining attributes on your own, depending your authentication process requirement and press __Save__ and then __Back to Authentication__

#### Create Authentication Chain
Under section __Authentication Chaining__ create new Authentication Chain, enter its name, for example, __vkontakte__ and add recently created module __vkontakte__

Your authentication chain should look like this:

|Instance|Criteria|Options|
|--------|--------|-------|
|vkontakte|Required|&nbsp;|

### Test your Authentication Chain
Goto [Your OpenAM URL]/UI/Login?org=[your org]&service=[facebook auth chain], for example, http://example.openam.com/openam/UI/Login?org=/&service=vkontakte and you should see facebook authentication dialog
