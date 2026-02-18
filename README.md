# Lab: Developing an AI Chatbot

## Learning Objectives

By the end of this lab, students will be able to:

* Connect to an external LLM using the OpenAI API
* Use LangChain to manage LLM prompts and responses
* Build a React frontend for chat interaction
* Connect a React frontend to a Node backend
* Implement basic conversational memory

---

## Architecture Overview

```
React Frontend  →  Express Backend  →  LangChain  →  OpenAI API
```

* **Frontend:** Chat UI built with React
* **Backend:** Express server handling requests
* **AI Layer:** LangChain wrapping OpenAI LLM
* **LLM Provider:** OpenAI API

---

# Part 1 - Backend Setup

### Step 1: Initialize Backend

```bash
mkdir ai-chatbot-backend
cd ai-chatbot-backend
npm init -y
npm install express cors dotenv openai langchain
```

Create file:

```
server.js
```

---

### Step 2: Configure Environment Variables

Create `.env` file:

```
OPENAI_API_KEY=your_api_key_here
```

---

### Step 3: Create Express Server with LangChain

```js
require("dotenv").config();
const express = require("express");
const cors = require("cors");
const { ChatOpenAI } = require("langchain/chat_models/openai");
const { HumanMessage, SystemMessage } = require("langchain/schema");

const app = express();
app.use(cors());
app.use(express.json());

const chat = new ChatOpenAI({
  openAIApiKey: process.env.OPENAI_API_KEY,
  temperature: 0.7,
});

app.post("/chat", async (req, res) => {
  const { message } = req.body;

  try {
    const response = await chat.call([
      new SystemMessage("You are a helpful AI assistant."),
      new HumanMessage(message),
    ]);

    res.json({ reply: response.text });
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: "Something went wrong" });
  }
});

app.listen(5000, () => console.log("Server running on port 5000"));
```

Run backend:

```bash
node server.js
```

---

# Part 2 - React Frontend

### Step 1: Create React App

```bash
npx create-react-app ai-chatbot-frontend
cd ai-chatbot-frontend
npm install axios
```

---

### Step 2: Build Chat Component

Replace `App.js` with:

```jsx
import React, { useState } from "react";
import axios from "axios";

function App() {
  const [message, setMessage] = useState("");
  const [chat, setChat] = useState([]);

  const sendMessage = async () => {
    if (!message) return;

    const userMessage = { sender: "user", text: message };
    setChat([...chat, userMessage]);

    const response = await axios.post("http://localhost:5000/chat", {
      message,
    });

    const botMessage = { sender: "bot", text: response.data.reply };
    setChat((prev) => [...prev, botMessage]);

    setMessage("");
  };

  return (
    <div style={{ padding: "20px" }}>
      <h2>AI Chatbot</h2>

      <div style={{ border: "1px solid gray", padding: "10px", height: "300px", overflowY: "scroll" }}>
        {chat.map((msg, index) => (
          <div key={index}>
            <strong>{msg.sender}:</strong> {msg.text}
          </div>
        ))}
      </div>

      <input
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Type a message..."
      />
      <button onClick={sendMessage}>Send</button>
    </div>
  );
}

export default App;
```

Start frontend:

```bash
npm start
```

---

# Part 3 - Add Conversational Memory

Modify backend to store chat history:

```js
let chatHistory = [
  new SystemMessage("You are a helpful AI assistant.")
];

app.post("/chat", async (req, res) => {
  const { message } = req.body;

  try {
    chatHistory.push(new HumanMessage(message));

    const response = await chat.call(chatHistory);

    chatHistory.push(response);

    res.json({ reply: response.text });
  } catch (error) {
    res.status(500).json({ error: "Error processing request" });
  }
});
```

Now the chatbot remembers previous messages.

---

# Deliverables

Students should submit:

* Backend folder
* Frontend folder
* Screenshot of working chatbot
* README including:

  * Setup steps
  * API key configuration instructions
  * Reflection: What does temperature change?

---

# Reflection Questions

1. What role does LangChain play in this application?
2. Why separate frontend and backend?
3. What are risks of storing API keys in the frontend?
4. How would you scale this for multiple users?
