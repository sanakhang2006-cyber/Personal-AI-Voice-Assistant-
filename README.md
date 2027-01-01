# 🤖 J.A.R.V.I.S — Personal AI Voice Assistant for Windows

> *"Good evening, Sir. How can I help you today?"*

JARVIS is a desktop AI assistant I built because I wanted my own Iron-Man-style helper: you **talk or type**, and it **actually does things** on the laptop — opens apps and chats, sets reminders, summarizes lecture notes into quizzes, checks the weather, controls volume and brightness, drafts emails, and speaks the answers out loud.

**25+ working skills • Voice in / voice out • Remembers you between sessions • Packaged as a one-click .exe**

This repository showcases the project. The source code is kept private — but everything below is real and recorded.

---

## 🎬 Live Demo

![JARVIS in action — 59 seconds](demo.mp4)

*Inline player not loading? [▶️ Open the demo video](demo.mp4) — GitHub plays it right on the file page.*

---

## ✨ What JARVIS Can Do

### 🗣️ Conversational AI
- Talk with a microphone or type — answers are spoken out loud (male voice) and shown in a chat panel
- Hands-free **wake-word mode**: it only responds when you say *"Jarvis"*

### 📂 Opens real things on the PC
- Any installed app by name (even forgiving misheard words)
- Popular websites (YouTube, Gmail, GitHub, LinkedIn…)
- Personal folders — *"open my Downloads folder"*

### 💬 WhatsApp integration
- Open a saved contact's chat to call them (by phone number)
- Open **any group chat by name** — it searches WhatsApp like a human would (Ctrl+F → types the name → Enter)
- Prepare a full message draft, ready to press Send

### 📚 Study helper ⭐ *(my favorite)*
- **PDF Summarizer**: pick your lecture notes → JARVIS reads up to 30 pages → returns a 5-point summary **+ a 5-question quiz with answers**
- Works by button or voice: *"summarize my OOP lecture notes"*

### 🧠 Memory & planning (survives restarts)
- **Reminders** saved to disk — close the app, come back tomorrow, it still reminds you
- **Long-term memory**: *"Remember that my exam is on Friday"* → *"What do you remember?"*
- **Today's Events** panel with a live list on screen

### 🖥️ System control
- Live dashboard: CPU, CPU temperature, RAM, memory, battery, network status
- Volume up/down/mute • Screen brightness (with 3 fallback methods)
- Screenshots saved to `Pictures\Jarvis Screenshots`
- *"Lock the screen"*

### 🌐 Information
- Live weather (auto-detects your city — no API key setup for weather)
- Top news headlines
- Google / YouTube search, play any song

### ✉️ Productivity
- Email drafting: JARVIS writes the subject + body, opens your mail app with it ready — **you** check and press send (no passwords, no auto-sending)

---

## 🎥 More Proof (Screenshots)

*(add your screenshots here — window with the glowing orb, stat panels, quiz answer)*

| Main window |
|---|
| ![JARVIS main window — dark UI, live system stats, weather](main_window.png) |

---

## 🧠 How It Works

```mermaid
flowchart LR
    A["🎤 You speak / type"] --> B["JARVIS listens"]
    B --> C["🧠 Google Gemini (function calling)"]
    C -->|"AI picks the right skill"| D["25+ tool skills"]
    D --> E["📂 Apps, folders, websites"]
    D --> F["💬 WhatsApp"]
    D --> G["🌤 Weather & news"]
    D --> H["📚 PDF quiz"]
    D --> I["✉️ Email draft"]
    D --> J["🖥 System control"]
    E --> K["🔊 Answer shown + spoken"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

1. Your voice is captured with the microphone and converted to text
2. Simple commands run directly; everything else goes to **Google Gemini**
3. Gemini uses **function calling** — it *decides itself* which of my 25+ tool skills to run
4. The result appears in the chat panel and is spoken aloud

---

## 🛠 Built With

| Part | Technology |
|---|---|
| Language | Python |
| AI brain | Google Gemini API (function calling) |
| Voice | SpeechRecognition + PyAudio (in), Windows SAPI (out) |
| Interface | Tkinter (custom dark UI, animated orb) |
| System | psutil, WMI (brightness/temperature), pyautogui (automation) |
| Packaging | PyInstaller → one-click `.exe`, no Python needed to run it |

---

## 💡 What I Learned

- **Function calling / tool use** — how an LLM decides which action to take and how to design 25+ reliable tool functions
- **Real debugging** — e.g. brightness control needed the correct WMI `ExecMethod_` call (a plain call fails with "Invalid parameter"), and a packaged `.exe` must find its `.env` file relative to its own location
- **Threading** — keeping a GUI responsive while listening, thinking, and speaking at the same time
- **Packaging** — turning a Python project into an app anyone can double-click
- **Graceful fallbacks** — every risky feature has a plan B (e.g. software screen-dimming if hardware brightness is unavailable)

---

## 🚧 Roadmap

- [x] Voice assistant with 25+ skills
- [x] PDF study summarizer + quiz
- [x] Persistent memory & reminders
- [x] WhatsApp group automation
- [x] One-click .exe packaging
- [ ] Auto-start with Windows
- [ ] Voice-trained custom wake word

---

⭐ **If you like this project, a star would make my day!**
