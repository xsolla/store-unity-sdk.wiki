
Xsolla Login Unity SDK is used to integrate [Xsolla Login API](https://developers.xsolla.com/api/v2/login/) methods with apps based on [Unity](https://unity.com/).

Before using the asset, you need to set up Login in your Publisher Account. For the integration you will need **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.

Main features:
* Sign-in via login and password
* Signup
* Email confirmation
* Password reset

The solution works for:
* storing user data at Xsolla’s side
* authentication via email/username and password

To integrate Login Unity SDK:
1. Set up Login in your Publisher Account:
    1. Create a new Login and specify a Login name.
    2. Go to General settings > URL block.
    3. Specify the Callback URL to redirect the user to after authentication.
    4. Select the Xsolla storage in the User data storage block.
2. [Set up](#installing-and-setting-up-the-plugin) the asset for your Unity project.


## Demo

The integration demo is available in the **Assets > Xsolla > Demo** folder. You can use it as an example.

Default values for the Login Demo Scene:
* Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
* username: xsolla
* Email: support@xsolla.com
* Password: xsolla

## Installing and Setting up the Plugin

You can complete the following settings using the Github repository or Unity Asset Store.

To configure via Unity Asset Store:

1. Download the asset from [Unity Assets Store](https://assetstore.unity.com/packages/tools/integration/xsolla-login-sdk-145141).
2. Go to your **Unity project > Windows > Asset Store** and search for **Xsolla Store Unity SDK** there.
3. **Download** the plugin and **Import** it to your project.
4. Go to **Windows > Xsolla > Edit Settings >Inspector** and fill in the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
5. Launch the scene of the game. 
6. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
7. Set up [events processing](#setting-up-events-processing).

To configure via Github repository:

1. **Clone** or **Download** **Xsolla Store Unity Asset** repository on Github.
2. Add a folder with **Xsolla Store Unity Asset** to your Unity project.
3. Go to **Windows > Xsolla > Edit Settings >Inspector** and fill in the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
4. Launch the scene of the game. 
5. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
6. Set up [events processing](#setting-up-events-processing).

| Field  | Description |
| :--- | :--- |
| Login project ID | Login ID from your Publisher Account. **Required.** |
| JWT validation | Whether the JWT will be validated on your side. |
| JWT validation URL | Server URL to validate the JWT on your side. **Required if the JWT validation box is ticked.** |
| Callback URL | URL to redirect the user to after registration/authentication/password reset. Must be identical to **Callback URL** specified in Publisher Account in Login settings. **Required if there are several Callback URLs.** |