
Xsolla Store Unity SDK is used to integrate [Xsolla Store API](https://developers.xsolla.com/store-api/) methods with apps based on [Unity](https://unity.com/).

Before using the asset, you need to set up Store and Login in your Publisher Account.
For the integration you will need **Project ID**, shown in Project settings >Project ID and **Login ID**, shown in Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.


The solution works for:
* Managing your in-game store
* Selling virtual items


To integrate Store Unity SDK:
1. Set up the Virtual Items module in your Publisher Account:
    1. Go to Store > Virtual Items.
    2. Create item groups.
    3. Create items, specifying the following for each of them:
         1. One or more groups that the item should belong to.
         2. SKU.
         3. Name and short description.
         4. Prices in real and virtual currencies.
         5. Image.
    4. Turn on group display in Store.
2.  Download the asset from **Unity Assets Store** or **Github**.
3.  [Set up](#installing-and-Setting-up-the-Plugin) the asset for your Unity project.


## Demo

The integration demo is available in the **Assets > Xsolla > Demo** folder. You can use it as an example.

By default, demo uses Xsolla **Project ID** and **Login  ID** of pre-set Publisher Account project that has fully configured store.
Launch the **Login Demo scene**. If the authentication succeeds, the **Store Demo scene** will be opened for the default user and user’s pre-configured project.



Default values for the Login Demo Scene:
* Login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
* username: xsolla
* Email: support@xsolla.com
* Password: xsolla
* Project ID = 44056

## Installing and Setting up the Plugin

You can complete the following settings using the Github repository or Unity Asset Store.

To configure via Unity Asset Store:

1. Download the asset from [Unity Assets Store](https://assetstore.unity.com/packages/tools/integration/xsolla-login-sdk-145141).
2. Go to your **Unity project > Windows > Asset Store** and search for **Xsolla Store Unity SDK** there.
3. **Download** the plugin and **Import** it to your project.
4. Go to **File > Build settings** and press **Add Open Scenes** button
5. Go to **Windows > Xsolla > Edit Settings >Inspector** and fill in the **Project ID**, shown in Publisher Account > Project settings > Project ID and **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
6. Launch the scene of the game. 
7. Use [JWT validation](https://github.com/xsolla/store-unity-sdk/wiki/Xsolla-Login-Unity-SDK#jwt-validation) to make authentication more secure (optional).
8. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
9. Set up [events processing](#setting-up-events-processing) and [SDK methods](#setting-up-SDK-methods).
10. Go to **Asset > Xsolla > Demo > Login Demo > Scenes > Login**  and create a new user. The user’s email must match the Owner’s email at **Publisher Account > Company settings > Users**. Check for confirmation email.
11. [Test the payment process](#testing-the-payment-process).


To configure via Github repository:

1. **Clone** or **Download** **Xsolla Store Unity Asset** repository on Github.
2. Add a folder with **Xsolla Store Unity Asset** to your Unity project.
3. Go to **File > Build settings** and press **Add Open Scenes** button
4. Go to **Windows > Xsolla > Edit Settings >Inspector** and fill in the **Login ID**, shown in Publisher Account > Login settings > Login ID in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
5. Launch the scene of the game. 
6. Use [JWT validation](#jwt-validation) to make authentication more secure (optional).
7. Design the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
8. Set up [events processing](#setting-up-events-processing) and [SDK methods](#setting-up-SDK-methods).
9. Go to **Asset > Xsolla > Demo > Login Demo > Scenes > Login**  and create a new user. The user’s email must match the Owner’s email at **Publisher Account > Company settings > Users**. Check for confirmation email.
10. [Test the payment process](#test-the-payment-process).


## Testing the payment process

After a successful configuration of a plugin you can test the payment process at your Store.
By default all payments are in the sandbox mode and you can use a test bank card to simulate a successful payment process.

[List of bank cards to be used for testing](https://developers.xsolla.com/api/v2/pay-station/#api_payment_ui_test_cards)

To test the payment process by making real payments, be sure that you have a signed contract with Xsolla and removed the tick from the **sandbox mode** checkbox.

## Setting up SDK Methods

SDK methods can be accessed via the **Instance** property of the **XsollaStore** class which implements singleton pattern.

### Getting Items List
Call the **GetListOfItems** method to obtain the full list of virtual items added to your Store. Provide logic for processing parameters received in the **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered when the request for getting a list of virtual items is successfully completed. It sends the **StoreItems** object with the corresponding data.|
| onError **Optional**| Callback triggered if an error occurs during the request for a list of virtual items. See **Error** description for more details.|

### Creating Cart
Call the **CreateNewCart** method to create a new cart for virtual items to be purchased. As a result, you will receive an identifier of the newly created cart which will be used later for adding/removing items.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered when the request for creating a new cart is successfully completed. It sends the **Cart** object which contains a unique identifier within the project.|
| onError **Optional**| Callback triggered if an error occurs during the request for a list of virtual items. See **Error** description for more details.|


### Adding Item To Cart
Call the **AddItemToCart** method to add a certain virtual item to the cart or change its current quantity. It can be used for both increasing and decreasing number of items in the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart in which the item is added/updated.|
| itemSku **Required**| string | Identifier of the item which is added/updated in the specified cart.|
| quantity **Required**| int | New quantity value of the item that is added/updated in the cart.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Optional**| Callback triggered when the request for adding the virtual item to the cart or updating its quantity is successfully completed.|
| onError **Optional**|  Callback triggered if an error occurs during the adding of the virtual item to the cart or updating its quantity. See **Error** description for more details.|

Note that the system allows you to set an item quantity equal to zero. In this case the item **will be added to the receipt** of your purchase. To prevent it from happening, check that there are no products with the quantity equal to zero in the cart.

### Removing Item From Cart

Call the **RemoveItemFromCart** method to remove a virtual item from the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart in which the item is added/updated.|
| itemSku **Required**| string | Identifier of the item which is added/updated in the specified cart.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Optional**| Callback triggered when the request for removing the virtual item from the cart is successfully completed.|
| onError **Optional**| Callback triggered if an error occurs during the removing of the virtual item from the cart. See **Error** description for more details.|


### Getting Cart Items List

Call the **GetCartItems** method to obtain the full list of virtual items stored in the specified cart. Provide logic for processing parameters received in **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart to get the content of.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered when the request for getting a list of virtual items from the cart is successfully completed. It sends the **CartItems** object with the corresponding data.|
| onError **Optional**| Callback triggered when an error occurs during the getting of the list of virtual items from the cart. See **Error** description for more details.|

### Clearing Cart

Call the **ClearCart** method to remove all the content of the specified cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart to get the content of.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Optional**| Callback triggered when the request for clearing the cart is successfully completed.|
| onError **Optional**| Callback triggered when an error occurs during the clearing of the cart. See **Error** description for more details.|

### Item purchase
Call the **BuyItem** method to initiate a quick purchase of the specified virtual item without adding it to the cart. 

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| itemId **Required**| string | Identifier of the item to be purchased.|
| purchaseParams **Optional**| purchaseParams | Extra parameters allowing to specify a currency, locale and country of the purchase.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered after the initiation of the purchase. It receives the **PurchaseData** object with the order identifier. Order ID can be used to track its status.|
| onError **Optional**| Callback triggered when an error occurs during the purchase of a virtual item. See **Error** description for more details.|


### Cart purchase

Call the **BuyCart** method to initiate a purchase of all items in the cart.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| cartId **Required**| string | Identifier of the cart the content of which should be purchased.|
| purchaseParams **Optional**| purchaseParams | Extra parameters allowing to specify a currency, locale and country of the purchase.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered after the initiation of the purchase. It receives the **PurchaseData** object with the order identifier. Order ID can be used to track its status.|
| onError **Optional**| Callback triggered when an error occurs during the purchase of the cart content. See **Error** description for more details.|


### Checking order status

Call the **CheckOrderStatus** method to check if the purchase has already been processed.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Project ID from your Publisher Account.|
| orderId **Required**| int | Identifier of the order to be verified.|


Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered when the request for checking the order status is successfully completed.|
| onError **Optional**| Callback triggered when an error occurs during the purchase of the cart content. See **Error** description for more details.|

### Getting Inventory Items
Call the **GetInventoryItems** method to obtain the full list of virtual items added to your inventory. Provide logic for processing parameters in **onSuccess** callback.

| Parameter name  | Type | Description |
| :--- | :--- | :--- |
| projectId **Required**| string | Identifier of the project from Publisher Account.|

Set up events processing:

| Event name  | Description |
| :--- | :--- |
| onSuccess **Required**| Callback triggered when the request for getting the list of virtual items is successfully completed. It sends the **StoreItems** object with the corresponding data.|
| onError **Optional**| Callback triggered when an error occurs during the request for the list of virtual items. See **Error** description for more details.|








