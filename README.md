# MacroZone

A mobile macro and calorie tracking app built with **React Native**, **Expo**, and **Expo Router**.

## Features

- **Macro Dashboard**: View daily totals for calories, protein, carbs, and fat alongside recent meals.
- **Log Meals**: Add meals with calories, protein, carbs, and fat, with haptic feedback.
- **Manage History**: Browse all logged meals, delete individual entries, or clear all meals at once.
- **Copy & Share**: Copy your macro summary to the clipboard or share it using the native share sheet.
- **Meal Reminders**: Toggle daily reminder notifications.
- **Offline Persistence**: Meals are stored locally on-device using AsyncStorage.

## Tech Stack

- [Expo](https://expo.dev/) & [React Native](https://reactnative.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/) (file-based tab navigation)
- [TypeScript](https://www.typescriptlang.org/)
- `@react-native-async-storage/async-storage`
- `expo-notifications`, `expo-clipboard`, `expo-haptics`

## Getting Started

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Start the development server**

   ```bash
   npx expo start
   ```

   From the Expo CLI output, you can open the app in:
   - **Expo Go** (scan the QR code)
   - **Android emulator** (`npm run android`)
   - **iOS simulator** (`npm run ios`)
   - **Web** (`npm run web`)

## Project Structure

```text
src/
├── app/
│   ├── _layout.tsx        # Root stack navigator
│   └── (tabs)/
│       ├── _layout.tsx    # Bottom tab navigator
│       ├── index.tsx      # Home dashboard
│       ├── add-meal.tsx   # Add meal form
│       └── meals.tsx      # All meals list
├── components/            # Reusable UI components
├── storage/               # AsyncStorage helpers for meals
├── styles/                # Shared theme colors and styles
└── utils/                 # Notification helpers
```

## Scripts

- `npm start` — Start the Expo dev server
- `npm run android` — Run on Android
- `npm run ios` — Run on iOS
- `npm run web` — Run on Web
