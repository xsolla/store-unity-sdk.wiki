## Recommendations

When developing projects for Android applications, follow these recommendations:
1. Provide users with the most convenient authentication method in your application:
    1. Set up native authentication via social networks by following the [Native authentication instruction](https://github.com/xsolla/store-unity-sdk/wiki/How-to-Set-Up-Native-Authentication-via-Social-Networks). Currently, native authentication is supported by Google and Facebook. Use the [WebView tool](https://developer.android.com/reference/android/webkit/WebView) to set up native authentication for other social networks.
    2. [Set up deep links](#Set-Up-Deep-Links-for-Android-Applications), to return users to the application after they confirm registration via email.
    3. Follow the [customization recipe](https://developers.xsolla.com/ru/recipes/login/email-customization/) to customize confirmation emails.

**Note:** You can disable sending of registration confirmation emails if your security principles allow it. Contact your Account Manager to set it up, or mail to [am@xsolla.com](mailto:am@xsolla.com).


2. Choose and set up the most suitable method of working with an in-game store. If you wish, you don’t have to implement the cart feature in your game and implement the ability to make an in-game purchase by clicking the **Buy** button instead.
3. [Set up user redirection](#Set-Up-Deep-Links-for-Android-Applications) to your application after making a payment via an external browser.
4. Follow the [Unity customization instruction](https://unity3d.com/ru/learn/tutorials/s/user-interface-ui) to customize the errors and pop-ups UI. Errors and pop-ups in the demo are created for game developers. Therefore, we recommend making them more suitable for the end users of your application. 

## Set Up Deep Links for Android Applications


1. Go to [Xsolla Publisher Account](http://publisher.xsolla.com/).
2. To set up returning users to the application after they confirm registration:
    1. Go to your project and click **Open** in the **Login** block. 
    2. Go to **Login projects**.
    3. Click **Open and set up**.
    4. In the window that opens, go to the **URL** block, specify **Callback URL**, and click **Save changes**.
3. To set up user redirection to your application after making a payment via an external browser:
    1. Go to your project and click **Open** in the **Pay Station** block.
    2. Go to **Settings**.
    3. Specify the required parameters in the **Redirect policy** section and click **Save**.
4. Manually create the `AndroidManifest.xml` file with the code below. Specify:
    * **Callback URL** divided into 3 parts. The example for `https://example.com/callback` is below.
    * <strong>Return URL</strong> divided into 3 parts. The example for `https://example.com/return` is below.

``` java

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application>
        <activity
            android:name="com.unity3d.player.UnityPlayerActivity"
            android:label="@string/app_name"
            android:launchMode="singleTask">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <data android:scheme="https" />
                <data android:host="example.com" />
                <data android:pathPrefix="/callback" />

                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
            </intent-filter>
            <intent-filter>
                <data android:scheme="https" />
                <data android:host="example.com" />
                <data android:pathPrefix="/return" />

                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

**Note:** If you want to set up user redirection to your application for only one case, delete the `intent-filter` block with the corresponding parameters from the code.


5. Place the created file in the **Assets/Plugins/Android/** folder of your Unity project. 
