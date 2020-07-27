Native authentication allows players to log in to your application via installed applications that use social network accounts. Currently, the Unity SDK has implemented native authentication via the following social networks:

*   Google
*   Facebook

To configure native authentication:

1. [Create your Unity project build](#Create-Unity-Project-Build-for-Android) for Android.
2. For native authentication via Facebook, create your [Facebook developer account](https://developers.facebook.com/apps/) and a new app.
3. [Set up the application page](#Set-Up-Application-Page-in-Your-Facebook-Developer-Account) in your Facebook developer account.
4. For native authentication via Google, [set up the project](#Set-Up-Project-in-Google-API-Console) in Google API Console.
5. [Set up social networks](#Set-Up-Social-Networks-for-Login-Project-in-Your-Xsolla-Publisher-Account) for the Login project in your Publisher Account.
6. [Set up the asset](#Set-Up-Asset-for-Your-Unity-Project) for your Unity project.

## Create Unity Project Build for Android

1. Go to your Unity project.
2. Click **File > Build settings** in the main menu.
3. Click **Android** in the **Platform** block.
4. Click **Build**.
5. Make sure the hash key is formed:
    1. Click **Window > Xsolla > Edit Settings** in the main menu.
    2. Make sure that the hash key appears in the **Android debug hash key** field.

For further native authentication configuration you will need:

*   **Package Name** found in the Inspector window after selecting the **Android** platform in **File > Build settings**.
*   **Android class name** found in **Window > Xsolla > Edit Settings > Inspector > Android class name**.
*   **Android debug hash key** found in **Window > Xsolla > Edit Settings > Inspector > Android debug hash key**.

## Set Up Application Page in Your Facebook Developer Account

1. Go to project settings in the Facebook developer account.
2. Go to **Settings > Basic**.
3. Click **Add Platform** and select **Android**.
4. Specify **Package Name** from your Unity project for the **Google Play Package Name**.
5. Specify **Android class name** from your Unity project for **Class Name**.
6. Specify **Android debug hash key** from your Unity project for **Key Hashes**.
7. Click **Save Changes**.

For further native authentication configuration, you will need **App ID** and **App Secret** found in project settings in **Settings > Basic** section.

## Set Up Project in Google API Console


1. Go to [Google API Console](https://console.developers.google.com).
2. Click **New Project**.
3. Specify **Project name** and **Location** and click **Save**.
4. Go to the created project and click **OAuth consent screen** in the side menu.
5. Select **External** option and click **Create**.
6. Specify the necessary parameters and click **Save**.
7. Click **Credentials** in the side menu.
8. Create an OAuth 2.0 client for your Unity application:
    1. Click **Create credentials** and select **OAuth client ID**.
    2. Specify **Android** as the **Application type**.
    3. Specify **Name**.
    4. Specify **Package name** as a **Package Name** from your Unity project.
    5. Specify **SHA-1 certificate fingerprint** as **Android debug hash key** from your Unity project.
    6. Click **Create**.
    7. Click **OK**.
9. Create an OAuth 2.0 client for the web application:
    1. Click **Create credentials** and select **OAuth client ID**.
    2. Specify **Web application** as the **Application type**.
    3. Specify **Name**.
    4. Click **Add URI** in the **Authorized redirect URIs** section and specify *https://login.xsolla.com/api/social/oauth2/callback* URI.
    4. Click **Create**.
    5. Click **OK**.

For further native authentication configuration, you will need **Client ID** and **Client Secret** found in settings of the Client ID for the web application.

## Set Up Social Networks for Login Project in Your Xsolla Publisher Account


1. Go to your Publisher Account.
2. Click **Open** in the **Login** block and go to **Login projects**.
3. Click **Open and set up** in the Login project block.
4. Go to **Social connections**.
5. To set up authentication via Facebook:
    1. Click **Edit** in the **Facebook** block and change status to **Disconnected**.
    2. Specify **App ID** from the Facebook developer account as **Application ID**.
    3. Specify **App Secret** from the Facebook developer account as **Application Secret**.
    4. Click **Connect**.
6. To set up authentication via Google:
    1. Click **Edit** in the **Google** block and change status to **Disconnected**.
    2. Specify the **Client ID** for a web application from the Google API Console as **Application ID**.
    3. Specify **Client Secret** for a web application from the Google API Console as **Application Secret**.
    4. Click **Connect**.

## Set Up Asset for Your Unity Project

1. Go to your Unity project.
2. Click **Window > Xsolla > Edit Settings** in the main menu.
3. Specify **App ID** from the Facebook developer account as **Facebook App ID**.
4. Specify the **Client ID** for a web application from the Google API Console as **Google server ID**.