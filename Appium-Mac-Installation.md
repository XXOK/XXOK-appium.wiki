## Install XCODE
* Install Xcode or Upgrade to 9.X
* Goto the Mac Appstore and search for Xcode and click the Get button.
* After installation, install the Commandline Tools.
* Open a terminal and run `xcode-select --install`

## Install Homebrew
* Open a terminal and run
    ```shell
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
* Test install by running $ `brew --version`. You should see something like Homebrew 1.4.1

## Install Carthage
* Open a terminal and run `brew install carthage` This is needed for iOS automation.

## JAVA Installation
Open a terminal and check java version: `java -version`
If the version is less than 1.8 or the command is not recognized you need to install java.

* Install java with brew `brew cask install java8`

  OR

* Download jdk-8u151-macosx-x64.dmg [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

![screenshots](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/java1.png)

* Open Downloads folder and double-click the DMG file.
* Double click the JDK 8 install icon.
* Click the Continue button.
* Click the Install button.

## Install Node.js 9.10.0 version
노드 버전 10이상부터 버그 발생, 9버전으로 다운받자
* https://nodejs.org/download/release/v9.10.0/

## Install Node.js(본문)
* Open a terminal and run `brew install node`
* Test install by running `npm --version`. Verify version 5.X.X or greater is returned.
* Test Node is installed by running $ node -v. Verify version 8.X.X or greater is returned.

## Install Android Studio
* If you are familiar with IntelliJ, install the Android plugin in IntelliJ and configure the SDK.
 
    OR

* Click [here](https://developer.android.com/studio/index.html#mac-bundle) to download.
* Drag and drop the Android Studio icon over to Applications folder. Close the install dialog.
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/2.png)
* Open Finder and goto Applications folder. Double click Android Studio.
Select "I do not have a previous version of studio or I do not want to import my settings" and click OK button.
* Click Next.
* Select Standard Installation and click the Next button.
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/4.png)
* Click on Finish button.
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/5.png)
Make note of the SDK Folder path, will help in setting to ANDROID_HOME into environment variables later.
* Select Start a new Android Studio Project. Continue with default selections and Click on Finish
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/6.png)
* Click on Install missing platform(s) and sync project
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/8.png)
* Click on Install Build Tools 26.X.X and Sync project
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/17.png)
* Click Accept
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/9.png)
* Wait for Download to complete and then click on Finish
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/10.png)
* Click AVD Manager from Tools | Android | AVD Manager 
* Click Create Virtual Device
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/13.png)
* Select Nexus 6 and click Next
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/18.png)
* Click Download link next to Nougat 7.1.1
* Once Download is completed, select Nougat, Click Next and Finish
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/14.png)
* Click on Play Button to launch the Emulator
![screenshot](https://raw.githubusercontent.com/saikrishna321/VodQa_MobileAutomationWorkShop/master/screenshots/15.png)

## Appium Installation
* Open the command prompt or terminal and type `npm install -g appium` or `sudo npm install -g appium` to install appium globally.
* Wait for installation to be completed successfully
* Check whether Appium is installed properly from command prompt through `appium --version` command.

## Health Check:
* Install Appium Doctor through terminal by executing `npm install -g appium-doctor`
* Once installation is successful, run `appium-doctor --android` to check the health of android appium setup. If everything is **GREEN** then we are good to start.

## Install Appium Desktop:
* Install from Brew `brew install cask appium`. After completion press `CMD+SPACE` and type `Appium` and press `Enter` key to launch. 

  OR
* Download and Install Appium Desktop from [here](https://github.com/appium/appium-desktop/releases)

## Add Environment Variables
* Determine which shell you use. Open a terminal and run `$ echo $SHELL`.
* Based on your shell, you need to edit your profile. e.g. `$ vi ~/.bash_profile or ~/.profile or ~/.zshrc`.
* Add the following variables.
* export ANDROID_HOME=/Users/YourUser/Library/Android/sdk
* export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home
* Add the Android sdk paths to your existing PATH=$PATH variable. e.g. :/Users/YourUser/Library/Android/sdk/tools:/Users/YourUser/Library/Android/sdk/platform-tools:/Users/YourUser/Library/Android/sdk/build-tools:
* Save profile. Press shift + : type wq! and press enter.
* Force close/quit all your terminal windows and open a new one.

## Recommended IDE
* Install Community Edition of `IntelliJ IDEA` from brew `brew cask install intellij-idea-ce`.  After completion press `CMD+SPACE` and type `IntelliJ` and press `Enter` key to launch. 

  OR 
* Install Community Edition of `Intellij IDEA` from [here](https://www.jetbrains.com/idea/download/#section=mac)

---

# Reference
https://github.com/pr4bh4sh/VodQa_MobileAutomationWorkShop/wiki/Appium-Mac-Installation