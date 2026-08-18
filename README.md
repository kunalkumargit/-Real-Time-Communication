# Real-Time Communication

A modern real-time communication application built with React, Vite, and WebSocket technology.

## 📋 Overview

This project provides a **Real-Time Communication Portal** that enables instant message exchange using WebSocket connections. It demonstrates modern web technologies for building responsive, real-time applications.

## 🚀 Features

- **Real-time messaging** - Instant message delivery using WebSocket protocol
- **Live connection status** - Visual indicator showing connection state
- **Message history** - View all messages in the current session
- **Responsive design** - Works seamlessly across different devices
- **React + Vite** - Lightning-fast development experience with hot module replacement

## 📁 Project Structure

```
engine/
├── live-feed-app/          # Main React application
│   ├── src/
│   │   ├── LiveFeedEngine.jsx  # WebSocket communication component
│   │   ├── App.jsx             # Main app component
│   │   ├── main.jsx            # Entry point
│   │   ├── App.css             # Styling
│   │   └── index.css           # Global styles
│   ├── public/             # Static assets
│   ├── index.html          # HTML template
│   ├── package.json        # Dependencies
│   ├── vite.config.js      # Vite configuration
│   └── README.md           # App-specific documentation
└── package.json            # Root dependencies
```

## 🛠️ Tech Stack

- **Frontend Framework**: React 18+
- **Build Tool**: Vite
- **Real-time Protocol**: WebSocket
- **Styling**: CSS3
- **Testing**: Oxlint

## ⚡ Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/kunalkumargit/-Real-Time-Communication.git
cd -Real-Time-Communication
```

2. Install dependencies:
```bash
cd live-feed-app
npm install
```

3. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## 📝 Usage

1. Open the application in your browser
2. The app automatically connects to the WebSocket server
3. Watch the connection status indicator
4. Type your message in the input field
5. Press Send to broadcast your message in real-time
6. View all messages in the message log

## 🔌 WebSocket Server

Currently, the application uses **Postman Echo WebSocket Server** (`wss://ws.postman-echo.com/raw`) for testing and development.

To use a different WebSocket server:
- Edit `live-feed-app/src/LiveFeedEngine.jsx`
- Change the WebSocket URL in the `useEffect` hook:

```javascript
const ws = new WebSocket('YOUR_WEBSOCKET_URL');
```

## 🎯 Key Features Explained

### Connection Management
- Automatic connection on component mount
- Graceful disconnection handling
- Reconnection indicators

### Message Handling
- Send messages when connected
- Receive and display messages in real-time
- Message validation before sending

### Error Handling
- Connection error logging
- Lost connection notifications
- Automatic cleanup on unmount

## 📚 Documentation

See [live-feed-app/README.md](./live-feed-app/README.md) for more details on the React setup and development guidelines.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Kunal Kumar**
- GitHub: [@kunalkumargit](https://github.com/kunalkumargit)

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.# live-communication
