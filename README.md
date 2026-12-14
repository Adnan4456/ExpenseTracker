<img width="1080" height="2400" alt="Screenshot_20261214_213755" src="https://github.com/user-attachments/assets/e094c16f-102d-4eea-b801-a3079135eecc" />
<img width="1080" height="2400" alt="Screenshot_20261214_213742" src="https://github.com/user-attachments/assets/256f3a3f-5b6b-47dc-b611-4868f856f13b" />
<img width="1080" height="2400" alt="Screenshot_20261214_213727" src="https://github.com/user-attachments/assets/0d765ef9-cc6b-4e71-a02d-a9076c77103e" />
<img width="1080" height="2400" alt="Screenshot_20261214_213508" src="https://github.com/user-attachments/assets/69648ea5-4b50-42b8-84ab-dc6adc597c47" />
# 💰 Expense Tracker – Android Application

**Expense Tracker** is an Android application developed using Kotlin and Jetpack Compose to provide a structured and user-friendly way to manage personal expenses.

The project demonstrates modern Android development practices, combining a declarative UI approach with dependency injection, local data persistence, and lifecycle-aware application components.

It is built with a modular separation of application responsibilities to support maintainability, readability, and future feature development.

## ✨ Key Highlights

- **Modern UI:** Built using Jetpack Compose and Material Design 3.
- **Kotlin Development:** Uses Kotlin for Android application development.
- **Dependency Injection:** Dagger Hilt for managing dependencies.
- **Local Data Persistence:** Room Database for structured local storage.
- **Preference Management:** DataStore for storing application preferences.
- **Asynchronous Operations:** Kotlin Coroutines for asynchronous programming.
- **Navigation:** Navigation Compose for managing application navigation.
- **Background Processing:** WorkManager for scheduling and managing background tasks.

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Kotlin |
| UI Framework | Jetpack Compose |
| Design System | Material Design 3 |
| Architecture | Presentation-based architecture |
| Dependency Injection | Dagger Hilt |
| Local Database | Room |
| Preferences | DataStore |
| Asynchronous Programming | Kotlin Coroutines |
| Navigation | Navigation Compose |
| Background Tasks | WorkManager |
| Build System | Gradle |
| Annotation Processing | KAPT |

## 🏗️ Architecture & Design

The application separates UI responsibilities from application logic and data management.

The implementation uses:

- **Jetpack Compose:** Declarative UI development.
- **ViewModel:** Manages and retains UI-related state.
- **Dagger Hilt:** Provides dependency injection and dependency management.
- **Room Database:** Handles structured local data persistence.
- **Coroutines:** Supports asynchronous and non-blocking operations.
- **DataStore:** Provides persistent storage for application preferences.

This separation helps keep components maintainable and makes future enhancements easier to implement.

## 📂 Project Structure

The main application package is organized around presentation and application entry-point responsibilities.

```text
app/
└── src/
    └── main/
        ├── java/
        │   └── com/example/expensetracker/
        │       ├── presentation/
        │       │   ├── main/
        │       │   └── navigation/
        │       └── ui/
        │           └── theme/
        │
        ├── res/
        │   ├── drawable/
        │   ├── mipmap/
        │   ├── values/
        │   └── xml/
        │
        └── AndroidManifest.xml
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Android Studio
- JDK 17 recommended for the development environment
- Android SDK 34
- Android device or emulator running Android 9.0 (API 28) or higher
- Internet connection for initial Gradle dependency resolution

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Adnan4456/ExpenseTracker.git
```

**2. Navigate to the project directory**

```bash
cd ExpenseTracker
```

**3. Open the project**

Open the cloned project in Android Studio.

**4. Sync Gradle**

Allow Android Studio to download the required dependencies and complete Gradle synchronization.

**5. Run the application**

Connect an Android device or launch an emulator, then click the Run button in Android Studio.

## 🔧 Build from Terminal

You can also build the project using Gradle:

```bash
./gradlew clean
./gradlew assembleDebug
```

## 🎯 Project Objectives

This project provides practical experience with:

- Modern native Android application development.
- Declarative UI development using Jetpack Compose.
- Dependency management using Dagger Hilt.
- Local database integration using Room.
- Asynchronous programming with Kotlin Coroutines.
- Android application navigation and lifecycle management.
- Persistent application preferences using DataStore.

## 🔮 Future Improvements

Potential areas for further development include:

- Expense categorization and advanced filtering.
- Monthly spending summaries and visual analytics.
- Budget management and spending alerts.
- Data export and backup functionality.
- Improved automated unit and UI test coverage.

## 👨‍💻 Author

**Adnan Ahmad Khan**

Android Application Developer

- GitHub: [@Adnan4456](https://github.com/Adnan4456)
- Project: [Expense Tracker](https://github.com/Adnan4456/ExpenseTracker)

---

*Developed with Kotlin and modern Android development technologies.*
