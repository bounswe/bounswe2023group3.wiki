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
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/ea709ed9-ba8e-406b-9d5e-5edb8d473d23" width="400">

- now it is time to create a virtual device using Android Studio VDM, and run our application in it.
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/2a07e99d-d2cc-4c35-90e3-9747a2f16ba2" width="500">

- after clicking on create, select the resolution (1:2 or 9:16 suggested):
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/3bf3ac03-9b3a-4ff7-b4e4-01fbc0178a64" width="500">

- then select the API 34 from recommended tab in this window download if required:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/9289c11c-34c5-49b7-a7c6-e1490a2965bd" width="500">

- continue with portrait in the next screen, and finish:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/eade510e-5743-4f66-80a0-341e4e87b4ad" width="500">

- after that, your newly created android device should be listed here:
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/820fd9b1-11bb-4061-a7d1-02ddd14c50f7" width="500">

- you can run it from inside android studio window. but I recommend running it as a floating window. I do it in that way:

-- File > Close Project

-- More Options > Virtual Device Manager

<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/dc55fb0d-156c-46d2-a0fc-1c88a107d16e" width="500">

-- run it:

<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/33f3b8c7-ebad-431e-a889-4926def48430" width="500">

- then open the project again
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/ea5890ca-c6ed-4f77-b7ac-7d0a22df0b02" width="500">

- android studio will automatically detect the running virtual device, (orange) the `lib/main.dart` file (red). click run (purple). The first run may take more than a minute to launch the app. 
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/19cc6f23-d899-4435-a0f5-d645f093c6f6" width="500">


- enjoy the app
<img src="https://github.com/bounswe/bounswe2023group3/assets/120921965/739d63a6-b5ac-4df1-8027-b84a333668b9" width="500">
