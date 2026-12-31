# HealthEase

## Overview

An Android app for keeping medical reports in one place and sharing them with consent. Patients scan or upload reports and manage them for family members and children; doctors and hospitals request access, and the patient accepts or declines. Scanned text is classified into a medical specialty on the phone.

The backend server the app talks to is not part of this repository, so the app cannot be run end to end from this code alone.

## Features

- Registration and one-time-code sign-in for patients and doctors
- Scan a report with the camera, extract its text with ML Kit and classify it with a TensorFlow Lite model
- Upload report images to Cloudinary and record them on the server
- Add family members and children and view their reports
- Access requests delivered as push notifications, with accept and decline actions

The classifier covers 12 specialties: Cardiovascular/Pulmonary, Neurology, Urology, Radiology, Psychiatry/Psychology, Pediatrics/Neonatal, Orthopedic, Ophthalmology, Obstetrics/Gynecology, Hematology/Oncology, Gastroenterology and ENT.

## Technology stack

Kotlin, Android (minSdk 26, targetSdk 35), Firebase Auth, Firestore and Cloud Messaging, ML Kit text recognition, TensorFlow Lite 2.13, Cloudinary, Retrofit, OkHttp, Volley and Glide.

## Architecture

```mermaid
flowchart LR
    Cam[Camera] --> OCR[ML Kit OCR]
    OCR --> M[TFLite classifier]
    Cam --> CL[Cloudinary]
    App[Android app] --> API[Backend API - not included]
    FCM[Firebase Cloud Messaging] --> App
```

Text extraction and classification run on the device. The model and its vocabulary and labels are in `app/src/main/assets`.

## Project structure

```text
app/
  build.gradle.kts
  src/main/AndroidManifest.xml
  src/main/assets/                  model_main.tflite, tfidf_vocab.json, labels.json
  src/main/java/com/xyz/healthease/  activities, adapters, API clients, messaging
  src/main/res/                     layouts and resources
local.properties.example            Cloudinary settings
```

## Installation

Needs Android Studio, JDK 17 and a device or emulator running Android 8.0 or later.

```bash
git clone https://github.com/Ru-04/HealthEase.git
```

1. Open the folder in Android Studio.
2. Add the Cloudinary entries shown in `local.properties.example` to your `local.properties` (git-ignored).
3. Replace `google-services.json` with the file from your own Firebase project.
4. Set your backend's address in `ApiClient.kt` and `RetrofitClient.kt`.

Values read from `local.properties` are still compiled into the APK. Before real use, sign Cloudinary uploads on a server instead of shipping the secret.

## Running

Sync Gradle, then run the `app` configuration from Android Studio. Features that call the server need a compatible backend.

## Results

As a quick check, the bundled model (about 520 KB) returned the expected specialty for 5 of 6 sample sentences; a cardiology sentence was classed as Radiology. This is a smoke test, not a measure of accuracy, and no evaluation data is included.

## Testing

Only the model has been checked, as above. The app has not been built or run since the Cloudinary settings were moved to `local.properties`.

## Limitations

- The backend is not included.
- The app passes raw word counts to the model and ignores the IDF weights stored with the vocabulary, which may lower accuracy.
- The "Hospital" sign-up button opens doctor registration; the hospital registration screen is never opened.
- Server addresses are local-network HTTP. Use HTTPS before handling real health data.

## Future improvements

- Publish or document the backend API.
- Apply the IDF weights and evaluate the classifier on labelled reports.
- Move upload signing to the server.

## Author

GitHub: https://github.com/Ru-04

With contributions from [Vaishnavi-Porwal](https://github.com/Vaishnavi-Porwal).
