# CoreChat

**CoreChat** is a robust, full-stack real-time messaging application designed to facilitate seamless communication between users. Built with the **MERN stack** (MongoDB, Express.js, React, Node.js) and powered by **Socket.io** for instant messaging capabilities, it features secure authentication, image sharing, and a responsive modern UI.

## 🚀 Purpose and Motivation

The primary goal of CoreChat was to build a production-ready communication platform that bridges the gap between simple text exchange and a rich, interactive user experience. It serves as a modern implementation of a chat system, handling real-world challenges such as:
- **Instant Latency:** delivering messages in real-time without polling.
- **State Synchronization:** Keeping online presence and conversation history in sync across clients.
- **Secure Authentication:** Protecting user identity and sessions using industry-standard practices.

## 🏗️ High-Level Architecture

The system operates as a **Client-Server** architecture, decoupled into two main parts:

### 1. The Backend (Server)
- **Runtime:** Node.js & Express.
- **Database:** MongoDB (managed via Mongoose) stores users and conversation history.
- **Real-Time Layer:** Socket.io server handles WebSocket connections for instant events (online status, typing indicators, incoming messages).
- **Core Responsibilities:**
  - REST API for authentication and message persistence.
  - WebSocket hub for routing real-time events.
  - Integration with Cloudinary for handling media uploads.

### 2. The Frontend (Client)
- **Framework:** React.js (bootstrapped with Vite).
- **State Management:** Zustand stores handle global state for Authentication and Chat data.
- **Styling:** Tailwind CSS and DaisyUI provide a sleek, theme-able interface.
- **Core Responsibilities:**
  - Establishing and maintaining the WebSocket connection.
  - Optimistic UI updates and reactive rendering of new messages.
  - Client-side routing and protected views.

---

## 📦 Module-by-Module Explanation

### Backend Modules

#### `src/controllers/`
This layer handles the business logic for incoming requests.
- **[`auth.controller.js`](backend/src/controller/auth.controller.js)**: Manages the user lifecycle.
  - `signup/login`: Hashes passwords using `bcryptjs`, generates a JWT, and sends it as an HTTP-Only cookie.
  - `checkAuth`: Verifies the persistent session on page reloads.
  - `updateProfile`: Handles profile picture uploads via Cloudinary.
- **[`message.controller.js`](backend/src/controller/message.controller.js)**: Handles chat operations.
  - `getUsersForSidebar`: Fetches all potential chat contacts (excluding the current user).
  - `getMessages`: Retrieves conversation history between two users.
  - `sendMessage`: Saves the message to the DB and triggers a real-time socket event to the receiver.

#### `src/middleware/`
- **[`auth.middleware.js`](backend/src/middleware/auth.middleware.js)**: The `protectRoute` function acts as a gatekeeper. It verifies the JWT from cookies before allowing access to private routes (like sending messages or updating profiles).

#### `src/lib/`
- **[`socket.js`](backend/src/lib/socket.js)**: Initializes the Socket.io server. It maintains a `userSocketMap` (Object) to map database User IDs to Socket IDs. This allows the server to send private messages directly to a specific user's active connection handles `getOnlineUsers` broadcasts.
- **[`db.js`](backend/src/lib/db.js)**: Manages the MongoDB connection via Mongoose.
- **[`cloudinary.js`](backend/src/lib/cloudinary.js)**: Configures the Cloudinary SDK for image storage.

### Frontend Modules

#### `src/store/`
The application checks global state management using **Zustand**.
- **[`useAuthStore.js`](frontend/src/store/useAuthStore.js)**: 
  - Handles Authentication: Calls login/signup APIs and updates the global `authUser` object.
  - Handles Socket Connection: Automatically connects/disconnects the socket when a user logs in or out.
  - Listeners: Listens for `getOnlineUsers` to update the sidebar status indicators.
- **[`useChatStore.js`](frontend/src/store/useChatStore.js)**:
  - `getMessages/sendMessage`: Fetches history and posts new messages via Axios.
  - `subscribeToMessages`: Listens for the `newMessage` socket event. If a message arrives from the currently selected user, it blindly appends it to the `messages` array, creating an instant update effect.

#### `src/lib/`
- **[`axios.js`](frontend/src/lib/axios.js)**:  A pre-configured Axios instance with `withCredentials: true` to ensure cookies (JWT) are sent with every request.

---

## 🔑 Key Algorithms & Workflows

### 1. Real-Time Message Delivery
Instead of the client asking the server "Do I have new messages?" every few seconds (Polling), CoreChat uses WebSockets:
1. **User A** sends a message via HTTP POST.
2. Server saves message to MongoDB.
3. Server looks up **User B's** socket ID in `userSocketMap`.
4. Server emits `io.to(socketId).emit("newMessage", data)`.
5. **User B's** client receives the event and updates the Zustand store locally.

### 2. User Authentication (JWT + Cookie)
We prioritized security by avoiding `localStorage` for tokens.
- **Flow:** On login, the server creates a JWT and sets it as an `httpOnly` cookie. This prevents XSS attacks from reading the token via JavaScript.
- **Validation:** The `protectRoute` middleware extracts this token from the request cookies to validate every secure request.

### 3. Image Handling
Images are not stored directly in the database (which degrades simple performance).
- **Workflow:** The client converts the selected image to base64 -> Sends to Server -> Server uploads to **Cloudinary** -> Cloudinary returns a URL -> Server saves the URL string in MongoDB.

---

## ⚔️ Challenges & Trade-offs

### Challenge: Socket Management in React
**Problem:** Managing a single socket connection across multiple components without multiple re-connections or memory leaks.  
**Solution:** We moved the socket initialization into the `useAuthStore`. The socket is created only *once* when a user is authenticated and destroyed on logout. This singleton pattern ensures stability.

### Challenge: State vs. DB Consistency
**Problem:** When a new message arrives via Socket, should we re-fetch the whole conversation?  
**Trade-off:** We chose **optimistic updates / direct appending**. When a `newMessage` event arrives, we append it directly to the local state array.
- **Pros:** Instant UI feedback, zero network load for fetching.
- **Cons:** If state drifts (rare), a refresh is needed. (Acceptable for a chat app).

---

## 🛡️ Edge Cases & Validations

- **Offline Users:** If a user is offline, the socket message is skipped, but the data is safely stored in MongoDB. They will see the message via the persistent fetch API when they next login.
- **Self-Messaging:** The controller logic explicitly filters users to prevent the logged-in user from appearing in their own sidebar.
- **Empty Messages:** The schema allows *either* text or image. Validation ensures a message isn't completely empty before saving.

---

## 🚀 Scalability & Performance

- **Database Indexing:** MongoDB automatically indexes `_id`, allowing fast lookups for user profiles.
- **Event-Driven:** The Socket architecture is inherently more scalable than polling for high-frequency updates, as it reduces HTTP overhead significantly.

