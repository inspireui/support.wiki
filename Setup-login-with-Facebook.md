
# 1. Setup for IOS

**Step 1: Visit https://developers.facebook.com and create your application**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767225997_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767276845_image.png)


**Step 2: Once you have created the application, start adding the Facebook Login project.**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767305796_image.png)


**Step 3: Select the IOS platform**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767456455_image.png)


**Step 4: Start the IOS platform setup.** 

- In this step, we click next to skip
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767478173_image.png)

- we enter the Bundle ID of the IOS project.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767502579_image.png)

- Open file `project.pbxproj` in your project flutter at `ios/Runner.xcodeproj/project.pbxproj` , search with keyword `PRODUCT_BUNDLE_IDENTIFIER` to get Bundle ID
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767534559_image.png)

- Return to the developer facebook page and enter bundle ID. 
- Click the save button and then  `button Continue` to continue
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767560403_image.png)

- At step 3 click next to continue
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767577442_image.png)



- In step 4, copy the value in the string tag (as shown below). 
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767622313_image.png)

- Open the info.plist file in your project flutter and look for the keyword `CFBundleURLSchemes` as in the picture and paste the copied value above.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767709905_image.png)

- Go back to the developer facebook, copy the code in the string tag under the key FacebookAppID 
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767907562_image.png)

- Continue to open the info.plist file in your project flutter, find the keyword `FacebookAppID` and paste the code you just copied into the string tag as shown below.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767944549_image.png)

- Okay, now the remaining steps (5, 6, 7, 8, 9) just click next to skip.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767976937_image.png)


 

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588767991428_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768040654_image.png)


 

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768091426_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768116511_image.png)

- Complete setup for the IOS platform. Now setup project login. 

**Step 5: On the left menu, under** `**Facebook Login**`**, select Settings. Enter your Valid Oauth Redirect URLs url.** 

- You can by pass this step by adding `auth / facebook` to the end of your website URL (No need to have the page `https://<your-domain.com>/auth/facebook`, but it will help by pass through this step.)
- Then click Save change to save.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768260803_image.png)


**Step 6: Next, set up your facebook Project, in the left menu, select Settings -> Basic.**

    - Enter the URL Provacy Policy URL and Terms of Service URL
    - Choose the Category that suits your application.
    - Click Save to save.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768489715_image.png)


**Step 7: Finally, activate Development mode for your project.**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768537449_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768565654_image.png)


**Step 8: Save info facebook login project**

- Okay, the new Facebook login project creation has been completed. 
- Save App ID and App Secret to provide for your Firebase project.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768939763_image.png)


**Step 9: Go back to your Firebase project page, on the left menu, select Authentication -> select Sign-in method -> Facebook**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768873005_image.png)

- Click Enable and enter App ID and App Secret in the previous step saved then click Save to finish.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768957308_image.png)


 

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588768994003_image.png)

- Oke, completed the login and facebook setup steps for IOS. Now run your app and check it out.
# 2. Setup for Android


## ***Important note****:* 

Because the project is separate between the develop and release, if you are not clear about the problem, you will be mistaken.


- When you build the debug, the application will retrieve keystore information at `**android/key-debug.properties**` . You can get the SHA1 code from the keystore file in folder `**android/app**`. In the case of using FluxStore's default keystore, the specific keystore path is


    android/app/mstore.keystore


- When you build release, the keystore information will be stored in folder `**android/key.properties**`. In the case of a build release, please call the build bundle script for the application to obtain the correct keystore.

 Command build release android:

     sh tools / build-appbundle.sh

In this case, the keystore file will be saved in folder `certs/` of the project. If you build release, please get the SHA1 code of the keystore file at the path (default of FluxStore)

    certs/key.jks

**Step 1: Open the facebook developer page in the previous `Setup for IOS` step. On the left menu, select Quickstart -> select Android platform**

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769556763_image.png)


**Step 2: Start the Android platform setup.** 

- In this step, click next to continue
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769576174_image.png)

- In the import the Facebook SDK step we also ignore this by clicking next
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769600932_image.png)

- In this step 3, we enter the package name of the android application in the project flutter and enter the Default Activity Class Name (it is package name with the MainActivity keyword at the end)
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769613801_image.png)

- Find the Package name by opening your project flutter and looking for file `android/app/src/main/AndroidManifest.xml`. In the second line of the file, we can easily get the package name.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769626953_image.png)

- Enter the package name and Default Activity Class Name information, click Save and then Continue
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769643526_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769652952_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769662468_image.png)

- In this step, you need to add Release Key Hashes
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769676729_image.png)

- Copy the code `Generating a Release Key Hash` and return to your project flutter
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769695400_image.png)

- Open the file `android/key-debug.properties`  (in case you are building debug) or `file android/key.properties` (In case you are building release) to get information about the keystore.


- Edit the code copied in the previous step
    keytool -exportcert -alias <name_alias> -keystore <path_of_file_keystore> | openssl sha1 -binary | openssl base64


    - Build Debug:


    keytool -exportcert -alias mstoreapp -keystore android/app/mstoreapp.keystore | openssl sha1 -binary | openssl base64


    - Build Release


    keytool -exportcert -alias key -keystore certs/key.jks| openssl sha1 -binary | openssl base64


- Once completed, copy the generated code and return to the Developer Facebook page
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769721518_image.png)

- Enter the code, press save and then continue
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769734041_image.png)

- Click Next to skip this step
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769801183_image.png)

- In this step, you copy the following 2 codes and paste them into the file `android/app/src /main/res/values/strings.xml` instead of the old code.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769829206_image.png)



![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769865890_image.png)

- Next steps click next to continue.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769878946_image.png)

![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769896736_image.png)

- Complete the setup process for android. Now build the app and test it.
![](https://paper-attachments.dropbox.com/s_09BE61ABE23868C36D07B712C7C9BCFBEFC7D29593BFE8941CFAAA0B872367EA_1588769951043_image.png)


