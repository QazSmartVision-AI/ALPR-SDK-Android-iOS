<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.AI" width="480">

# Vehicle Recognition SDK — Android, iOS

**Vehicle and license plate recognition for Android and iOS.**<br>
Detects vehicles and plates, reads the plate text, and can add vehicle colour, make and model, body style and plate country.
Everything runs on the device, with no network connection.

![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)
![iOS 16+](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a%20%7C%20x86__64%20%7C%20x86-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

[SDK highlights](#sdk-highlights) · [What's here](#whats-here) · [Options](#options) · [Requirements](#requirements) · [Android](#get-started-on-android) · [iOS](#get-started-on-ios) · [Sample apps](#sample-apps) · [Licenses](#licenses)

</div>

## Sample apps

The iOS sample app can read license plates from the live camera or a photo. In the gallery example below, it detects three vehicles and reads one plate.

<p align="center">
  <a href="docs/screenshots/ios-home.png"><img src="docs/screenshots/ios-home.png" width="24%" alt="ALPR Demo home screen with live camera and gallery options"></a>
  <a href="docs/screenshots/ios-gallery.png"><img src="docs/screenshots/ios-gallery.png" width="24%" alt="Gallery result showing three vehicles and plate 7497"></a>
  <a href="docs/screenshots/ios-settings.png"><img src="docs/screenshots/ios-settings.png" width="24%" alt="Vehicle and plate settings with confidence thresholds"></a>
  <a href="docs/screenshots/ios-quickstart.png"><img src="docs/screenshots/ios-quickstart.png" width="24%" alt="Quickstart guide with Swift integration code"></a>
</p>

## SDK highlights

- 🚗 **Vehicles and plates.** Finds the vehicles and the plates in a photo or a camera frame, and reads the plate text.
- 🎛️ **Only what you need.** Detection and plate reading always run. Colour, make and model, body style and plate
  country are optional, so each one costs time only when you ask for it.
- 🔍 **Plates inside vehicles.** Keep every plate, or only the plates that sit inside a detected vehicle.
- ⚡ **Fast.** The models load once. After that, each call runs on the phone, fast enough for the live camera.
- 🔒 **Private and offline.** Images never leave the device. There's no server and no network connection to depend on.
- 🧩 **Easy to integrate.** One AAR on Android or one XCFramework on iOS, with no other dependencies. A small API
  that you call from Kotlin, Java or Swift.
- 📱 **Wide device support.** Android 7.0 (API 24) or later, and iOS 16 or later on iPhone and iPad. The Android
  library also includes x86 and x86_64 for emulators.

## What's here

| Path | Contents |
| --- | --- |
| `alprsdk-release.aar` | Vehicle Recognition SDK for Android: arm64-v8a, armeabi-v7a, x86_64 and x86 native libraries, the models and the labels |
| `ALPRSDK.xcframework` | Vehicle Recognition SDK for iOS: device (arm64) and simulator (arm64 and x86_64) slices, the models and the labels |
| `ALPR-Demo-Android` | Android demo app (Git submodule) |
| `ALPR-Demo-iOS` | iOS demo app (Git submodule) |

Clone the SDK with both demos using `git clone --recurse-submodules https://github.com/QazSmartVision-AI/ALPR-SDK-Android-iOS.git`. In an existing checkout, pull the latest changes and run `git submodule update --init --recursive`.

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

The plate reader reads Latin-alphabet plates.

## Requirements

**Android**

- Android Studio with JDK 17 and Android SDK 34 (NDK 27 if you build the native code yourself)
- An Android 7.0 (API 24) or later device or emulator. The library has arm64-v8a, armeabi-v7a, x86_64 and x86 builds,
  and runs on 16 KB page-size devices.

**iOS**

- Xcode 15 or later
- An iPhone or iPad with iOS 16 or later. The simulator slice runs in the iOS Simulator.

## Get started on Android

1. Copy `alprsdk-release.aar` into your app, for example into `libs/`, and add it as a dependency. The AAR needs no
   other libraries:

   ```groovy
   dependencies {
       implementation files('libs/alprsdk-release.aar')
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

## Get started on iOS

1. Drag `ALPRSDK.xcframework` into your app target and choose **Embed & Sign**. It needs no other libraries.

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
