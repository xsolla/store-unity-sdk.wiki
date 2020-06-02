## Contents
- [Overview](#Overview)
- [Integration](#integration)
- [Demo](#demo)
- [Installing the Plugin](#installing-the-plugin)
- [Setting Up the Plugin](#setting-up-the-plugin)
- [Setting up Events Processing and SDK Methods](#setting-up-events-processing-and-sdk-methods)


## Overview
Xsolla Login Unity SDK is used to integrate [Xsolla Login API](https://developers.xsolla.com/api/v2/login/) methods with apps based on [Unity](https://unity.com/).

Main features:
*   authentication via login and password
*   signup
*   email confirmation
*   password reset
*   sign-in via Steam session_ticket
*   cross-platform account linking. To enable this feature, please email the Xsolla integration team ([integration@xsolla.com](mailto:integration@xsolla.com)).

The solution is used for:
*   storing user data on the Xsolla's side
*   authenticating via email/username and password
*   authenticating via Steam


## Integration

Before using the plugin, you need to set up Login in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk). For the integration you will need **Login ID** found in **Login settings** > **Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.

To integrate the Login Unity SDK:
1. Set up Login in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk):
    1. Create a new Login project and specify a **Login name**.
    2. Go to **General settings** > **URL** block.
    3. Specify the **Callback URL** to redirect the user to after authentication (optional).
2. Go to **Project settings > Integration settings**.
3. Switch **Store API Methods Integration** on by clicking the toggle.
4. [Install](#Installing-the-Plugin) and [set up](#Setting-Up-the-Plugin) the plugin for your Unity project.


## Demo

The integration demo is available in the **Assets > Xsolla > Demo > LoginDemo > Scenes** folder. You can use it as an example.
By default, the demo uses the Xsolla **Login ID** of a pre-set Publisher Account project.

Please note that the correct work of the demo scene is provided for the [latest versions of Unity](https://github.com/xsolla/store-unity-sdk/blob/master/README.md#system-requirements).

Default values for the Login Demo Scene:
*   login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
*   username: xsolla
*   email: support@xsolla.com
*   password: xsolla

Follow the [[instructions|How-to-Try-Account-Linking-in-Demo]] to try the account linking feature.
## Installing the Plugin

Xsolla Login Unity SDK is available via the [Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/xsolla-in-game-store-unity-asset-145141) and [Github repository](https://github.com/xsolla/store-unity-sdk).

To install the plugin via the Unity Asset Store:
1. Open the Unity Editor.
2. Enter an existing project (or create a new one).
3. Click **Window > Asset Store** in the main menu.
4. Log in to the Asset Store using your Unity account details if needed.
5. In the store search for the [Xsolla in-game Store Unity Asset](https://assetstore.unity.com/packages/tools/integration/xsolla-in-game-store-unity-asset-145141).
6. Click the **Download** or **Import** button to download the asset.

To install the plugin via Github repository:
1. Clone or download the  Xsolla Store plugin for Unity repository on [Github](https://github.com/xsolla/store-unity-sdk).
2. Add a folder with the Xsolla Store plugin for Unity to your Unity project.


## Setting Up the Plugin

To set up the plugin:
1. Go to your Unity project.
2. Click **Window > Xsolla > Edit Settings** in the main menu. In the Inspector window, fill in the **Login ID** found in **Publisher Account > Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format. Set up [other parameters](#Login-SDK-Settings) if needed.
3. Launch the scene of the game.
4. Customize the integration demo settings if needed:
    1. Customize the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
    2. Set up [events processing and SDK methods](#Setting-up-Events-Processing-and-SDK-Methods).


### Login SDK Settings


|Parameter name|Description|
|:-------------------|:-------------|
|Login ID|**Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier") format from your Publisher Account. **Required**.|
|Enable proxy?|Whether the proxy server will be used.|
|Callback URL|URL to redirect the user to after registration/authentication/password reset. Must be identical to **Callback URL** specified in Publisher Account in **Login settings**.<br>**Note:** Required if there are several Callback URLs.|



## Setting up Events Processing and SDK Methods


SDK methods can be accessed via the Instance property of the XsollaStore class which implements a singleton pattern.


Store Unity SDK provides the following groups of methods:
* [Basic registration and authorization](#Basic-Registration-and-Authentication)
* [Cross authorization](#Cross-authorization)
* [User’s attributes](#User’s-attributes)


### Basic Registration and Authentication

<details>
<summary><strong>User Registration</strong></summary>


Method name in [documentation](https://developers.xsolla.com/login-api/jwt/jwt-register/): `Register`.


Call the “Registration” method to register a new user.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|username<br>**Required**|string|Username for a new account.|
|password <br>**Required**|string|Password for a new account.|
|email<br>**Required**|string|Email for verification.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for registration of a new user is successfully completed.|
|onError <br>**Optional**|Callback triggered when an error occurs during the purchase of the cart content. See the error description for more details.|
</details>

<details>
<summary><strong>User Authentication</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/jwt/auth-by-username-and-password/): `Auth by Username and Password`.


Call the “SignIn” method to authenticate a user.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|username<br>**Required**|string|Username of the user.|
|password<br>**Required**|string|Password of the user.|
|rememberUser<br>**Required**|string|Whether the user agrees to save the authentication data. Default is ‘false’.|




Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for user authentication is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|
</details>

<details>
<summary><strong>Reset Password</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/login-api/general/reset-password/): `Reset password`.


Call the “ResetPassword” method to reset a password. A new password will be sent to the user email.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|username<br>**Required**|string|Username for a new account.|



Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for password reset is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|
</details>


### Cross-authentication

<details>
<summary><strong>Steam Authentication</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/login-api/jwt/cross-auth/): `Cross-auth`.


Call the “SteamAuth” method to authenticate a user via Steam `sessionTicket`.

**Note:** this method does not work “out the box” yet. If you want to use this method:
*   Contact the support team at [support@xsolla.com](mailto:support@xsolla.com).
*   Read all comments in the code for this method.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|appId<br>**Required**|string|Your application Steam AppID.|
|sessionTicket<br>**Required**|string|Requested user's session_ticket by SteamAPI.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the user authentication is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|
</details>


### User’s Attributes

<details>
<summary><strong>Getting User’s Attributes</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/attributes/get-user-attributes-from-client/): `Get User's Attributes from Client`.


Call the “GetUserAttributes” method to obtain user attributes.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|attributeKeys<br>**Required**|List \<string\>|Attributes names list.|
|userId<br>**Required**|string|Login user ID.|




Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the user attributes are successfully obtained. It sends the List&lt;UserAttribute> with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|
</details>

<details>
<summary><strong>Create or Update User's Attributes</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/login-api/attributes/update-users-attributes-from-client/): `Update User's Attributes from Client`.


Call the “UpdateUserAttributes” method to create or update user attributes.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|attributeKeys<br>**Required**|List \<UserAttribute\>|Attributes list.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request is successfully processed.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|

</details>

<details>
<summary><strong>Remove User's Attributes</strong>
</summary>



Method name in [Documentation](https://developers.xsolla.com/login-api/attributes/update-users-attributes-from-client/): `Update User's Attributes from Client`.


Call the “RemoveUserAttributes” method to create or update user attributes.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|attributeKeys<br>**Required**|List \<string\>|Attributes names list.|

Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request is successfully processed.|
|onError<br>**Optional**|Callback triggered when an error occurs during request processing. See the error description for more details.|
</details>

