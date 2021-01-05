# CI Upload build Android to Firebase Distribute and Play Store


# 1. Install
- install Firebase CLI

https://firebase.google.com/docs/cli

- install fastlane 

https://docs.fastlane.tools/#installing-fastlane

# 2. Setup Fastlane android 
## 2.1 Init fastlane 

**Step 1:**

- Open terminal in folder android 
    cd android/
- Run fastlane init and enter application name
    fastlane init 
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609751850920_image.png)


**Step 2:**

- Next, if uploading to play store you need a service account json secret file. 
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752047987_Screen+Shot+2021-01-04+at+15.50.29.png)


You can refer to the setup here : https://github.com/inspireui/support/wiki/CI-CD-automation-build-and-deploy#1-create-google-service-account-and-download-file-credenticials

- Otherwise you can skip this step by pressing enter 

**Step 3:**

- This step web can skip by pressing ‘N’ or agree when pressing ‘Y’
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752350913_Screen+Shot+2021-01-04+at+15.50.38.png)


**Step 4:**

- you can skip this step by pressing enter 
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752456477_Screen+Shot+2021-01-04+at+15.50.47.png)

![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752471174_Screen+Shot+2021-01-04+at+15.50.55.png)

![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752477803_Screen+Shot+2021-01-04+at+15.51.03.png)

- Complete init Fastlane
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752489838_Screen+Shot+2021-01-04+at+15.51.23.png)

- Folder Fastlane


![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609752572735_Screen+Shot+2021-01-04+at+15.52.42.png)

## [2.2 Use fastlane](https://github.com/inspireui/support/wiki/Tutorial-use-Fastlane)