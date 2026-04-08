# ChatSpace - Real-Time Chat Application

ChatSpace is a MERN-based real-time chat application with authentication, chat rooms, private conversations, file sharing, and persistent message history. It is designed to resemble the core collaboration flow seen in products like Slack, WhatsApp, and Microsoft Teams.

## Features

- User authentication with JWT-based login and signup
- Real-time communication using Socket.IO
- Public room creation for team-based chatting
- Private one-to-one conversations
- Persistent message storage in MongoDB
- Media and file attachments in messages
- Responsive layout for desktop and mobile screens

## Tech Stack

### Frontend

- React 18
- Vite 5
- Axios
- Socket.IO Client
- React Router DOM

### Backend

- Node.js 20+
- Express.js 4
- MongoDB with Mongoose
- Socket.IO
- Multer for uploads
- JSON Web Token for authentication

## Project Structure

```text
.
|-- client
|   |-- src
|   |-- .env.example
|   `-- package.json
|-- server
|   |-- src
|   |-- uploads
|   |-- .env.example
|   `-- package.json
|-- docs
|   `-- screenshots
|-- package.json
`-- README.md
```

## Local Setup

### 1. Prerequisites

- Node.js `20.x` or later
- npm `10.x` or later
- MongoDB `7.x` or later running locally or accessible through a connection string

### 2. Clone and install dependencies

```bash
git clone <your-repository-url>
cd "New project"
npm run install:all
```

### 3. Configure environment variables

Create the following files from the examples:

```bash
copy server\\.env.example server\\.env
copy client\\.env.example client\\.env
```

Set these values:

#### `server/.env`

```env
PORT=5000
CLIENT_URL=http://localhost:5173
MONGODB_URI=mongodb://127.0.0.1:27017/chatspace
JWT_SECRET=replace-with-a-secure-secret
```

#### `client/.env`

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

### 4. Start the application

Open two terminals from the project root:

```bash
npm run dev:server
```

```bash
npm run dev:client
```

Then open [http://localhost:5173](http://localhost:5173).

## Core Workflows

### Authentication

- Users can create an account with name, email, and password
- Returning users can log in using existing credentials

### Room Chats

- Logged-in users can create chat rooms
- Rooms support persistent real-time messaging

### Private Conversations

- Users can start direct chats with any other registered user
- Direct chats are stored separately from room messages

### Media Sharing

- Users can upload files and images inside any chat
- Uploaded files are stored in `server/uploads`

## Screenshots

Add your screenshots to [`docs/screenshots`](/C:/Users/HP/Documents/New%20project/docs/screenshots) and attach them in your submission email. Suggested screenshots:

- Login page
- Signup page
- Main chat dashboard
- Room conversation with messages
- Private conversation with file/image sharing
- Mobile responsive view

## API Overview

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Users

- `GET /api/users`

### Chat

- `GET /api/chat/overview`
- `POST /api/chat/rooms`
- `POST /api/chat/rooms/:roomId/join`
- `POST /api/chat/conversations`
- `GET /api/chat/messages/:chatType/:chatId`
- `POST /api/chat/messages/:chatType/:chatId`

## Notes

- Messages are stored in MongoDB for chat history.
- Real-time updates are handled through Socket.IO.
- Uploaded files are served from the backend under `/uploads`.
- The current implementation stores uploads locally; for production, use cloud storage such as AWS S3 or Cloudinary.

## Future Improvements

- Read receipts
- Group room invitations
- Online presence and last seen indicators
- Message reactions and edits
- Deployment with Docker and cloud storage
