Token invalidation allows for improved security of user authentication data in your application. If the option is enabled, a new token replaces the old one that becomes invalid every time the user authenticates. 

**Info**: Invalidation is available only for tokens that have the [JWT](https://jwt.io/) format.

When using the Login Unity SDK, invalidation of the existing token and generation of a new one is made by calling **[Auth by Username and Password](https://developers.xsolla.com/login-api/methods/jwt/auth-by-username-and-password/)** and **[Auth via Social Network](https://developers.xsolla.com/login-api/methods/jwt/jwt-auth-via-social-network/)** API methods, if the `with_logout` parameter has the `1` value.

To enable token invalidation in your Unity project:



1. In the main menu, go to **Window > Xsolla > Edit Settings**.
2. In the Inspector window, enable the **Enable JWT invalidation** checkbox.