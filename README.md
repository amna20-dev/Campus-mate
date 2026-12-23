# 🎓 CampusMate

**CampusMate** is a comprehensive Android application designed to help students manage their daily academic and campus life efficiently. From tracking attendance and assignments to managing campus events and personal expenses, CampusMate keeps everything organized in one place.

---

## ✨ Key Features

* **🔐 User Authentication & Session Management:** Secure user registration, login, and persistent session handling (`LoginActivity`, `RegisterActivity`, `SessionManager`).
* **📊 Interactive Dashboard:** Centralized overview providing quick navigation to all student tools (`DashboardActivity`).
* **📝 Assignment Tracker:** Add, view, and update the completion status of academic assignments (`AssignmentActivity`).
* **📅 Attendance Manager:** Keep track of subject-wise class attendance to stay above required thresholds (`AttendanceActivity`).
* **🎉 Campus Events:** Stay updated with upcoming college/university events and manage event entries (`EventActivity`).
* **💰 Expense Tracker:** Log and monitor daily student expenses to maintain a monthly budget (`ExpenseActivity`).
* **👤 Profile & Settings:** View user profile details and customize app preferences (`ProfileActivity`, `SettingsActivity`).
* **🗄️ Local Database Storage:** Fast, offline-first data persistence powered by SQLite (`DatabaseHelper`).

---

## 🛠️ Tech Stack

* **Language:** Java
* **Platform:** Android SDK
* **Architecture & Components:** Activities, RecyclerViews with Custom Adapters, Models, Utility Classes
* **Local Storage:** SQLite (`SQLiteOpenHelper`) & SharedPreferences (`SessionManager`)
* **UI/UX:** XML Layouts with Material Design components

---

## 📂 Project Structure

```text
com.example.campusmate
├── activities/      # UI screens (Dashboard, Login, Register, Assignment, Attendance, Event, Expense, Profile, Settings)
├── adapters/        # RecyclerView adapters for lists (AssignmentAdapter, AttendanceAdapter, EventAdapter, ExpenseAdapter)
├── database/        # Local SQLite database setup and CRUD operations (DatabaseHelper)
├── models/          # Data models (Assignment, Attendance, Event, Expense)
├── utils/           # Helper classes (SessionManager)
└── MainActivity.java
```

---

## 🚀 Getting Started

### Prerequisites
* **Android Studio** (Hedgehog / Iguana or newer recommended)
* **JDK 11** or higher
* Android device or emulator running **Android 7.0 (API 24)** or higher

### Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Open in Android Studio:**
   * Launch Android Studio and select **Open**.
   * Navigate to the cloned `CampusMate` folder and click **OK**.
3. **Sync Gradle:**
   * Wait for Android Studio to download dependencies and sync the Gradle files.
4. **Run the App:**
   * Connect an Android device via USB (with USB Debugging enabled) or start an emulator.
   * Click the **Run** button (`Shift + F10`).

---

## 💡 GitHub Upload Tip
Before pushing your project to GitHub, make sure your `.gitignore` file excludes the `app/build/` directory so unnecessary compiled files (like `.apk` and `.dex`) are not uploaded to your repository.
