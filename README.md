# 🤖 Chatbot with Memory

A beginner-friendly Python chatbot powered by the **Anthropic Claude API** that remembers your entire conversation — just like a real assistant!

---

## 💡 How It Works

Most basic chatbots forget what you said after every message. This chatbot maintains a **conversation history** list and sends it with every API request, so Claude always has full context of what was discussed.

```
You: My name is Riya.
Memo: Nice to meet you, Riya!

You: What's my name?
Memo: Your name is Riya! 😊
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/chatbot-with-memory.git
cd chatbot-with-memory
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set your API key
Get a free API key from [console.anthropic.com](https://console.anthropic.com), then:

```bash
# On Mac/Linux
export ANTHROPIC_API_KEY="your-api-key-here"

# On Windows (Command Prompt)
set ANTHROPIC_API_KEY=your-api-key-here
```

### 4. Run the chatbot
```bash
python chatbot.py
```

---

## 🎮 Commands

| Command     | Action                          |
|-------------|----------------------------------|
| (any text)  | Chat with Memo                  |
| `history`   | View full conversation so far   |
| `quit`      | Exit the chatbot                |

---

## 📁 Project Structure

```
chatbot-with-memory/
│
├── chatbot.py          # Main chatbot logic
├── requirements.txt    # Python dependencies
└── README.md           # You're reading this!
```

---

## 🧠 Key Concept: Memory via History

The "memory" is simple — it's just a Python list:

```python
conversation_history = []

# Each message is appended before calling the API
conversation_history.append({"role": "user", "content": user_message})

# The full history is sent every time
response = client.messages.create(
    messages=conversation_history  # <-- this is the memory!
)
```

---

## 🛠️ Built With

- [Python 3.8+](https://www.python.org/)
- [Anthropic Python SDK](https://github.com/anthropic-ai/anthropic-sdk-python)

---

## 📜 License

MIT License — free to use and modify!
