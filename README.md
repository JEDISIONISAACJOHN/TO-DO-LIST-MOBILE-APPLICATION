# ✅ TodoApp — Professional Mobile To-Do List

A beautifully designed, fully functional **React Native (Expo)** to-do list app for iOS and Android.

---

## ✨ Features

- 📝 Add tasks with title, note, and priority (Low / Medium / High)
- ✅ Mark tasks as complete / incomplete
- 🗑️ Delete tasks with confirmation
- 🔍 Search tasks in real-time
- 🔖 Filter by All / Active / Completed
- 📊 Progress bar showing completion percentage
- 💾 Persistent storage (tasks saved even after closing the app)
- 🌙 Dark theme UI

---

## 📁 Project Structure

```
TodoApp/
├── App.js                        # Root entry point
├── app.json                      # Expo configuration
├── package.json
├── babel.config.js
├── .gitignore
├── assets/                       # App icons and splash
└── src/
    ├── components/
    │   ├── TaskItem.js           # Individual task card
    │   ├── AddTaskModal.js       # Bottom sheet to add task
    │   ├── FilterBar.js          # All / Active / Completed tabs
    │   └── StatsCard.js          # Progress card
    ├── screens/
    │   └── HomeScreen.js         # Main screen
    └── utils/
        └── storage.js            # AsyncStorage helpers
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or later)
- Expo CLI: `npm install -g expo-cli`
- Expo Go app on your phone (iOS or Android)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/TodoApp.git
cd TodoApp

# 2. Install dependencies
npm install

# 3. Start the development server
npx expo start
```

Then scan the QR code with the **Expo Go** app on your phone.

---

## 📲 Running on Device

| Platform | Command |
|----------|---------|
| iOS      | `npx expo start --ios` |
| Android  | `npx expo start --android` |
| Web      | `npx expo start --web` |

---

## 🛠️ Built With

- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [@expo/vector-icons](https://icons.expo.fyi/)
- [@react-native-async-storage/async-storage](https://react-native-async-storage.github.io/async-storage/)
- [expo-linear-gradient](https://docs.expo.dev/versions/latest/sdk/linear-gradient/)

---

## 📸 Screenshots

> _Add screenshots here after running the app._

---

## 📄 License

MIT License — feel free to use and modify.

---

Made with ❤️ using React Native & Expo
