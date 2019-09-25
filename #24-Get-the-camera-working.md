<https://github.com/Nesteo/Nesteo-App/issues/24>

The camera can be accessed with the image_picker package.

Dependency: `image_picker: ^0.6.1+4`

## How to use it

### Camera
Add a button which should add a photo from the camera.
As `onPressed` callback function, define an `async` function like this one:
```dart
onPressed: () async {
  var picture = await ImagePicker.pickImage(
    source: ImageSource.camera,
  );
}
```
The `ImagePicker` will return the image as a `File` object and save it into `picture`.


### Gallery

Getting a picture from the gallery is also simple. Just use another source for that:
```dart
onPressed: () async {
  var picture = await ImagePicker.pickImage(
    source: ImageSource.gallery,
  );
}
```

### iOS

For iOS only a few more changes are needed.

**Important note:** You can't access the camera in an iOS simulator (as far as the article said, should be confirmed by ourselves later)

Open `ios/Runner/Info.plist` and add anywhere inside `<dict> </dict>`:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Can I use the PhotoLibrary please?</string>
<key>NSMicrophoneUsageDescription</key>
<string>Can I use the mic please?</string>
<key>NSCameraUsageDescription</key>
<string>Can I use camera please?</string>
```