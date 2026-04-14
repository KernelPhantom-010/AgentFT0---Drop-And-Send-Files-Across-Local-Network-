# AgentFT0

> **Fast, simple LAN file transfer — no internet, no cloud, no hassle.**

AgentFT0 is a lightweight C++ / Qt desktop application that lets you transfer files directly between PCs on the same local network. One machine runs as a **server**, the other connects as a **client** — send files, receive files, drag and drop. That's it.

Originally planned with FTP as its transport layer, the protocol was intentionally left custom-built to keep the project lean and to deepen the engineering challenge.

---

## Showcase


![AgentFT0 in action](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExdXF2ZnBqazNkNWRuZ29pMzI0eXZ6NWxnazY5aWhucG81MjA1YWJpYiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/LCqRgUROt9UnzRBZRe/giphy.gif)

---

## Who Is This For?

- 👩‍💼 **Office workers** who need to pass files between desks without email or USB sticks
- 🖥️ **Multi-PC setups** where several machines need the same file from one source
- 🏠 **Home users** who want a quick, no-setup way to move files across their local network
- ⚡ **Anyone** who wants a compact, fast alternative to cloud uploads for purely local transfers

---

## Features

- 📡 **Server mode** — host a local file server on port `6700`, ready to send or receive files
- 📥 **Client download** — connect to any AgentFT0 server on the LAN and pull files directly
- 📤 **Client upload** — push files from your machine to the server
- 🖱️ **Drag & Drop** — drag files straight into the application window to queue them for transfer
- 💾 **Smart save location** — received files are saved in the same directory as the AgentFT0 executable
- 🔌 **Zero configuration** — no accounts, no internet connection, no external dependencies at runtime
- 🏗️ **Built with Qt** — clean, native-feeling GUI on all supported platforms

---

## How It Works

AgentFT0 ships as a single executable with three operating modes:

| Mode | Description |
|------|-------------|
| **A — Server** | Starts a local TCP server on port `6700`. Other devices on the LAN can connect to download or upload files. |
| **B — Client (Download)** | Connects to a running AgentFT0 server and downloads files to the local machine. |
| **C — Client (Upload)** | Connects to a running AgentFT0 server and pushes selected files to it. |

Files received by the server or downloaded by a client are stored in the **folder where the AgentFT0 executable is located**.

---

## Getting Started

### Prerequisites

- Windows / Linux / macOS *(Qt-supported platforms)*
- Qt 5.x or Qt 6.x runtime libraries
- Both machines must be on the **same local network (LAN)**

### Installation

1. Download the latest release from the Releases page.
2. Extract the archive to any folder.
3. Run `AgentFT0Release.exe` (Windows) or the corresponding binary on your platform.

> No installer required. The application is fully portable.

---

# Usage

### Starting a Server

1. Launch AgentFT0 on the machine that will act as the host.
2. Select **Start Server** mode in the UI.
3. Click on Start Server -> The server starts listening on **port 6700**.
4. Note the machine's local IP address (e.g. `192.168.1.x`) — clients will need this.
---
### Connecting as a Client (Download)

1. Launch AgentFT0 on the second machine.
2. Select **Download File** mode.
3. Enter the server's local IP address and click 'Connect'
4. Browse the available files, choose a specific file and click 'Download File' - it will appear in the AgentFT0 folder.
---
### Sending Files to a Server (Upload)

1. Launch AgentFT0 on the client machine.
2. Select **Send File** mode.
3. Enter the server's IP address.
4. **Drag & drop** files into the window 
5. Confirm the transfer by pressing 'SEND' — the server receives and saves the files automatically.

---

## Project Background

AgentFT0 was originally designed around the **FTP protocol**. This was deliberately set aside in favour of a custom TCP-based implementation to increase the technical scope of the project and keep the executable self-contained without relying on FTP library dependencies.

---

## Built With

- **C++** — core application logic and network layer
- **Qt Framework** — GUI, event loop, drag & drop, and cross-platform support
- **TCP Sockets (WinSock2)** — custom file transfer protocol over port 6700

---


## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

## Contact

Feel free to open an [issue](../../issues) for bug reports, feature requests, or questions.

