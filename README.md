# Trackly – Personal Finance Tracker

**Track income. Manage expenses. Stay on budget.**

## Overview

Trackly is a native Android application built with Kotlin to simplify everyday personal finance management. It brings income and expense tracking, monthly budgeting, spending analysis and transaction history into a single mobile application.

Trackly supports offline use through local data storage, with no external database or backend server required.

## Features

- **Onboarding and user accounts:** Introductory screens, local registration and sign-in.
- **Transaction management:** Add, view, edit and delete income and expense records.
- **Expense categorisation:** Organise transactions by category, amount and date.
- **Financial dashboard:** View monthly income, expenses, balance and recent transactions.
- **Monthly budgets:** Set a spending limit and monitor budget usage and remaining funds.
- **Spending analysis:** Visualise category-based expenses using pie and bar charts.
- **Transaction filters:** Browse records by month and filter by income or expenses.
- **Notifications:** Configure budget alerts and daily reminders to record expenses.
- **Currency preferences:** Select a preferred currency for displaying amounts.
- **Backup and restore:** Export and restore transaction records using JSON files.

## Technologies Used

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| XML | User interface layouts |
| Android Studio | Development environment |
| AndroidX and Material Components | UI components and navigation |
| SharedPreferences | Local data storage |
| Gson | JSON serialisation and deserialisation |
| MPAndroidChart | Pie charts and bar charts |
| RecyclerView | Transaction lists |
| View Binding | Access to XML layout components |
| Gradle | Build and dependency management |

## Project Structure

```text
financetracker/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/trackly/
│   │   │   │   ├── data/
│   │   │   │   ├── model/
│   │   │   │   ├── notification/
│   │   │   │   └── ui/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   ├── test/
│   │   └── androidTest/
│   └── build.gradle.kts
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── .gitignore
└── README.md
```

The source code is organised into separate packages for data storage, data models, notifications and user interface logic.

## Getting Started

### Requirements

- Android Studio with a compatible Gradle JDK (17)
- Android SDK 35 for compilation
- Android device or emulator running Android 13 (API 33) or later
- Internet connection for the initial Gradle dependency download

### Installation

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Install the required Android SDK if prompted.
4. Allow Gradle to synchronise the project and download dependencies.
5. Select an Android emulator or connect a physical Android device.
6. Click **Run** to launch Trackly.
7. Register a local account and sign in to access the dashboard.

No external database, API keys or backend configuration is required.

### Build from the Command Line (Windows)

From the project root, run:

```powershell
.\gradlew.bat assembleDebug
```

## Application Architecture

Trackly uses a modular, activity-based architecture with dedicated components for:

- **Presentation:** Android activities, XML layouts, View Binding and RecyclerView adapters.
- **Data management:** Transaction repository and preference manager for local persistence.
- **Data models:** Transaction, budget and category models.
- **Notifications:** Budget alerts and scheduled expense-tracking reminders.

## Project Purpose

Developed as an academic mobile application project, Trackly demonstrates practical skills in native Android development, user interface design, local data management, data visualisation and notification handling.
