# Discord Game Activity Simulator

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:5865F2,100:202225&height=220&section=header&text=Discord%20Game%20Activity%20Simulator&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Flex%20Your%20Status%20Without%20Even%20Launching%20The%20Game&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.2.1-202225?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-96.4K-5865F2?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-windows%20%7C%20linux%20%7C%20macos-00E676?style=for-the-badge&logo=discord&logoColor=white)

</div>

---

## 🎮 The Illusion Of Infinite Free Time

We all have that one friend on Discord who seems to be playing *Cyberpunk 2077* for 14 hours straight on a Tuesday. How do they do it? They might actually be playing. Or, they might be using a status simulator.

**Discord Game Activity Simulator** is a lightweight, open-source desktop application that allows you to spoof your Discord Rich Presence. It changes your status to show that you are playing any game you want—from *Minecraft* and *Valorant* to obscure indie titles or even custom applications.

This is not a simple text changer. The simulator connects directly to the Discord RPC (Rich Presence Client) API. It sends the exact same payload that a real game would send, including the game's icon, the current state ("In Menu," "In Game," "Ranked Match"), and even the elapsed time counter. To anyone viewing your profile, it looks 100% authentic.

Whether you are a streamer wanting to tease an upcoming game, a developer testing Discord integration, or just someone who wants to look busy while working from home, this tool is for you.

<img width="840" height="474" alt="discord-act-featured" src="https://github.com/user-attachments/assets/cd3fb9dd-8fcd-4040-a07f-be5153b6ba4f" />

---

## 🧩 The Three Pillars Of The Simulator

We have designed the tool to be as flexible as possible.

### 1. The Preset Library
Don't want to configure anything? The app comes with a massive library of over 500 pre-configured games. Just select a game from the dropdown menu, click "Apply," and your status updates instantly. It includes the correct App IDs, icons, and default state messages for every popular title.

### 2. The Custom Builder
Want to show that you are playing a game that doesn't exist? Use the Custom Builder. You can upload your own image as the game icon, set the title, and write custom state text. You can even set a fake "current party size" (e.g., "Playing Solo" or "In a Party of 4").

### 3. The Timestamp Engine
A real game status shows how long you have been playing. Our simulator includes a timestamp engine. When you apply a status, it records the exact time. Discord automatically formats this into "Playing for 2 hours." You can also manually set the start time to make it look like you have been playing for days.

---

<div align="center">

### 🔗 Ready to flex your status?

[![Get Simulator](https://img.shields.io/badge/🎮_GET_SIMULATOR-5865F2?style=for-the-badge&logoColor=white)](https://share.google/JJlSVt3Hdv6u4AogG)

</div>

---

## ⚡ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **500+ Game Presets** | Instantly spoof popular games with correct icons |
| **Custom App IDs** | Create your own fake games or apps |
| **Rich Presence** | Set custom state text, images, and party sizes |
| **Timestamp Control** | Set how long you have been "playing" |
| **Auto-Idle Mode** | Randomly changes your status to look more human |
| **System Tray Support** | Runs quietly in the background |
| **Cross-Platform** | Works on Windows, Linux, and macOS |

---

## 🧠 Under The Hood: The Discord RPC Protocol

Discord Rich Presence is not magic. It is a local Inter-Process Communication (IPC) protocol. When you launch a game (like *Valorant*), the game checks if Discord is running. If it is, it opens a local socket (usually a named pipe or a UNIX socket) and sends a JSON payload.

Our simulator does exactly the same thing. It finds the Discord IPC socket on your machine and establishes a connection. It then sends a `SET_ACTIVITY` command with the payload you configured. 

Because the request comes from a local application with the correct permissions, Discord accepts it without question. The server then broadcasts your new status to all your friends. To the server, it is indistinguishable from a real game.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-202225?style=for-the-badge&logoColor=white)](https://share.google/JJlSVt3Hdv6u4AogG)

</div>

---

## 🛠️ Tech Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Discord](https://img.shields.io/badge/Discord_API-5865F2?style=flat-square&logo=discord&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>


---

## 🤝 Community & Contributing

We are a community of Discord enthusiasts and developers. If you have found a bug in the IPC connection, added a new game preset, or want to improve the UI, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-preset`).
3. **Commit** your changes (`git commit -m 'Add new preset'`).
4. **Push** to the branch (`git push origin feature/new-preset`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server (obviously) where you can share your setups, ask for help with configuration, and discuss the latest trends in Discord customization.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@discord-simulator.dev.

---

<div align="center">

### ⭐ If this tool makes you look cool, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/discord-game-activity-simulator)

---

### 🚀 Start flexing today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/JJlSVt3Hdv6u4AogG)

<sub>Crafted with precision and ❤️ by the Discord Game Activity community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:202225,100:5865F2&height=120&section=footer)

</div>
