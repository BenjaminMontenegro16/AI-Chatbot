# 🤖 AI-Chatbot

A terminal-based AI assistant powered by LLaMA via the Groq API. Fast, lightweight, and runs directly from the command line.

## ✨ Features

- Conversational AI assistant in the terminal
- Powered by LLaMA model via Groq's ultra-fast inference API
- Simple and lightweight — no UI needed, just run and chat

## 🛠️ Tech Stack

- **Python**
- **Groq API** — LLaMA inference
- **dotenv** — secure API key management

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- A [Groq API key](https://console.groq.com)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/BenjaminMontenegro16/AI-Chatbot.git
   cd AI-Chatbot
   ```

2. Install dependencies
   ```bash
   pip install groq python-dotenv
   ```

3. Create a `.env` file in the root directory
   ```
   GROQ_API_KEY=your_api_key_here
   ```

4. Run the chatbot
   ```bash
   python mainAI.py
   ```

## 📁 Project Structure

```
AI-Chatbot/
├── mainAI.py
├── .env          # not included — add your own
├── .gitignore
└── README.md
```

## ⚠️ Important

Never share or upload your `.env` file. Make sure `.env` is listed in your `.gitignore`.

---

Built with Python and Groq API.
