
SDK methods can be accessed via the Instance property of the XsollaStore class which implements a singleton pattern.


Store Unity SDK provides the following groups of methods:
* Login methods:
  * [Basic registration and authorization](#Basic-Registration-and-Authentication)
  * [Cross authorization](#Cross-authorization)
  * [User’s attributes](#users-attributes)
  * [Friend System and User Account](#Friend-System-and-User-Account)
* In-game store methods:
  *  [Catalog formation](#Catalog-Formation)
  *  [Cart operation](#Cart-Operation)
  *  [Inventory management](#Inventory-management)
  *  [Payment Methods](#Payment-Methods)
  *  [Virtual Currencies](#Virtual-Currencies)

## Login Methods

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

### Friend System and User Account

<details>
<summary><strong>Get user’s friends from social provider</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/methods/users/get-users-friends/): <mark>Get User's Friends</mark>.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|provider|SocialProvider|Name of social provider.|
|offset|int|Offset.|
|limit|int|Limit.|
|withUid|bool|Shows whether the social friends are from your game.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError <br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Update a List of User’s Friends</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/methods/users/update-users-friends/): <mark>Update User's Friends</mark>.

Use "UpdateUserSocialFriends" method to begin processing to update a list of user’s friends from a social provider.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|provider|SocialProvider|Name of social provider.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError <br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Get Friends of Authenticated User</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-friends/get-friends): <mark>Get Friends</mark>.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|type<br>**Required**|FriendsSearchType|Friends type.|
|sortType|FriendsSearchResultsSort|Condition for sorting users.|
|order|FriendsSearchResultsSortOrder|Condition for sorting users.|
|count|int|Maximum friends.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError <br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Update Friend List of Authenticated User</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-friends/postusersmerelationships): <mark>Update Friends</mark>.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT>|string|JWT from Xsolla Login.|
|action<br>**Required**|FriendAction|Type of the action.|
|user<br>**Required**|string|The Xsolla Login user ID to change relationship with.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Link Social Provider</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/social-networks/link-social-network-to-account/): <mark>Link Social Network To Account</mark>.

Call "LinkSocialProvider" method to link the social network, which is used by the player for authentication, to the user account.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|SocialProvider<br>**Required**|SocialProvider|Name of social provider.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Get Linked Social Providers</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/social-networks/get-linked-networks/): <mark>Get Linked Networks</mark>.

Call "GetLinkedSocialProviders" method to get a list of the social networks linked to the user account.

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>


<details>
<summary><strong>Get Links for Social Auth</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/social-networks/getusersmeloginurls/): <mark>Get Links for Social Auth</mark>.

Call "GetLinksForSocialAuth" method to get links for authentication via the social networks enabled in Publisher Account > Login settings > Social Networks.
The links are valid for 10 minutes. You can get the link by this method and add it to your button for authentication via the social network.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|locale|string|Defines localization request localization settings.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Search Users</strong></summary>

Method name in [Documentation](https://go-xsolla-login.doc.srv.loc/login-api/users/search-users-by-nickname"): <mark>Search Users by Nickname</mark>.

Call "SearchUsers" method to search users by nickname in the same Login project as current user.

**NOTE:** User can search only 1 time per second.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|nickname<br>**Required**|int|User's nickname.|
|offset<br>**Required**|int|Offset.|
|limit<br>**Required**|int|Limit.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Get Public Info</strong></summary>

Method name in [Documentation](https://go-xsolla-login.doc.srv.loc/login-api/users/get-public-user-profile): <mark>Get public user's profile</mark>.

Call "GetPublicInfo" method to get public user info by user ID.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|user<br>**Required**|string|The Xsolla Login user ID.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Get User Phone Number</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-phone-number/getusersmephone): <mark>Get User Phone Number</mark>.

Call "GetUserPhoneNumber" method to get the [phone number](https://en.wikipedia.org/wiki/National_conventions_for_writing_telephone_numbers) of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Change User Phone Number</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-phone-number/postusersmephone): <mark>Update User Phone Number</mark>.

Call "ChangeUserPhoneNumber" method to update the [phone number](https://en.wikipedia.org/wiki/National_conventions_for_writing_telephone_numbers) of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|phoneNumber<br>**Required**|string|User's phone number.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError <br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Delete User Phone Number</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-phone-number/deleteusersmephonephonenumber): <mark>Delete User Phone Number</mark>.

Call "DeleteUserPhoneNumber" method to delete the [phone number](https://en.wikipedia.org/wiki/National_conventions_for_writing_telephone_numbers) of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|phoneNumber<br>**Required**|string|User's phone number.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional***|Failed operation callback.|

</details>

<details>
<summary><strong>Upload User Picture</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-picture/postusersmepicture): <mark>Upload User Picture</mark>.

Call "UploadUserPicture" method to upload the profile picture of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|
|pictureData<br>**Required**|byte[]|User profile picture in the binary format.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Delete User Picture</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-picture/deleteusersmepicture): <mark>Delete User Picture</mark>.

Call "DeleteUserPicture" method to delete the profile picture of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Check User Age</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/methods/users/check-users-age): <mark>Check User's Age</mark>.

Call "CheckUserAge" method to checks user’s age for a particular region.
The age requirements depend on the region. Service determines the user’s location by the IP address.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|dateOfBirth<br>**Required**|string|User's birth date in the YYYY-MM-DD format.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Get User Email</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/user-account-api/user-email/getusersmeemail/): <mark>GetUserEmail</mark>.

Call "GetUserEmail" method to get the email of the authenticated user by JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|token<br>**Required**|string|JWT from Xsolla Login.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Auth with Social Network Access Token</strong></summary>

Method name in Documentation for [JWT](https://developers.xsolla.com/login-api/methods/jwt/auth-via-access-token-of-social-network/) and [OAuth 2.0](https://developers.xsolla.com/login-api/methods/oauth-20/oauth-20-auth-via-access-token-of-social-network/): <mark>[Auth via Access Token of Social Network]</mark>.

Call "AuthWithSocialNetworkAccessToken" method to authenticate the user with the access token using social network credentials.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|accessToken<br>**Required**|string|Parameter oauth_token_secret received from the authorization request. Required for Twitter only.|
|AccessTokenSecret<br>**Required for Twitter only**|string|Parameter oauth_token_secret received from the authorization request.|
|providerName<br>**Required**|string|Name of the social network connected to the Login in Publisher Account.|
|payload<br>**Required**|string|Custom data. The value of the parameter will be returned in the user JWT payload claim.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

<details>
<summary><strong>Auth via Provider Project</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/login-api/methods/oauth-20/authentication-via-provider-project/): <mark>Authentication via Provider Project</mark>.

Call "AuthViaProviderProject" method to exchange the provider JWT by the client JWT.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|accessToken<br>**Required**|string|Parameter oauth_token_secret received from the authorization request. Required for Twitter only.|
|platformProviderName<br>**Required**|string|Name of the provider project.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Successful operation callback.|
|onError<br>**Optional**|Failed operation callback.|

</details>

## In-Game Store Methods

### Catalog Formation


<details>
<summary><strong>Get Catalog</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/items/get-virtual-items): `Get virtual items list`.


Call the “GetCatalog” method to obtain the full list of virtual items added to your Store. Provide logic for processing parameters received in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|
|currency<br>**Optional**|string|Currency which the prices are shown in (USD by default). Three-letter currency code per ISO 4217.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting a list of virtual items is successfully completed. It sends the StoreItems object with the corresponding data.|
|onError<br>**Optional**|Callback triggered if an error occurs during the request for a list of virtual items. See the error description for more details.|
</details>


<details>
<summary><strong>Get Item Groups</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/groups/get-item-groups/): `Get items groups list`.


Call the “GetItemGroups” method to obtain the full list of item groups added to your Store. Provide logic for processing parameters received in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e. g. item name, item description). Two-letter lowercase language code per ISO 639-1.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting a list of groups is successfully completed. It sends the Groups object with the corresponding data.|
|onError<br>**Optional**|Callback triggered if an error occurs during the request for a list of virtual items. See the error description for more details.|
</details>


<details>
<summary><strong>Get Items In Group</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/store-api/items/get-virtual-items-group/): `Get items list by specified group`.

Call the “GetGroupItems” method to obtain the full list of items in the specified group. Provide logic for processing parameters received in the onSuccess callback.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|groupExternalId<br>**Required**|string|Group Code from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|
|currency<br>**Optional**|string|Currency which the prices are shown in (USD by default). Three-letter currency code per ISO 4217.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting a list of virtual items is successfully completed. It sends the StoreItems object with the corresponding data.|
|onError<br>**Optional**|Callback triggered if an error occurs during the request for a list of virtual items. See the error description for more details.|

</details>

### Cart Operation

**Note:** Cart only works with items which prices are in real currency.


<details>
<summary><strong>Creating Cart</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/cart/get-user-cart/): `Get current user's cart`.


Call the “CreateNewCart” method to create a new cart for virtual items to be purchased. As a result, you will receive an identifier of the newly created cart which will be used later for adding/removing items.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|

Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for creating a new cart is successfully completed. It sends the Cart object which contains a unique identifier within the project.|
|onError<br>**Optional**|Callback triggered if an error occurs during the request for a list of virtual items. See the error description for more details.|

</details>



<details>
<summary><strong>Add Item to Cart</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/store-api/cart/put-item-by-cart-id/): `Update cart line item by cart ID`.

Call the “UpdateItemInCart” method to add a certain virtual item to the cart or change its current quantity. It can be used for both increasing and decreasing the number of items in the cart.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|cartId<br>**Required**|string|Identifier of the cart in which the item is added/updated.|
|itemSku<br>**Required**|string|Identifier of the item which is added/updated in the specified cart.|
|quantity<br>**Required**|int|New quantity value of the item that is added/updated in the cart.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered when the request for adding the virtual item to the cart or updating its quantity is successfully completed.|
|onError <br>**Optional**|Callback triggered if an error occurs when adding a virtual item to the cart or updating its quantity. See the error description for more details.|


Note that the system allows you to set an item quantity equal to zero. In this case the item will be added to the receipt of your purchase. To prevent it, check that there are no products with the quantity equal to zero in the cart.

</details>


<details>
<summary><strong>Removing Item from Cart</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/cart/delete-item-by-cart-id): `Delete cart line item by cart ID`.


Call the “RemoveItemFromCart” method to remove a virtual item from the cart.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|cartId<br>**Required**|string|Identifier of the cart in which the item is added/updated.|
|itemSku<br>**Required**|string|Identifier of the item which is added/updated in the specified cart.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered when the request for removing the virtual item from the cart is successfully completed.|
|onError<br>**Optional**|Callback triggered if an error occurs during the removing of the virtual item from the cart. See the error description for more details.|

</details>


<details>
<summary><strong>Getting Cart Items List</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/cart/get-cart-by-id): `Get cart by ID`.


Call the “GetCartItems” method to obtain the full list of virtual items stored in the specified cart. Provide logic for processing parameters received in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|cartId<br>**Required**|string|Identifier of the cart to get the content of.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|
|currency<br>**Optional**|string|Currency which the prices are shown in (USD by default). Three-letter currency code per ISO 4217.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting a list of virtual items from the cart is successfully completed. It sends the CartItems object with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during the getting of the list of virtual items from the cart. See Error description for more details.|

</details>


<details>
<summary><strong>Clearing Cart</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/cart/cart-clear-by-id): `Delete all cart line items by cart ID`.

Call the ClearCart method to remove all the content of the specified cart.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|cartId<br>**Required**|string|Identifier of the cart to get the content of.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered when the request for clearing the cart is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during the clearing of the cart. See Error description for more details.|

</details>




### Inventory Management


<details>
<summary><strong>Getting Inventory Items</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/inventory-client/get-user-inventory): `Get the current user's inventory`.


Call the “GetInventoryItems” method to obtain the full list of virtual items added to your inventory. Provide logic for processing parameters in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the InventoryItems object with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during the request for the list of virtual items. See the error description for more details.|

</details>


<details>
<summary><strong>Consume Inventory Item</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/inventory-client/consume-item/): `Consume item`.


Call the “ConsumeInventoryItem” method to consume an item from the player inventory. Provide logic for processing parameters in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|item<br>**Required**|ConsumeItem|Item for consuming.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for item consume is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during the request for item consume. See the error description for more details.|

Note that StoreAPI allows you to consume only one item now (quantity = 1). If you want to consume more than one item, you must call this method several times.

</details>

### Payment Methods

<details>
<summary><strong>Item Purchase</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/payment/create-order-with-item): `Create order with specified item`.


Call the “ItemPurchase” method to initiate a quick purchase of the specified virtual item without adding it to the cart.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|itemSku<br>**Required**|string|Identifier of the item to be purchased.|
|purchaseParams<br>**Optional**|purchaseParams|Extra parameters allowing to specify a currency, locale, and country of purchase.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered after the initiation of the purchase. It receives the PurchaseData object with the order identifier. Order ID can be used to track its status.|
|onError<br>**Optional**|Callback triggered when an error occurs during the purchase of a virtual item. See the error description for more details.|

</details>


<details>
<summary><strong>Item Purchase for Virtual Currency</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/payment/create-order-with-item-for-virtual-currency): `Create order with specified item purchased by virtual currency`.


Call the “ItemPurchaseForVirtualCurrency” method to initiate a quick purchase of the specified virtual item by virtual currency without adding it to the cart.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|itemSku<br>**Required**|string|Identifier of the item to be purchased.|
|priceSku<br>**Required**|string|Purchase currency identifier.|
|purchaseParams<br>**Optional**|purchaseParams|Extra parameters allowing to specify a currency, locale, and country of purchase.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered after the initiation of the purchase. It receives the PurchaseData object with the order identifier. Order ID can be used to track its status.|
|onError<br>**Optional**|Callback triggered when an error occurs during the purchase of a virtual item. See the error description for more details.|
</details>

<details>
<summary><strong>Cart Purchase</strong></summary>


Method name in [Documentation](https://developers.xsolla.com/store-api/payment/create-order-by-cart-id): `Create order with all items from particular cart`. 


Call the “CartPurchase” method to initiate a purchase of all items in the cart.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|cartId<br>**Required**|string|Identifier of the cart which content should be purchased.|
|purchaseParams<br>**Optional**|purchaseParams|Extra parameters allowing to specify a currency, locale, and country of purchase.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Optional**|Callback triggered after the initiation of the purchase. It receives the PurchaseData object with the order identifier. Order ID can be used to track its status.|
|onError<br>**Optional**|Callback triggered when an error occurs during the purchase of the cart content. See the error description for more details.|

</details>

<details>
<summary><strong>Checking Order Status</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/order/get-order): `Get order`.


Call the “CheckOrderStatus” method to check if the purchase has already been processed.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|orderId<br>**Required**|int|Identifier of the order to be verified.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for checking the order status is successfully completed.|
|onError<br>**Optional**|Callback triggered when an error occurs during the purchase of the cart content. See the error description for more details.|

</details>


### Virtual Currencies
<details>
<summary><strong>Getting Virtual Currencies </strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/items/get-virtual-currency/): `Get virtual currency list`.


Call the “GetVirtualCurrencyList” method to obtain the full list of virtual currencies added to your store. Provide logic for processing parameters in the onSuccess callback.

|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|

Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the VirtualCurrencyItems object with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during the request for the list of virtual items. See the error description for more details.|

</details>


<details>
<summary><strong>Getting a Balance of Virtual Currencies</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/inventory-client/get-user-virtual-balance/): `Get the current user's virtual balance`.


Call the “GetVirtualCurrencyBalance” method to obtain a balance of virtual currencies in player inventory. Provide logic for processing parameters in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|


Set up events processing:

|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the VirtualCurrenciesBalance object with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during the request for the list of virtual items. See Error description for more details.|

</details>



<details>
<summary><strong>Getting Virtual Currency Packages</strong></summary>

Method name in [Documentation](https://developers.xsolla.com/store-api/items/get-virtual-currency-package): `Get virtual currency package list`.

Call the “GetVirtualCurrencyPackagesList” method to obtain the full list of virtual currency packages added in your store. Provide logic for processing parameters in the onSuccess callback.


|Parameter name|Type|Description|
|:-------------------|:-----|:-------------|
|projectId<br>**Required**|string|Project ID from your Publisher Account.|
|locale<br>**Optional**|string|Response language (e.g. item name, item description). Two-letter lowercase language code per ISO 639-1.|


Set up events processing:


|Event name|Description|
|:-------------|:-------------|
|onSuccess<br>**Required**|Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the VirtualCurrencyPackages object with the corresponding data.|
|onError<br>**Optional**|Callback triggered when an error occurs during the request for the list of virtual items. See the error description for more details.|


</details>
