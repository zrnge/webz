# WebZ 🚀

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=GitHub-Pages&logoColor=white)
![AI Powered](https://img.shields.io/badge/AI_Powered-8B5CF6?style=for-the-badge&logo=openai&logoColor=white)

**WebZ** is a highly comprehensive, zero-configuration, AI-powered multi-engine search interface designed for the modern web. Built entirely within a single HTML file, it requires no backend, no complex build tools, and can be instantly deployed to GitHub Pages.

Live Demo: [zrnge.github.io/webz](https://zrnge.github.io/webz)

---

## ✨ Features

- **True AI Summarization (Zero-Config):** Uses the Pollinations.ai API to instantly summarize search results using powerful AI models. No API keys required.
- **BYOK (Bring Your Own Key):** Power users can override the free AI and provide their own OpenAI-compatible API key (e.g., Groq, OpenRouter) locally in the settings.
- **Anti-Fragile Web Search:** Intelligent, multi-tier search engine architecture. It iterates through an array of public **SearxNG** instances and seamlessly falls back to a custom **DuckDuckGo** HTML scraper to guarantee results.
- **Client-Side RAG (Retrieval-Augmented Generation):** The browser acts as an intelligent vector engine, parsing web snippets and injecting only the most relevant context into the AI's prompt.
- **Dynamic Markdown & Citations:** AI responses are beautifully rendered using Markdown (via `marked.js` and `DOMPurify`), complete with interactive, clickable inline citations.
- **Responsive "Glassmorphism" UI:** Features smooth animations, dynamic gradient backgrounds, dark/light mode toggling, and a polished simulated streaming cursor for the AI chat.

## 🛠 Tech Stack
- **Frontend:** Vanilla HTML5, CSS3, ES6+ JavaScript
- **Icons & Fonts:** FontAwesome, Google Fonts (Inter)
- **Security & Rendering:** DOMPurify, Marked.js (via CDN)
- **Deployment:** GitHub Pages (Static hosting)

## 👤 Developer
Built with ❤️ by **Zrnge**
GitHub: [github.com/zrnge](https://github.com/zrnge)

## 🚀 Getting Started

Since WebZ is a completely self-contained static application, installation is trivial:

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. Start searching!

To host it yourself, simply push `index.html` to a GitHub repository and enable GitHub Pages.
