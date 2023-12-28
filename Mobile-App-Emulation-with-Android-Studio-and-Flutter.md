Steps To Prepare Your System For Running Mobile Application In The Android Studio Emulator

**Installing Android Studio and Android SDK
- Install [Android Studio](https://developer.android.com/studio) (Giraffe or later suggested)
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/1ae53e76-f75f-443c-9211-0521658bad00" width="500">

- Enable installation of android virtual device:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/ea73a6a9-0b84-4715-9a62-91b8dd511f74" width="500">


- if you see this screen, continue with it:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/33b10755-3513-4f58-8126-8d30c31476ab" width="500">

- if you see this screen, go with **more options > SDK manager**:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/8321fae4-2da2-428d-a442-1a88d22f3045" width="500">

- in the SDK Manager screen, make sure Android API 34 is checked (if not, install it from this screen. similar to all jetbrains IDEs):
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/50253fc8-afae-441e-bcba-ae79662e99d7" width="500">

- Set your **ANDROID_HOME** variable to the folder that sdk is installed:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/2a6e6f62-34e4-41f4-af4d-a1a4e755597e" height="300">
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/48da73a8-f776-4a74-9308-880ceeb19711" height="300">

- and from the SDK Manager window, install android sdk command line tools. tick it and click apply as we did for android API 34:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/72a0dc70-9625-42db-bd8f-e989d2c65475" width="500">



** Installing Flutter
- Install [flutter](https://docs.flutter.dev/get-started/install).
- Select your OS. Let's continue with [windows](https://docs.flutter.dev/get-started/install/windows) as example. 
- Then select [mobile](https://docs.flutter.dev/get-started/install/windows/mobile?tab=download) as target platform.
- Scroll down to this [section](https://docs.flutter.dev/get-started/install/windows/mobile?tab=download#download).
- download the zip, extract it to somewhere not requiring privileged access. This is your **flutter sdk**
- add `<flutter sdk path>/bin`  to your PATH variable.
- run this command:
```bash
flutter doctor --android-lisences
```
- type `y` when asked.




**Opening Mobile App
- After cloning the repo, **Open Project**:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/f4095b7b-d5dd-4040-8947-c969de69ea3c" width="700">

- go to **Tools > SDK Manager** set your flutter SDK path:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/fa2a4f52-edc3-44c0-9dba-d3f908e452dd" width="500">

- then set your dart sdk path (it is flutter/bin/cache/dart) and enable dart support for project:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/09f12863-ae93-4e60-9202-d0f9223462b2" width="500">

- then run this command in the project directory:
```bash
flutter pub get
```
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/ea709ed9-ba8e-406b-9d5e-5edb8d473d23" width="200">

... (device manager, create virtual device, run virtual device, run lib/main.dart)






