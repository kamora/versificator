## 2.0.0

- **Breaking**: `cloud_firestore` ^7.2.0 and `firebase_auth` ^7.1.0 (Firebase iOS SDK 13, Android BoM 35), which
  apply no Kotlin Gradle Plugin, so apps on Android Gradle Plugin 9 can build with built-in Kotlin. Apps move their
  other FlutterFire plugins to the same generation. Needs Dart 3.12 and Flutter 3.44 or later. The API is unchanged.

## 1.0.4

- First release on pub.dev, under the MIT license.

## 1.0.3

- README; placeholder document path in the documentation.

## 1.0.2

- Internal: separate `if` statements instead of combined conditions.

## 1.0.1

- Internal: version parsing and comparison as private extensions.

## 1.0.0

- Version check against a Firestore document: required and recommended updates, postponing a recommended one.
