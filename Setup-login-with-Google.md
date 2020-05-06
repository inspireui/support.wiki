
# 1. Setup OAuth consent screen

To set up login with google, first you need to setup the Oauth consent Screen for your Firebase application.

**Step 1:** open the page [https://console.developers.google.com](https://console.developers.google.com/)

**Step 2:** In the upper right corner, click the button as shown in the picture (it could be any one of your project names)

![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588737030727_image.png)

- Select the project you want to setup. If you cannot find them in the `RECENT` project list, please click `ALL` to display them all and select the project. 
![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588737153040_image.png)

![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588737370751_image.png)



- **Step 3:** on the left menu, select the `OAuth consent screen`
![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588737447634_image.png)



- **Step 4:** Choose `External`  and click `CREATE`


![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588737621090_image.png)

- Step 5: Fill in some necessary information on the OAuth consent screen:
    - Add Logo and choose support email


![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588738710855_image.png)

    - Add Authorized domains or use the default
    - Enter  `Application Homepage link`, `Privacy prolicy link`, `Terms of Service link`. If not, use it with the default Authorized domains link (don't forget to add `https://`).
    - Click `Save`
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588738647433_image.png)

- Done
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588738765767_image.png)

# 2. Setup for IOS

**Step 1: Enable Authentication**

- Open your firebase project, in the left menu bar, select Authentication → Sign-in method → Google 
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745132734_image.png)


Step 2: Click Enable → choose email support and click Save

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745316726_image.png)


**Step 2: Create App IOS in project firebase**

- Back to the project settings page, add the ios application to your project:
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745346543_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745364938_image.png)

- In this step, the Bundle ID of the IOS application is required
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745409792_image.png)

- Open file `project.pbxproj` in your project flutter at `ios/Runner.xcodeproj/project.pbxproj` , search with keyword `PRODUCT_BUNDLE_IDENTIFIER` to get Bundle ID
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745390711_image.png)

- Return to Firebase page, enter Bundle ID and App nickname (optional).Then click Register app to continue
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745439943_image.png)

- Before starting the next step, go back to the project flutter, go to the ios folder and delete file GoogleService-info.plist (path: ios/GoogleService-Info.plist)
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745463574_image.png)

- Download the GoogleService-info.plist file and save it into the `ios` folder of the project flutter
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745484377_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745508626_image.png)

- Click next to continue
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745562783_image.png)

- Next to continue
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745584958_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745605196_image.png)



- Click `Skip this step` to complete
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745530969_image.png)


**Step 3: Config file** `**info.plist**` with file `GoogleService-info.plist`

- Next, open the GoogleService-info.plist file, find the key `REVERSED_CLIENT_ID`, copy the value in the string tag below it.
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745645680_image.png)

- Open the project's info.plist file, search for the keyword `CFBundleURLSchemes` (because this file may have many places with this keyword, so you should pay attention to the code in the image below. It is the setup code for` CFBundleURLTypes. `). Replace the code in the string tag as shown below:
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588745738616_Screen+Shot+2020-05-06+at+13.14.49.png)

- Complete the setup process.


# 3. Setup for android
## ***Important note****:* 

Because the project is separate between the develop and release, if you are not clear about the problem, you will be mistaken.


- When you build the debug, the application will retrieve keystore information at `**android/key-debug.properties**` . You can get the SHA1 code from the keystore file in folder `**android/app**`. In the case of using FluxStore's default keystore, the specific keystore path is


    android/app/mstore.keystore


- When you build release, the keystore information will be stored in folder `**android/key.properties**`. In the case of a build release, please call the build bundle script for the application to obtain the correct keystore.

 Command build release android:

     sh tools / build-appbundle.sh

In this case, the keystore file will be saved in folder `certs/` of the project. If you build release, please get the SHA1 code of the keystore file at the path (default of FluxStore)

    certs/key.jks
----------

Google sign-in is automatically configured on your connected iOS and web apps. To set up Google sign-in for your Android apps, you need to add the [SHA1 fingerprint](https://developers.google.com/android/guides/client-auth) for each app on your Project Settings. 

**Step 1: Open Project Settings in your project firebase, add new app android:**

![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588486962550_image.png)


**Step 2:**  **Enter info your project**

![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588487012471_image.png)

    - `Android package name` is the android package name in your project flutter. You can find it in file `android/app/src/main/AndroidManifest.xml`
![](https://paper-attachments.dropbox.com/s_2508F06A774E96DEB94E16E5B27D647A73F41BBA9484B1E092D6A25C339B1F53_1588487152212_Screen+Shot+2020-05-03+at+13.25.42.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588740771231_image.png)

- Get SHA certificate fingerprints from file keystore
    - Open terminal in your project, call command:


    keytool -exportcert -list -v -alias <name_alias> -keystore <path_file_keystore>

With:

- `name_alias` is name of alias when you create keystore 
- `path_file_keystore` is là path of file keystore 

Ex: In project FluxStore (default build debug), 

- Find the  `name_alias` in file `android/key-debug.properties` (keyAlias)


![](https://paper-attachments.dropbox.com/s_C892A95F635AAC5DE9CC362561C11CA63E0DC27A59F3F6503A940E65E0B21D2E_1588416040620_image.png)

- Find the path of file keystore in `android/app/mstore.keystore`

=> Command: 

    keytool -exportcert -list -v -alias mstoreapp -keystore android/app/mstore.keystore

***Note:*** Must call the command at the project's root directory

![](https://paper-attachments.dropbox.com/s_C892A95F635AAC5DE9CC362561C11CA63E0DC27A59F3F6503A940E65E0B21D2E_1588416689086_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588741730002_image.png)


**Step 3: Open your project, remove file goole-services.json in folder** `**android/app**`

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588741796378_image.png)

- Next, go back to firebase and download the file google-services.json. Save it to the `android/app` folder (instead of the recently delete google-services.json file)
![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588741829725_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588741981585_image.png)


**Step 4: Click next to continue until the last step. Click button** `**Skip this step**` **to finish.** 

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588742054497_image.png)


**Step 5: Now go back to your project and test it.**

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588742118026_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588742279354_image.png)

![](https://paper-attachments.dropbox.com/s_7F955E9387B33B9830368A14573A0300A88B802D37473A6F98FA98B3DFAD3CCD_1588742333133_image.png)


