# Setup FCM push notification in IOS
***Note:*** *if you build and have an error and cannot push notifications in the background and the log returns on Xcode ``Can't end BackgroundTask ... '' then you may be experiencing errors with iOS versions smaller than version 13.4 and Xcode from version 11. You can view this error at* https://forums.developer.apple.com/thread/121990
*****Until iOS 13.4, this problem was fixed.***


## For now, let's start the setup ...
**
- Create Project in Console.Firebase.
- Open your firebase project console, click the gear icon in the upper left corner and select `Project setting`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586723690488_image.png)

- Select the IOS icon in the `Your apps` section
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586726107018_image.png)

- Fill in the information with:
    - IOS bundle Id: is bundle ID taken from your application. You can find them by going to project flutter, searching for keyword `PRODUCT_BUNDLE_IDENTIFIER` in file `ios/Runner.xcodeproj/project.pbxproj`
    - Enter app nick name (the name here is only used to distinguish between applications on firebase so you can set arbitrary).
    - App Store ID you can omit this parameter.
- Click `Register app`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586723878003_image.png)

- Click on the buttont `Download GoogleService-info.plist` to download the file.
- Copy it to the ios directory of your project. If the `GoogleService-info.plist` file already exists, delete the old file and copy the new file.
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586723960378_image.png)

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724041810_image.png)

- Click `Next`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724075843_image.png)

- This step is already installed in FluxStore source, click `Next` to continue
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724122164_image.png)

- This step is already included in the FluxStore source, but it seems to be obsolete. 
- You can fix it by removing some unnecessary code. The result will look like this

```
    import UIKit
    import Flutter
    import GoogleMaps
    import Firebase
    @UIApplicationMain
    @objc class AppDelegate: FlutterAppDelegate {
      override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
      ) -> Bool {
        if #available(iOS 10.0, *) {
          UNUserNotificationCenter.current().delegate = self as? UNUserNotificationCenterDelegate
        }   
        GMSServices.provideAPIKey("your-google-api-key-here")
        GeneratedPluginRegistrant.register(with: self)
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
      }
    }
```


- click `Next` to continue
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724141994_image.png)

- Next press `Skip the step`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724408427_image.png)


Complete the process of creating an IOS application on firebase. 
Next, install Cloud Messaging to be able to push notifications on iOS. Click Cloud Messaging as shown:

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586727299921_image.png)


Installing Cloud Messaging requires you to upload the auth key APNs here. 

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724462223_image.png)


To get this key, you must have an apple developer account. Visit page https://developer.apple.com select `Account` as shown: 

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724490590_image.png)

- Then choose `Certificates, identifiers & Profiles`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724522021_image.png)

- Select Keys in the menu on the left
![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586732062003_image.png)

- Click the plus icon to add a new key

*Note: 1 developer apple account can only create 2 keys, please consider before creating. But you can still delete them if needed.*

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724588540_image.png)

- Enter the key name and select Apple Push Notification service (APNs) then click `continue`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724626486_image.png)

- Click `Register`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724643942_image.png)

- Click `Download`  to download the APNs key file
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586727908371_image.png)

- Return to the firebase console to update the APNs auth key. Click `Upload`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724688920_image.png)

- Select the downloaded key
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724704511_image.png)

![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586731963650_image.png)

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724770615_image.png)

- The key ID is the back part of the downloaded key file name
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724785647_image.png)

- Enter Team ID, if you do not know where Team ID is coming from, please click on the question mark as shown in the picture, then click on the `membership tab`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724810751_image.png)

- This is Team ID, copy it and enter the form in firebase.
![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586729501902_image.png)

![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586729558849_image.png)

- Click `Upload`
![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586729605086_image.png)

- In some cases this error will be displayed (in some cases it will not be). If this is the case, please click `Upload` again
![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586729651323_image.png)

- If the following screen appears, congratulations, you have successfully configured.
![](https://paper-attachments.dropbox.com/s_6DC2109407BD903E4F9F9F714543FC8D1BFACD951414D0A90D2BB7228CA7302E_1586729700722_image.png)

- Now go back to project flutter and continue the installation. Open the file `Runner.xcworkspace` with Xcode
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586724985617_image.png)



![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725012866_image.png)



![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725038913_image.png)

- Show Runner folder out, you will see the GoogleService-info.plist file just now.
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725055407_image.png)

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725076957_image.png)

- Click on Folder Runner again, select the Signing & Capabilities tab. In the background mode, check the two options of Background fetch and Remote notification have been checked, if not please check these two options.
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725118190_image.png)

- Next, click on Capability, find Push Notifications, then double click to select
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586728579508_image.png)

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725152801_image.png)

- Okay, done. Now turn off Xcode and run the command `flutter run`
- If the app is running for the first time, the app will ask for permission to receive your notifications, please click Allow
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586728731272_image.png)

- Ok, continue the steps to enter the app. Then turn off the app and reopen firebase to check again.
- Drag the left menu to the bottom, in the Grow section will have Cloud Messaging. Click `Cloud Messaging`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725386593_image.png)

- Click `Send your first message`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725402926_image.png)

- Create a new messenger, fill in the messenger information and click next.
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725431349_image.png)


In step 2, select the application you want to send, here select the IOS application that was configured in firebase before

![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725471883_image.png)



![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725484767_image.png)

- Click `Next`
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725501272_image.png)

- The remaining steps can be ignored, continue to click Review
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725526717_image.png)

- click  publish
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725545528_image.png)

- Okay, go back to the app and check if it works.
![](https://paper-attachments.dropbox.com/s_2618062EC1CE38B8053D5E7BF0F76C87B9D3D87339737683E2FA46BF54C52EF9_1586725563183_image.png)









