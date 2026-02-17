# AI VIEW INTERFACE (AVI)

**AI VIEW INTERFACE (AVI)** is an Android application for object detection (cats, dogs, and other objects) using an AI model that runs **ONLY on the Android device (fully offline)**.
The application uses a **dedicated local database with reference images stored in JPG format**.

---

## Key Features

* Real-time object detection using the device camera
* Fully local AI model (no cloud processing)
* Dedicated local database with reference JPG images
* Fast on-device processing
* Dark theme support
* 100% offline and privacy-focused

---

## Project Architecture

### 1. AI Model

* Format: **TensorFlow Lite (.tflite)**
* Runs locally using TensorFlow Lite Interpreter
* Supports GPU / NNAPI acceleration (if available)
* No internet connection required

---

### 2. Dedicated Database

* Local database: Room (SQLite)
* Stores:

  * Object label
  * Path to JPG reference image
  * Category
  * Metadata
* JPG images stored in:

  * `assets/`
  * or internal app storage

---

### 3. Camera System

* Built with CameraX
* Frames sent directly to AI model
* Background processing via Executor thread

---

## Technology Stack

* Language: Kotlin
* IDE: Android Studio
* AI Framework: TensorFlow Lite
* Database: Room
* UI: XML + Material Design
* Minimum Android Version: API 24+

---

## Project Structure

```
AVI/
│
├── app/
│   ├── data/
│   │   ├── database/
│   │   ├── dao/
│   │   └── entities/
│   │
│   ├── ml/
│   │   ├── model.tflite
│   │   └── ModelProcessor.kt
│   │
│   ├── ui/
│   │   ├── MainActivity.kt
│   │   ├── CameraFragment.kt
│   │   └── ResultFragment.kt
│   │
│   └── utils/
│
└── README.md
```

---

## Installation & Setup

1. Open the project in Android Studio
2. Place your `.tflite` model in:

```
app/src/main/assets/
```

3. Add JPG reference images to:

```
app/src/main/assets/reference_images/
```

4. Run the app on a physical Android device

A real device is recommended for proper camera and AI performance.

---

## Example Database Entity

```kotlin
@Entity(tableName = "reference_images")
data class ReferenceImage(
    @PrimaryKey(autoGenerate = true) val id: Int,
    val label: String,
    val imagePath: String,
    val category: String
)
```

---

## Privacy

AI VIEW INTERFACE:

* Does NOT upload images
* Does NOT use cloud services
* Processes everything locally on the Android device

---

## Future Plans

* Add more object categories
* Support custom user-trained models
* Export detection results
* Improve performance with GPU Delegate

---

## Developers:
@Akw3s
@mat438
