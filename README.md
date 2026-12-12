## 🚀 What is PlanMate?

Traditional calendar apps require you to manually create tasks, assign times, and organize your schedule. **PlanMate** is an AI-powered scheduling assistant that lets you plan your day using natural language.

Just tell PlanMate what you need to do. Its AI understands your instructions, extracts tasks, organizes them into a structured schedule, calculates durations, and helps manage reminders.

Whether you want to plan your entire day, make changes to an existing schedule, or split a task across multiple sessions, PlanMate makes the process conversational and intuitive.

## ✨ Core Features (The "Wow" Factor)

### 🧠 1. Intelligent Natural Language Parsing

Type a single paragraph containing multiple tasks, relative times (e.g., *"in 2 hours"*), and exact times. PlanMate's AI breaks your instructions down into structured tasks and schedules.

### 🔄 2. Dynamic Conversational Rescheduling

Meetings run late? Plans change? Just tell the chatbot: *"Push my coding session back by 15 minutes."*

The AI understands the context, identifies the existing task, and updates its schedule without you having to manually edit every time field.

### ⏰ 3. Customizable Reminders & Full-Screen Alarms

PlanMate supports multiple reminder styles depending on how you want to be notified:

* **Notification:** A vibration-based reminder.
* **Sound:** A standard notification with sound.
* **Ringtone:** A looping sound alert.
* **Alarm:** A full-screen alarm-style alert with looping audio.
* **Callout:** A spoken reminder using text-to-speech while the app is running in the foreground.

You can configure reminders for individual task sessions as well as for the overall task. Alarm presentation and background behaviour depend on Android permissions and device settings.

### 🗂️ 4. Multi-Session Task Management

Some tasks cannot be completed in one sitting. PlanMate lets you divide a single task into multiple sessions.

Tell the AI to *"Schedule deep work for 1 hour now, and 2 hours tonight."*

It can create one task with multiple separately scheduled sessions, each with its own reminders. You can also manage deadlines, categories, subtasks, and flexible or unscheduled tasks.

---

## 🛠️ Testing the Magic (Demo Prompts)

Want to see the power of PlanMate? Install the APK and try typing these exact prompts into the AI Chatbot:

**The Complex Organizer:**

> *"Schedule a 'Quick Sync' meeting starting exactly at 15:20 for 10 minutes, and set a strict alarm reminder for it so I don't miss it. Next, add a 'Product Strategy' task with two different sessions: the first session starting 30 minutes from now for 60 minutes, and the second session exactly at 18:00 for 2 hours. Just set standard notifications for the strategy sessions."*

**The Contextual Rescheduler:**

> *"That sync ran slightly over. Push my entire 'Product Strategy' task back by exactly 10 minutes, and upgrade the reminder for its first session to a strict alarm so I jump right into it!"*

---

## 📥 Installation

1. Navigate to the **[Releases](https://github.com/pranavdawara-py/planMate-lastMinuteSaver/releases)** tab.
2. Download `planMate.apk`.
3. Transfer it to your Android device and tap to install.
4. Allow notification and exact-alarm permissions when requested. Full-screen alarm presentation may also depend on your Android version and device settings.

---

## 💻 Tech Stack

* **Frontend:** Flutter & Dart
* **AI Model:** Google Gemini 2.5 Flash
* **Backend:** Node.js & Express (Gemini API proxy)
* **Local Database:** Hive (on-device storage)
* **Authentication:** Firebase Authentication
* **Cloud Integration:** Cloud Firestore (queued account-data synchronization)
* **State Management:** Provider
* **Scheduling & Alerts:** `alarm`, `flutter_local_notifications`
* **Background Services:** `flutter_background_service`
* **Additional Tools:** Flutter TTS, PDF generation and sharing

---

## ⚙️ Running Locally

### Prerequisites

* Flutter SDK
* Android Studio or VS Code with Flutter support
* Node.js 18 or higher and npm
* A Firebase project (for account functionality and Firestore integration)
* A Google Gemini API key (for AI functionality)

### 1. Clone the Repository

```bash
git clone https://github.com/pranavdawara-py/planMate-lastMinuteSaver.git
cd planMate-lastMinuteSaver

```

### 2. Install Flutter Dependencies

```bash
flutter pub get

```

### 3. Configure Firebase

Firebase configuration files are not included in the repository.

1. Create or select a Firebase project.
2. Enable **Email/Password Authentication**.
3. Create a **Cloud Firestore** database.
4. Configure the Flutter project using FlutterFire CLI:

```bash
flutterfire configure

```

This generates the Firebase configuration files required by the application.

### 4. Configure the AI Backend

PlanMate communicates with Gemini through a separate Node.js backend instead of exposing the API key directly in the Flutter application.

Navigate to the backend directory:

```bash
cd backend

```

Create a `.env` file using `.env.example` as a reference and configure your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
ALLOWED_ORIGIN=http://localhost
PORT=8080

```

Install backend dependencies and start the server:

```bash
npm install
npm start

```

The backend runs on port `8080` by default.

The backend also loads `backend/system_prompt.txt` when available. This file is not included in the public repository and must be supplied separately for the intended assistant instructions.

### 5. Configure the Flutter App's Backend URL

Create `assets/.env` and add the backend URLs:

```env
PROXY_URL=http://10.0.2.2:8080
WEB_PROXY_URL=http://localhost:8080

```

These are example addresses for local development with an Android emulator and a local web environment. Update them according to where your backend is hosted.

### 6. Run the Application

From the project root:

```bash
flutter run

```

---

## 📁 Project Structure

```text
planMate-lastMinuteSaver/
│
├── android/                # Android platform configuration
├── assets/                 # Logo and alarm audio assets
│
├── backend/
│   ├── index.js            # Express server and Gemini API proxy
│   ├── package.json        # Backend dependencies
│   └── .env.example        # Backend environment variables template
│
├── lib/
│   ├── models/             # Tasks, sessions, reminders and other models
│   ├── screens/            # Main application screens
│   ├── services/           # AI, storage, authentication, sync and alerts
│   ├── theme/              # Application theme and colors
│   ├── utils/              # Scheduling and task utilities
│   ├── widgets/            # Reusable UI components
│   └── main.dart           # Application entry point
│
├── test/                   # Flutter tests
├── pubspec.yaml            # Flutter dependencies and asset configuration
└── README.md

```

---

## 📌 Notes

* Task data and chat history are stored locally using Hive.
* The application supports sessions without an account as well as Firebase-backed account sessions.
* Gemini requests are routed through the Node.js backend, which keeps the API key on the server side.
* Alarm and background-notification behaviour can vary across Android versions and device manufacturers.
