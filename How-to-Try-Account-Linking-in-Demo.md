You can implement the following features by linking the player’s account on different platforms to the main account:
*   automatic player identification on different platforms
*   managing a single cross-platform inventory on different platforms

You can use demo scenes to check the linking of platform accounts to the main account for a pre-set Publisher Account project.

**Note:** You can link only one account of each platform to the main account. 

To try account linking in a demo project:
1. Go to your Unity project.
2. <a name="s_2_setting_platform_account"></a>Set up the demo scene to enter the application via the platform account:
    1. In the main menu, go to **Window > Xsolla > Edit Settings**.
    2.  Set the following parameters in the Inspector panel:
        1. Specify **Publishing platform**. The selected value must be different from **Xsolla** and **None**.
        2. Change **User name from console**.
3. Start the **Login** demo scene from the **Assets > Xsolla > Demo > LoginDemo > Scenes** folder. The demo simulates authentication via the platform account, so you automatically authenticate and enter the **Store** demo scene.
4.  Click **Account linking** in the demo scene. The demo project will open in the default browser simulating the start of the application on another platform.
5. Click **Create an account**.
6. Specify **Email** and **Password**. Click **Accept and create.** 
7. Select an item in the catalog and click **Buy on Xsolla**. Purchase the item using one of the [test bank cards](https://developers.xsolla.com/api/v1/buy-button/#api_store_ui_test_cards). Close the receipt.
8. Click on the email at the top of the screen to open the menu. Click **Inventory**. Make sure that the purchased item is available in the inventory.
9. <a name="s_9_getting_code"></a>Click **Get code**. Click **Request the code** in the opened window. Write down the received account linking code.
10. Go to the demo scene in Unity.
11. Enter the received account linking code (see step [9](#s_9_getting_code)) and click **Confirm**.
12. Now the platform account is linked to the main account. Make sure that the purchased item is available in the inventory in the Unity demo scene.
13. <a name="s_13_getting_code"></a>Since this account is already linked to the main account, you can get the account linking code from it. Click **Get linking code**. Write down the received code.
14. Set up the demo scene to enter the application via another platform account (see step [2](#s_2_setting_platform_account)). The **Publishing platform** should be different from the one selected in step [2](#s_2_setting_platform_account).
15. Start the **Login** demo scene from the **Assets > Xsolla > Demo > LoginDemo > Scenes** folder.
16. Make sure the player’s inventory is empty.
17. Click **Account linking**. Stay in the Unity demo scene.
18. Enter the received account linking code (see step [13](#s_13_getting_code)) and click **Confirm**.
19. Now the account from the new platform is also linked to the main account. Make sure that the purchased item is available in the inventory of the Unity demo scene.
Follow the [recipe](https://developers.xsolla.com/ru-ru/recipes/player-inventory/cross-inventory/) to configure account linking for your project.