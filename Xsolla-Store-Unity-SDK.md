## Сontents
- [Overview](#Overview)
- [Integration](#integration)
- [Demo](#demo)
- [Installing the Plugin](#installing-the-plugin)
- [Setting up the Plugin](#setting-up-the-plugin)
- [Setting up Events Processing and SDK Methods](#setting-up-events-processing-and-sdk-methods)
- [Testing the Payment Process](#testing-the-payment-process)

## Overview
Xsolla Store Unity SDK is used to integrate [Xsolla Store API](https://developers.xsolla.com/store-api/) methods with apps based on [Unity](https://unity.com/).

Login Json Web Token (JWT) or Pay Station Access Token is used for authentication.

The solution is used for:
*   managing your in-game store
*   selling virtual items
*   managing user inventory
*   managing user attributes
*   cross-platform account linking. To enable this feature, please email the Xsolla integration team ([integration@xsolla.com](mailto:integration@xsolla.com)).


## Integration


Before using the asset, you need to set up Store and Login in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk). For the integration you will need **Project ID** found in **Project settings > Project ID** and **Login ID** found in **Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.


To integrate the Store Unity SDK:
1. Set up the Virtual Items module in your [Publisher Account](https://publisher.xsolla.com/signup?store_type=sdk):
    1. Go to **Store > Virtual Items**.
    2. Create item groups.
    3. Create items by specifying the following settings for each one of them:
        1. one or more groups that the item should belong to
        2. SKU
        3. name and a short description
        4. prices in real and virtual currencies
        5. item property
        6. image
    4. Change the group status to **Enabled**. Turn on the group display in Store.
2. [Install](#Installing-the-Plugin) and [set up](#Setting-up-the-Plugin) the plugin for your Unity project.


## Demo

The integration demo scenes are available in the **Assets > Xsolla > Demo** folder. You can use the demo scene as an example.

By default, the demo uses the Xsolla **Project ID** and **Login ID** of a pre-set Publisher Account project that has a fully configured store.

Store is available in two demo scenes:
*   To test the Login and Store modules connected, launch the Login Demo scene from the **Assets > Xsolla > Demo > LoginDemo > Scenes** folder. If the authentication succeeds, the Store Demo scene will be opened for the default user and the user’s pre-configured project.
*   To test the Store module only, launch the Store Demo scene from the **Assets > Xsolla > Demo > StoreDemo > Scenes** folder. No registration required to test the Store module.

Please note that the correct work of the demo scene is provided for the [latest versions of Unity](https://github.com/xsolla/store-unity-sdk/blob/master/README.md#system-requirements).

Default values for the Login Demo Scene:
*   login ID: e6dfaac6-78a8-11e9-9244-42010aa80004
*   username: xsolla
*   email: support@xsolla.com
*   password: xsolla
*   project ID: 44056

Follow the [[instructions|How-to-Try-Account-Linking-in-Demo]] to try the account linking feature.

## Installing the Plugin

Xsolla Store Unity SDK is available via the Unity Asset Store and GitHub repository.

To install the plugin via the Unity Asset Store:
1. Open the Unity Editor.
2. Enter an existing Project (or create a new one).
3. Click **Window > Asset Store** in the main menu.
4. Log in to the Asset Store using your Unity account details if needed.
5. In the store, search for the [Xsolla in-game Store Unity Asset](https://assetstore.unity.com/packages/tools/integration/xsolla-in-game-store-unity-asset-145141).
6. Click the **Download** or **Import** button to download the asset.

To install the plugin via GitHub repository:
1. Clone or download the Xsolla Store plugin for a Unity repository on [GitHub](https://github.com/xsolla/store-unity-sdk).
2. Add a folder with the Xsolla Store plugin for Unity to your Unity project.


## Setting up the Plugin

To set up the plugin:
1. Go to your Unity project.
2. Go to **Assets > Xsolla > Demo** folder in the Project window.
3. Click **File > Build settings** in the main menu and click the **Add Open Scenes** button.
4. Click **Window > Xsolla > Edit Settings** in the main menu. In the Inspector window, fill in the **Project ID** found in **Publisher Account > Project settings > Project ID** and the **Login ID** found in **Publisher Account > Login settings > Login ID** in the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) format.
5. Launch the scene of the game.
6. Customize the integration demo settings if needed:
    1. Customize the user interface following the [tutorials](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui).
    2. Set up [events processing and SDK methods](#Setting-up-Events-Processing-and-SDK-Methods).
7. Go to **Asset > Xsolla > Demo > Login Demo > Scenes > Login** and create a new user. Check for confirmation email.
8. [Test the payment process](https://github.com/xsolla/store-unity-sdk/wiki/Xsolla-Store-Unity-SDK#testing-the-payment-process).


## Setting up Events Processing and SDK Methods


SDK methods can be accessed via the Instance property of the XsollaStore class which implements a singleton pattern.


Store Unity SDK provides following groups of methods:
*  [Catalog formation](#Catalog-Formation)
*  [Cart operation](#Cart-Operation)
*  [Inventory management](#Inventory-management)
*  [Payment Methods](#Payment-Methods)
*  [Virtual Currencies](#Virtual-Currencies)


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



## Testing the Payment Process


After a successful configuration of a plugin, you can test the payment process at your Store. By default all payments are in the sandbox mode and you can use a [test bank card](https://developers.xsolla.com/api/v2/pay-station/#api_payment_ui_test_cards) to simulate a successful payment process.


To test the payment process by making real payments, be sure that you have a signed contract with Xsolla and disable the sandbox mode checkbox in the **Store SDK Settings** in the Inspector window.




