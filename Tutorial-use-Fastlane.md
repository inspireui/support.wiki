
# 1. Upload build to Firebase
## Step 1: update Fastfile
- Open file Fastfile (android/fastlane/Fastfile)

![](https://paper-attachments.dropbox.com/s_536361DCAF273D482A0427BC0AF6B263E0D5F0890767E546EF5B317A8B8382BA_1609814313263_image.png)

    platform :android do
      desc "Deploy with Fastlane"
      gradle(
          task: 'assemble',
          build_type: 'Release'
      )
      lane :<name_your_lane> do
          firebase_app_distribution(
              app: "<FirebaseAppID>",
              testers: "yourEmailAddress@gmail.com, supportEmailAddress@gmail.com",
              release_notes: "<Release note>",
              firebase_cli_path: "<path-firebase-cli>",
              firebase_cli_token: "<firebase-cli-token>",
              apk_path: "path-file-apk-release"
          )
      end
    end


- update `FirebaseAppID` (https://console.firebase.google.com/)
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609753793848_image.png)

- `name_your_lane` is name of lane
- `yourEmailAddress@gmail.com, supportEmailAddress@gmail.com` : Add your email and email test team to test the app out when the firebase upload is successful
- `Release note` : release note of build version
- `path-firebase-cli` : you can find it by typing the command :
    which firebase 
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754065842_Screen+Shot+2021-01-04+at+15.55.03.png)

- `path-file-apk-release` : is path save apk release (Ex: ../build/app/outputs/flutter-apk/app-release.apk) 
## Step 2: Run fastlane
- Run fastlane

    `fastlane android <name_your_lane>`

![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754176529_Screen+Shot+2021-01-04+at+16.01.56.png)

- Done

![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754212448_Screen+Shot+2021-01-04+at+16.13.45.png)

- Check firebase console


![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754217368_Screen+Shot+2021-01-04+at+16.36.10.png)



# 2.  Upload build to Play Store
## Step 1: 
- To upload build to Play Store requires you to have a service account json secret file (tutorial: https://github.com/inspireui/support/wiki/Create-google-service-account-and-download-file-credenticials)
- Open Appfile and add path of service account json secret file 
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754615682_image.png)

## Step 2:
- Open file FastFile and add new lane

      lane :name_of_lane_upload_store do
          upload_to_play_store(
            track: 'alpha',
            apk:'../build/app/outputs/flutter-apk/app-release.apk'
          )
      end


- `track` : The track of the application to use. The default available tracks are: production, beta, alpha, internal
- `apk` : is path file apk release
- You can refer to it when type the command:
    fastlane action upload_to_play_store
![](https://paper-attachments.dropbox.com/s_1F39FD8C48E9005E86B768F14AEACB53E43762CC4F72DD854E0281EC29937A96_1609754886080_image.png)

## Step 3: 
- Run command

    `fastlane android <name_of_lane_upload_store>`

**** NOTE: if you run fastlane android <lane_name> is error, plesase command:**


    bundle exec fastlane android <name_of_lane_upload_store>

- After completing the above setup steps, you can also use fastlane quickly using the script available in the FluxStore (provided you do not change the lane name in Fastfile but only update your application information. )

`bash fastlane.sh --android`

```
## Use script fastlane
Usage: bash fastlane.sh <option>

Script build and upload to Firebase or Store with Fastlane.
Options: 

-h,--help       display this usage message and exit
--android       Only build Android, then upload them to Firebase and Play Store (alpha test)
--android-dev   Only build Android, then upload them to Firebase  
--android-prod  Only build Android, then upload them to Play Store (alpha test)
```
