# SynxSay

Native Android and iOS app. All contacts, photos, preferences and history stay on the phone.
No server, database or account is needed.

App ID on both platforms: `com.synxsay.app`. Change it in app.json before your first
store release if you want your own; it cannot change after that.

## Get an APK without installing anything (GitHub)

1. Create a private GitHub repository and upload the contents of this folder,
   including the hidden `.github` folder.
2. Open **Actions**, choose **Build Android**, then **Run workflow**.
3. When it finishes, download **synxsay-android**. It holds an APK and an AAB.
4. Copy the APK to your Android phone and open it. Allow installs from that source.

These builds are signed with a public debug key. They are fine for your own testing.
Google Play needs an AAB signed with your own private upload key.

## Build on your own computer

You need Node.js 22 or newer and Android Studio (which includes the Android SDK and Java).

    npm install
    npx expo prebuild --platform android
    cd android
    ./gradlew assembleRelease     # APK: app/build/outputs/apk/release/
    ./gradlew bundleRelease       # AAB: app/build/outputs/bundle/release/

On Windows use `gradlew.bat` in place of `./gradlew`.

## iOS

You need a Mac with Xcode. An iPhone install needs an Apple ID for signing;
the App Store needs a paid Apple Developer account.

    npm install
    npx expo run:ios --configuration Release --device
