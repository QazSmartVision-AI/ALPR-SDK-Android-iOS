<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.AI" width="480">

# Vehicle Recognition SDK — Android, iOS

Detects vehicles and plates, reads the plate text, and can add vehicle colour, make and model, body style and plate country.
Everything runs on the device, with no network connection.

![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)
![iOS 16+](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a%20%7C%20x86__64%20%7C%20x86-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

**Sample apps** · [Android (Kotlin)](https://github.com/QazSmartVision-AI/ALPR-Demo-Android) · [iOS (Swift)](https://github.com/QazSmartVision-AI/ALPR-Demo-iOS) · [Flutter](https://github.com/QazSmartVision-AI/ALPR-Demo-Flutter) · [React Native](https://github.com/QazSmartVision-AI/ALPR-Demo-React-Native) · [Ionic and Cordova](https://github.com/QazSmartVision-AI/ALPR-Demo-Ionic-Cordova) · [.NET MAUI](https://github.com/QazSmartVision-AI/ALPR-Demo-MAUI)

[Sample app screenshots and video](#sample-app-screenshots-and-video) · [What's here](#whats-here) · [API](#api) · [Options](#options) · [Requirements](#requirements) · [Android](#get-started-on-android) · [iOS](#get-started-on-ios) · [Licenses](#licenses)

</div>

## Sample app screenshots and video

<p align="center">
  <a href="https://github.com/user-attachments/assets/62a6afdd-3490-4a59-b95b-03ffbf43e574"><img src="https://github.com/user-attachments/assets/62a6afdd-3490-4a59-b95b-03ffbf43e574" width="640" alt="Live Camera mode detecting vehicles and reading license plates in highway traffic"></a><br>
  <em>Recorded in the sample app’s Live Camera mode.</em>
</p>

<p align="center">
  <a href="https://github.com/user-attachments/assets/3ea1dfca-6fab-4c61-8358-170954630c66"><img src="https://github.com/user-attachments/assets/3ea1dfca-6fab-4c61-8358-170954630c66" width="24%" alt="ALPR Demo home screen with live camera and gallery options"></a>
  <a href="https://github.com/user-attachments/assets/7126ef1e-97a5-4157-a2dd-5fd7d959c130"><img src="https://github.com/user-attachments/assets/7126ef1e-97a5-4157-a2dd-5fd7d959c130" width="24%" alt="Gallery result showing three vehicles and plate 7497"></a>
  <a href="https://github.com/user-attachments/assets/639e7b2e-a6b6-441c-80f9-9356434dc7e5"><img src="https://github.com/user-attachments/assets/639e7b2e-a6b6-441c-80f9-9356434dc7e5" width="24%" alt="Vehicle and plate settings with confidence thresholds"></a>
  <a href="https://github.com/user-attachments/assets/bbc2896d-34e2-47ff-9ee7-43f50241f29e"><img src="https://github.com/user-attachments/assets/bbc2896d-34e2-47ff-9ee7-43f50241f29e" width="24%" alt="Quickstart guide with Swift integration code"></a><br>
  <em>The sample app’s Home, Gallery, Settings, and Quickstart screens.</em>
</p>

## What's here

| Path | Contents |
| --- | --- |
| `qsvalpr.aar` | Vehicle Recognition SDK for Android: arm64-v8a, armeabi-v7a, x86_64 and x86 native libraries, the models and the labels |
| `qsvalpr.xcframework` | Vehicle Recognition SDK for iOS: device (arm64) and simulator (arm64 and x86_64) slices, the models and the labels |
| [`ALPR-Demo-Android`](https://github.com/QazSmartVision-AI/ALPR-Demo-Android) | Android sample app |
| [`ALPR-Demo-iOS`](https://github.com/QazSmartVision-AI/ALPR-Demo-iOS) | iOS sample app |
| [`ALPR-Demo-Flutter`](https://github.com/QazSmartVision-AI/ALPR-Demo-Flutter) | Flutter sample app and plugin |
| [`ALPR-Demo-Ionic-Cordova`](https://github.com/QazSmartVision-AI/ALPR-Demo-Ionic-Cordova) | Ionic sample app and Cordova plugin |
| [`ALPR-Demo-MAUI`](https://github.com/QazSmartVision-AI/ALPR-Demo-MAUI) | .NET MAUI sample app and SDK binding |
| [`ALPR-Demo-React-Native`](https://github.com/QazSmartVision-AI/ALPR-Demo-React-Native) | React Native sample app and TypeScript package |

The sample apps are Git submodules. After cloning this repository, run `git submodule update --init --recursive` to download all six demos.

## API

| Call | Android | iOS |
| --- | --- | --- |
| Create (checks the license, loads the models) | `Alpr.create(context, license, threads = 4)` | `ALPR(threads: 4, license: license)` |
| Recognize | `recognize(bitmap, options, thresholds, region)` | `recognize(image, options:, thresholds:, region:)` |
| Recognize a camera frame | `recognizeYuv420(frame, rotation, mirror, options, thresholds, region)` | — |
| Release | `close()` | None: the engine is freed when the object is released |

`recognize` takes a `Bitmap` on Android, and a `UIImage` or `CGImage` on iOS. `options`, `thresholds` and `region` are optional. Call it off the main thread.

On Android, `recognizeYuv420` takes a `YuvFrame`: the Y, U and V planes of a YUV 4:2:0 camera frame with their row and pixel strides, as CameraX's `ImageProxy` gives them. The SDK converts the frame itself, in native code, so the live camera doesn't need to build a bitmap. `rotation` (0, 90, 180 or 270 degrees) and `mirror` turn the frame upright first; boxes in the result are in the upright frame's pixels.

The result has `width`, `height`, `processingMs`, `vehicles` and `plates`:

- **Vehicle:** `bounds` on Android, `bbox` on iOS (pixels, in the full image), `score`, and `color`, `makeModel`, `bodyStyle` (each `null` unless its option is on).
- **Plate:** `bounds` on Android, `bbox` on iOS, `score`, `text`, `recognitionScore`, `meanCharScore`, `minCharScore`, `country`, `region`, `origin`, `needsReview`.

## Options

Detection and plate reading always run. These options add more work:

| Option | Adds | When off |
| --- | --- | --- |
| `color` | Vehicle paint colour, with its score | `null` |
| `makeModel` | Vehicle make and model, with the score | `null` |
| `bodyStyle` | Vehicle body style (sedan, SUV, …), with the score | `null` |
| `country` | Plate country and region, with the score | `null` |
| `plateScope` | `any` (default): every plate in the frame. `inVehicle`: only plates whose centre is inside a detected vehicle | — |

Thresholds are an `AlprThresholds` object. Pass your own to change them. If you pass none, the defaults below apply:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `score` | 0.5 | Minimum detection score (0 to 1). Higher finds fewer objects. |
| `iou` | 0.5 | Overlap threshold for duplicate boxes (0 to 1). |
| `minRecognitionScore` | 0.1 | Plates whose reading score is lower are dropped (0 to 1). |

Each value must be between 0 and 1. Otherwise the call throws (`IllegalArgumentException` on Android, `ALPRError.invalidThreshold` on iOS).

### Region

Pass an `AlprRegion(left, top, right, bottom)` to recognize only part of the image. Each value is a fraction (0 to 1) of the width or height.

```kotlin
val region = AlprRegion(left = 0.2f, top = 0.4f, right = 0.8f, bottom = 1f)
alpr.recognize(bitmap, region = region)
```

A vehicle is kept when it intersects the region, and plates are read only from kept vehicles. Boxes stay in full-image pixels. `right` must be greater than `left`, and `bottom` greater than `top`; otherwise the call throws.

## Requirements

**Android**

- Android Studio with JDK 17 and Android SDK 34 (NDK 27 if you build the native code yourself)
- An Android 7.0 (API 24) or later device or emulator. The library has arm64-v8a, armeabi-v7a, x86_64 and x86 builds,
  and runs on 16 KB page-size devices.

**iOS**

- Xcode 15 or later
- An iPhone or iPad with iOS 16 or later. The simulator slice runs in the iOS Simulator.

## Get started on Android

1. Copy `qsvalpr.aar` into your app, for example into `libs/`, and add it as a dependency. The AAR needs no
   other libraries:

   ```groovy
   dependencies {
       implementation files('libs/qsvalpr.aar')
   }
   ```

2. Create one `Alpr`, reuse it, and call it off the main thread:

   ```kotlin
   val alpr = Alpr.create(context, license)              // checks the license, then loads the models

   val result = alpr.recognize(bitmap, options = AlprOptions(
       color = true,
       makeModel = true,
       plateScope = PlateScope.IN_VEHICLE,
   ))

   for (plate in result.plates) {
       println("${plate.text} ${plate.country ?: "-"}")
   }
   alpr.close()
   ```

   `Alpr.create` throws `AlprLicenseException` when the license is missing, invalid for the app's package name, or
   expired. To change the thresholds, pass an `AlprThresholds` to `recognize`:

   ```kotlin
   val result = alpr.recognize(bitmap, thresholds = AlprThresholds(score = 0.6f, minRecognitionScore = 0.2))
   ```

   To recognize only part of the image, pass an `AlprRegion`. Each value is a fraction (0 to 1) of the width or height:

   ```kotlin
   val result = alpr.recognize(bitmap, region = AlprRegion(left = 0.2f, top = 0.4f, right = 0.8f, bottom = 1f))
   ```

## Get started on iOS

1. Drag `qsvalpr.xcframework` into your app target and choose **Embed & Sign**. It needs no other libraries.

2. Create one `ALPR`, reuse it, and call it off the main thread:

   ```swift
   import ALPRSDK

   let alpr = try ALPR(license: license)                  // checks the license, then loads the models

   let result = try alpr.recognize(photo, options: AlprOptions(
       color: true,
       makeModel: true,
       plateScope: .inVehicle))                           // default thresholds

   // To change them:
   let strict = try alpr.recognize(photo, thresholds: AlprThresholds(score: 0.6, minRecognitionScore: 0.2))

   // To recognize only part of the image (fractions of width and height, 0 to 1):
   let part = try alpr.recognize(photo, region: AlprRegion(left: 0.2, top: 0.4, right: 0.8, bottom: 1.0))

   for plate in result.plates {
       print(plate.text, plate.country ?? "-")
   }
   ```

   `ALPR(license:)` throws `ALPRError.license` when the license is missing, invalid for the bundle identifier, or
   expired. `recognize` takes a `UIImage` or a `CGImage`.

## Licenses

The SDK needs a license for the `lpr` product (Vehicle Recognition SDK). Pass it to `Alpr.create(context, license)` on Android or
`ALPR(license:)` on iOS, as a string that starts with `QSVL1.`. Each license covers one platform, and one or more
application IDs (Android) or bundle identifiers (iOS). The sample apps include development licenses so they run as soon
as you build them, but those licenses don't unlock your own app.

### Get a license

Licenses are per platform. If you ship on both Android and iOS, get one license for each.

**Free 30-day trial (self-service).** Sign up at [lic.qazsmartvision.com](https://lic.qazsmartvision.com/)
with your company name and work email. The sign-in code arrives by email. Then:

1. Choose **ALPR SDK**, and **Android** or **iOS**.
2. Enter your application ID or bundle identifier, for example `com.yourcompany.yourapp`. You can
   enter several, one per line or separated by commas, or a prefix ending in `.*` to cover every
   ID under it.
3. Click **Generate trial license**. The key appears in a dialog. Copy it, and it stays under
   **License history**. Download the `.txt` file if you prefer.

**Perpetual license (paid).** For a license with no expiry date, or for longer terms, email
[info@qazsmartvision.com](mailto:info@qazsmartvision.com) with your company, the platforms you need, and your application
IDs or bundle identifiers. Our team issues the license after payment.

Android application IDs use only letters, digits and underscores, and each part starts with a letter, so a hyphen is
rejected. iOS bundle identifiers use letters, digits, hyphens and dots, and must not contain underscores. Use the IDs
from your project's Android application ID and iOS bundle identifier.

## Support

Questions about the SDK, licenses or the samples: [info@qazsmartvision.com](mailto:info@qazsmartvision.com).
