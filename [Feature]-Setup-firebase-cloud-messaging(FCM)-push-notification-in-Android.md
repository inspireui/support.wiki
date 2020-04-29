Setup FCM push notification in Android 

**Step 1:** Open your project in https://console.firebase.google.com/

![image](https://user-images.githubusercontent.com/19247680/80581056-c834ec00-8a36-11ea-8662-9ab43499a0d4.png)

**Step 2:** Open your firebase project console, click the gear icon in the upper left corner and select Project setting

![image](https://user-images.githubusercontent.com/19247680/80581378-472a2480-8a37-11ea-88cc-b926f9fe2edd.png)

**Step 3:** Select the Android icon in the Your apps section

![image](https://user-images.githubusercontent.com/19247680/80582172-72614380-8a38-11ea-87e4-b979d6092cb6.png)

**Step 4:** Enter info your app

![image](https://user-images.githubusercontent.com/19247680/80582254-93c22f80-8a38-11ea-99c8-85d5bdf0dc80.png)

- Android package name is name package of android. Open file `android/app/src/main/AndroidManifest.xml`, in first line, copy package name after keyword `package`

![image](https://user-images.githubusercontent.com/19247680/80582501-0501e280-8a39-11ea-918e-88f7df81c745.png)

Fill info and click `Register app` (You can omit the `Debug signing certificate SHA-1` parameter)

![image](https://user-images.githubusercontent.com/19247680/80582571-2662ce80-8a39-11ea-959f-b00aa68c0923.png)

**Step 5:** Download file `google-service.json` and move to folder `<project-name>/android/app`

![image](https://user-images.githubusercontent.com/19247680/80582892-b0ab3280-8a39-11ea-8403-33b7a9e21c8f.png)

If your folder `<project-name>/android/app` already has a file `google-service.json`, delete it and make sure the file name is exactly `google-service.json`

Click next to continue...

**Step 6:** This step is Add Firebase SDK, because our project has all setup already, so just click next to continue.

![image](https://user-images.githubusercontent.com/19247680/80583218-23b4a900-8a3a-11ea-86cd-b46a4e8de011.png)

**Step 7:** At this stage, it is possible that firebase will not detect your test device, but that's okay, just click `Skip step` to continue with the following steps. (In case Firebase detect can click Continue to console)

![image](https://user-images.githubusercontent.com/19247680/80583491-75f5ca00-8a3a-11ea-9876-75cce60fccd1.png)

**Step 8:** Back to your project, run `flutter clean` and then` flutter run`

Complete the setup process, now push notification from your firebase.

![image](https://user-images.githubusercontent.com/19247680/80584278-a12ce900-8a3b-11ea-874a-3dbbe35ab0ee.png)
