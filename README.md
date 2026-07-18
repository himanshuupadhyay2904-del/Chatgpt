# ChatGPT Clone – AI Chat Application

This is a **ChatGPT Clone** built using the **MERN Stack** and the **OpenAI API**. The application allows users to chat with an AI assistant, create multiple chat threads, view previous conversations, and delete chats. All conversations are stored in MongoDB so users can continue their chats later.

This project helped me understand API integration, full-stack development, and database management.

## Features

* Chat with an AI assistant using the OpenAI API
* Create multiple chat threads
* Save conversation history in MongoDB
* View previous conversations
* Delete chat threads
* Markdown support for AI responses
* Syntax highlighting for code blocks
* Simple and responsive user interface

## Tech Stack

### Frontend

* React.js
* Vite
* Context API
* React Markdown
* Highlight.js

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* OpenAI API

## Project Structure

```text
Chatgpt-main/
│
├── Backend/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── Frontend/
│   ├── public/
│   ├── src/
│   └── vite.config.js
│
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone <https://github.com/Bits-by-Himanshu/Chatgpt.git>
cd Chatgpt-main
```

### 2. Setup Backend

```bash
cd Backend
npm install
npm start
```

### 3. Setup Frontend

```bash
cd Frontend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file inside the **Backend** folder and add:

```env
OPENAI_API_KEY=your_openai_api_key
MONGO_URL=your_mongodb_connection_string
PORT=5000
```

## API Endpoints

| Method | Endpoint                | Description                           |
| ------ | ----------------------- | ------------------------------------- |
| POST   | `/api/chat`             | Send a message and get an AI response |
| GET    | `/api/thread`           | Get all chat threads                  |
| GET    | `/api/thread/:threadId` | Get messages of a specific thread     |
| DELETE | `/api/thread/:threadId` | Delete a chat thread                  |

## What I Learned

* Building a full-stack MERN application
* Integrating the OpenAI API
* Creating REST APIs using Express.js
* Storing data with MongoDB and Mongoose
* Managing application state using Context API
* Working with Markdown and code syntax highlighting
* Handling conversations and chat history

## Future Improvements

* User Authentication
* Chat Search Feature
* Dark Mode
* File Upload Support
* Streaming AI Responses
* Better UI and Mobile Responsiveness

## Note

This project is created for learning and educational purposes only. It is not an official ChatGPT application.

## Author

**Himanshu Upadhyay**

B.Tech CSE Student
