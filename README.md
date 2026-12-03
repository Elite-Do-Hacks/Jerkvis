<div align="center">

# 🤖 JERKVIS AI CORE SYSTEM

**A futuristic, J.A.R.V.I.S.-inspired AI web assistant powered by Google Gemini.**

[![Live Demo](https://shields.io)](https://netlify.app)
[![Gemini API](https://shields.io)](https://google.dev)
[![Author](https://shields.io)](https://github.com)

</div>

---

## 📖 Overview

**Jerkvis AI Assistant** is an interactive, sci-fi HUD-styled web application developed by **Shubh Rastogi**. Designed to emulate an intelligent command-line and voice-operated core system, Jerkvis integrates conversational AI, on-demand image generation, 3D/AR asset rendering, and live system telemetry into a single browser-based interface.

---

## ✨ Key Features

* **🧠 Gemini AI Core:** Powered by Google's `gemini-3.1-flash-lite` model for fast, intelligent conversational responses.
* **🎙️ Dual Input Modes:** Communicate seamlessly using real-time **Voice Input** (speech processing engine) or via the **AI Chat Window** command prompt.
* **🎨 Generated Image Buffer:** Generate AI visual assets directly from text prompts with built-in preview and one-click download support.
* **🧊 3D & AR Model Viewer:** Load and inspect 3D model containers directly in the browser, complete with an option to launch in an **AR (Augmented Reality) Environment**.
* **📊 Live Performance Analytics:** Real-time system telemetry HUD tracking viewport dimensions (`WINDOW_WIDTH` / `WINDOW_HEIGHT`), `NETWORK_LATENCY`, `CPU_LOAD_EST`, and system status.
* **🔐 Bring Your Own Key (BYOK):** Built-in Gemini API Key configuration panel—keys are handled client-side and not permanently exposed in public source code.

---

## 🚀 Getting Started

### 🌐 Option 1: Use the Live Web App
You can run Jerkvis immediately without installing anything:
1. Visit **[jerkvis.netlify.app](https://netlify.app)**.
2. Click **Launch Assistant** to initialize the core system.
3. Open the **Gemini API Key Configuration** in the Jerkvis Control Panel and enter your API key from [Google AI Studio](https://google.com).
4. Allow microphone permissions if you wish to use voice prompts, or type directly into the chat window.

### 💻 Option 2: Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.comyour-username/jerkvis-ai.git
   cd jerkvis-ai
   ```

2. **Launch the application**
   * If built with static HTML/CSS/JS, open `index.html` in your browser or use a local server (like VS Code Live Server or `npx serve`).
   * If using Node.js/npm:
     ```bash
     npm install
     npm start
     ```

3. **Configure your API Key**
   * Enter your Gemini API key inside the **Jerkvis Control Panel** UI once the app loads.

---

## 🖥️ System Architecture & Modules

| Module | Description |
| :--- | :--- |
| **Jerkvis Control Panel** | Manages system state (`IDLE` / `ACTIVE`), API key configuration, speech engine status, and model targeting. |
| **Jerkvis AI Chat Window** | Primary terminal for text-based string queries and AI response logs. |
| **Generated Image Buffer** | Dedicated viewport for rendering, downloading, or dismissing AI-generated images. |
| **3D Model File Container** | Interactive canvas for 3D objects with Augmented Reality (AR) environment handoff. |
| **Performance Analytics** | Diagnostic monitor displaying client latency, estimated CPU load, and resolution metrics. |

---

## 👨‍💻 Author

**Shubh Rastogi**
* Live Project: [jerkvis.netlify.app](https://netlify.app)

---

<div align="center">
  <sub>Built with ❤️ and powered by Google Gemini</sub>
</div>
