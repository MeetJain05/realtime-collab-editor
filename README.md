# Lets Code - Real-Time Collaborative Code Editor

A modern, feature-rich real-time collaborative code editor that allows multiple users to code together in the same room, with live code synchronization and real-time updates.

![Lets Code](public/code-sync.png)

## ✨ Features

- **Real-Time Collaboration** - Multiple users can edit code simultaneously with instant synchronization
- **Room-Based Sharing** - Create or join rooms using unique room IDs for easy collaboration
- **Live User Display** - See connected users with avatars and usernames in real-time
- **User Count Display** - Track the number of active users in each room
- **Dark Mode / Light Mode** - Toggle between dark and light themes for comfortable coding
- **Code Download** - Download your code as a text file directly from the editor
- **Copy Room ID** - Easily copy room IDs to share with collaborators
- **Syntax Highlighting** - Support for JavaScript with code highlighting via CodeMirror
- **Auto-Closing Brackets & Tags** - Automatic bracket and tag closing for faster coding
- **Toast Notifications** - Real-time notifications for user join/leave events
- **Responsive Design** - Works seamlessly on desktop and tablet devices

## 🛠️ Tech Stack

**Frontend:**

- React 17
- React Router v6
- CodeMirror (Code Editor)
- Socket.io Client (Real-time Communication)
- React Hot Toast (Notifications)
- React Avatar (User Avatars)
- Dracula & GitHub Themes

**Backend:**

- Node.js
- Express.js
- Socket.io (WebSocket Library)

**Styling:**

- CSS3

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

- Node.js (v14 or higher)
- npm (Node Package Manager)

## 🚀 Installation

1. **Clone or extract the repository:**

   ```bash
   cd RealTimeCodeEditor-master
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Build the React frontend (required for production mode):**
   ```bash
   npm run build
   ```

## 🎯 Running the Project

### Development Mode (Recommended)

Runs both the server and React dev server with hot reload:

```bash
npm run dev
```

**Note:** You may need to install `npm-run-all` globally first:

```bash
npm install --global npm-run-all
```

### Production Mode

First build, then start the server:

```bash
npm run build
npm start
```

The application will be available at **http://localhost:4000**

## 💻 Usage

1. **Home Page:**

   - Click "new room" to create a new collaborative room
   - Or paste a room ID and enter your username to join an existing room
   - Click "Join" to enter the editor

2. **Editor Page:**

   - Write code in real-time with other connected users
   - See all connected users in the left sidebar with their avatars
   - Use the buttons:
     - **Copy ROOM ID** - Copy the room ID to clipboard
     - **Download Code** - Download current code as a text file
     - **Leave** - Exit the room and return to home
   - Toggle **Dark/Light Mode** using the button in the top-right corner

3. **Collaboration:**
   - All code changes are synchronized in real-time
   - Users are notified when someone joins or leaves
   - User count updates automatically

## 📁 Project Structure

```
RealTimeCodeEditor-master/
├── public/
│   ├── code-sync.png       # Logo
│   ├── favicon.png         # App favicon
│   ├── index.html          # Main HTML file
│   ├── manifest.json       # PWA manifest
│   └── robots.txt          # SEO robots file
├── src/
│   ├── components/
│   │   ├── Client.js       # Connected user display
│   │   └── Editor.js       # CodeMirror editor
│   ├── pages/
│   │   ├── Home.js         # Home page
│   │   └── EditorPage.js   # Main editor page
│   ├── App.js              # Main app component
│   ├── App.css             # Application styles
│   ├── index.css           # Global styles
│   ├── index.js            # React entry point
│   ├── Actions.js          # Socket action constants
│   ├── socket.js           # Socket.io configuration
│   ├── ThemeContext.js     # Theme management
│   └── setupTests.js       # Test setup
├── server.js               # Express server
├── socketHandler.js        # Socket event handlers
├── package.json            # Dependencies
└── README.md              # This file
```

## 🔧 Available Scripts

- `npm start` - Start production server
- `npm run build` - Build React frontend
- `npm run dev` - Run development mode (server + frontend)
- `npm run server` - Run server with nodemon (auto-reload)
- `npm run start:frontend` - Run React dev server
- `npm test` - Run tests

## 🎨 Themes

- **Dark Mode** (Default) - Dracula theme with dark backgrounds
- **Light Mode** - Clean, bright interface with light backgrounds
- Theme preference is saved to localStorage

## 👨‍💻 Built by

Meet Jain

## 📄 License

This project is open source and available under the MIT License.
