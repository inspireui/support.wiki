# Script to automatically check and install flutter
```
Flutter channel stable 
```
Script Auto install Flutter will help you automatically check and install Flutter.

### Requirements:
**OS**: Mac

**Dev Tools**: git

### Script features:

- Check and install the Java SDK 8 (Homebrew may be manually installed if your machine does not have JavaSDK available)

- Check and install Android SDK

- Check and install Flutter

### Path of script in project

```
tools/install_flutter.sh
```

-------

## Starting...

- First, to use this script, the computer you are using must be MacOS (we are developing for Windows). Next machine you must have GIT. If GIT is not available, please follow the instructions to install GIT.

**Install GIT**
- Open a terminal and type `git --version` to test GIT on your computer. If not yet, the computer will display an error popup and ask if you want to install GIT or not. Click OK to continue the installation

![image](https://user-images.githubusercontent.com/19247680/80456899-90f00d80-8958-11ea-8d41-3df55ca32064.png)

![image](https://user-images.githubusercontent.com/19247680/80456995-b8df7100-8958-11ea-8b72-95c0d1197d46.png)

Wait a moment to install GIT ....

![image](https://user-images.githubusercontent.com/19247680/80457026-cbf24100-8958-11ea-8d18-41237f1a7b45.png)

![image](https://user-images.githubusercontent.com/19247680/80457082-ef1cf080-8958-11ea-92a6-3b72a7541f47.png)

## Use script 

- Start using the Script Auto Install Flutter. Open up terminal in the folder containing script file.  Type the following command to run the script:

```
 sh install_flutter.sh
```

- Script will help you check and install the related dev tools before installing flutter.

- Check the Java SDK, if your computer does not have Java SDK, it will display a popup notice and ask if you want to install. Click OK to turn off the popup. Because the operating system suggests the latest version of Java SDK, it is not suitable for flutter. We recommend that you only install Java SDK 8.

![image](https://user-images.githubusercontent.com/19247680/80457167-107ddc80-8959-11ea-8497-e7dcf5bb463a.png)

- Back to the terminal, press yes to continue. To install Java SDK 8 we use Hombrew to simplify the installation process. If your computer already has Homebrew, the script will automatically skip this step. Otherwise, it will automatically install HomeBrew, this process takes a little time, please wait ..

![image](https://user-images.githubusercontent.com/19247680/80461356-5d64b180-895f-11ea-8817-7e4362acf779.png)


- Enter password computer to install homebrew

![image](https://user-images.githubusercontent.com/19247680/80457631-d234ed00-8959-11ea-8b65-44fcccb17680.png)

After homebrew installation, the script will automatically install Java SDK 8, Android SDK software and finally flutter.
The process is fully automated, so your friend needs to wait a few minutes ..

![image](https://user-images.githubusercontent.com/19247680/80457806-1b853c80-895a-11ea-9476-851d8fd249bb.png)

![image](https://user-images.githubusercontent.com/19247680/80460990-cef03000-895e-11ea-9cd6-bb36ccc67ed9.png)

![image](https://user-images.githubusercontent.com/19247680/80461095-f810c080-895e-11ea-806d-307ec7133fec.png)

After installation is completed, please turn off and reopen the terminal to run flutter.

-----

Note:
- Script will automatically create DevTool folder in home directory to save Android SDK and Flutter on your computer.

- The script automatically saves the flutter path and android tool to bash_profile so you can call them conveniently in the terminal. If you need to edit them, please open the .bash_profile file in the Home directory (/Users/[user-name]) to correct it.
