## Connect Firebase to Android Studio and Your Project
- Install and Configure Node.js with [node-version-manager](https://github.com/coreybutler/nvm-windows)
- Goto [firebase console](https://console.firebase.google.com/)
- Create a firebase account with your own gmail
- Install Firebase CLI via terminal with : `npm install -g firebase-tools`
- Login using the previously used gmail
- Allow this step with `y`

![image](https://user-images.githubusercontent.com/17951275/210831666-b2bcb5ce-e098-444c-843f-aadac5dea1a1.png)
- Goto Android Studio > Terminal > `dart pub global activate flutterfire_cli`
- in your project directory run : `flutterfire configure`

## Install Firebase Auth dependencies
 - Android Studio > Terminal: `flutter pub add firebase_auth`
 - Run the App without any errors

## Code
- Goto Login Page and at line number 4 paste: `import 'package:firebase_auth/firebase_auth.dart';`