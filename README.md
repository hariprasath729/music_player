# Music Player

A full-stack music player application inspired by modern streaming platforms.

## Features
- 🎵 Play, pause, skip, and shuffle tracks
- 💿 Dynamic playlists, albums, and artist views
- 🔍 Search functionality
- 📱 Responsive design (Desktop & Mobile)
- 🔒 Authentication (Email OTP & Google OAuth) with Admin Approval workflow
- ⬇️ Offline downloads feature (via Cache API & Service Worker)
- 📡 Real-time Synk sessions for listening together using Socket.io

## Tech Stack
- **Frontend**: React, TypeScript, Vite, Tailwind CSS
- **Backend**: Node.js, Express, MongoDB, Socket.io

## Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd music-player
   ```

2. **Install Frontend Dependencies:**
   ```bash
   npm install
   npm run dev
   ```

3. **Install Backend Dependencies:**
   ```bash
   cd backend
   npm install
   # Copy .env.example to .env and fill in your credentials
   npm run dev
   ```

## Native Mobile App

The frontend is packaged as a native Capacitor app in addition to the browser version.

### Android

Prerequisites: Android Studio, Android SDK, and a configured `ANDROID_HOME`.

```bash
npm install
npm run mobile:build
npm run android:open
```

Use Android Studio to select an emulator or connected device and run the `app` configuration.

### iOS

Run the following on macOS with Xcode installed:

```bash
npx cap add ios
npm run mobile:build
npm run ios:open
```

The native app uses the same authenticated player UI and backend as the web client, while Capacitor provides the mobile application container and native lifecycle.

## Music and Third-Party Content

This project does not claim ownership of music, sound recordings, artwork, or other third-party content that may be referenced, displayed, or made available through the application. Those works remain the property of their respective rights holders; including or accessing them through this project does not grant a license or permission to use them.

Use only content that you own or are authorized to access and use. You are responsible for complying with applicable copyright laws, licenses, and service terms. Do not upload, download, reproduce, stream, or distribute copyrighted content without the necessary rights or permission.

This notice is informational only and does not guarantee legal protection or replace legal advice.
