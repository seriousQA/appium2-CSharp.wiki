## Necessary tools and packages
* [nodejs and npm](https://nodejs.org/en)
* [dotnet](https://dotnet.microsoft.com/) 8.0
* [Visual Studio Code](https://code.visualstudio.com/) 
* [C# Dev Kit for Visual Studio Code](https://learn.microsoft.com/en-us/visualstudio/subscriptions/vs-c-sharp-dev-kit)
* [openjdk](https://openjdk.org)
* [Android Studio](https://developer.android.com/studio) with AVD
* [Appium ](https://appium.io/docs/en/2.0/quickstart/install) 2.0+ with [uiautomator2 driver](https://appium.io/docs/en/2.0/quickstart/uiauto2-driver)
* [Appium-Inspector](https://github.com/appium/appium-inspector/releases)
* [appium-doctor](https://appium.io/docs/en/2.5/ecosystem/tools) (optional)
* [allure-commandline](https://allurereport.org/docs/install) 2.34.1+

Used nuget packages:
* Appium.WebDriver -Version 8.0.0
* Newtonsoft.Json -Version 13.0.3
* Microsoft.Testing.Extensions.TrxReport -Version 1.8.1

## System variables

(!) Instead of %USERNAME%, use your username.

```sys_var
1) Name=ANDROID_AVD_HOME Value=C:\Users\%USERNAME%\AppData\Local\Android\Sdk\.android\avd
2) Name=ANDROID_HOME Value=C:\Users\%USERNAME%\AppData\Local\Android\Sdk
3) Name=ANDROID_SDK_HOME Value=C:\Users\%USERNAME%\AppData\Local\Android\Sdk
4) Name=APPIUM_BINARY_PATH Value=C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium\build\lib\main.js
5) Name=JAVA_HOME Value=C:\Program Files\Java\jdk-23\
6) Name=NODE_BINARY_PATH Value=C:\Program Files\nodejs\node.exe
7) Name=Path Value=C:\Program Files\dotnet\
8) Name=Path Value=C:\Program Files\nodejs\
9) Name=Path Value=C:\Users\%USERNAME%\AppData\Local\Android\Sdk\platform-tools\
10) Name=Path Value=C:\Users\%USERNAME%\AppData\Local\Android\Sdk\tools\
11) Name=Path Value=C:\Program Files\Java\jdk-23\bin
12) Name=Path Value=C:\Users\%USERNAME%\AppData\Roaming\npm
```

## Emulators
1) Create an emulator "Medium_Phone_API_33" at Android Studio.

Check the path of the saved emulator. E.g., "C:\Users\%USERNAME%\AppData\Local\Android\Sdk\tools".

 - To start emulator from cmd, type
```terminal
cd "C:\Users\%USERNAME%\AppData\Local\Android\Sdk\tools"
emulator -avd Medium_Phone_API_33 -gpu swiftshader_indirect
```
(!) More info about [gpu mode](https://developer.android.com/studio/run/emulator-acceleration?hl=en)

 - To stop emulator from cmd, type
```terminal
adb -s emulator-5554 emu kill
```

