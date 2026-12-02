# 💬 Client–Server Chat Application using TCP & Streamlit

A real-time, multi-client chat application built with **TCP socket programming** in Python and a **Streamlit** web interface. Messages sent by one client are broadcast by a central server to every connected client. The TCP traffic was captured and analysed with **Wireshark** to verify the connection handshake and data transfer.



## 📌 Overview

This project demonstrates core **Computer Networks** concepts in a small, easy-to-run application:

- Client–server architecture
- TCP connection establishment (3-way handshake)
- Reliable, ordered data transfer over sockets
- Handling many clients at once with threads
- Inspecting real packets with Wireshark

## 🎯 Objectives

- Implement a client–server architecture using TCP sockets
- Support real-time chat between multiple users
- Build a simple interactive web UI with Streamlit
- Visualise and verify network communication using Wireshark

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Language | Python 3 |
| Networking | TCP Sockets (`socket` module) |
| Concurrency | Threading (one thread per client) |
| UI | Streamlit |
| Network analysis | Wireshark |

## 🏗️ Architecture

```
 ┌──────────┐                         ┌──────────┐
 │ Client A │ ──┐                 ┌── │ Client C │
 └──────────┘   │                 │   └──────────┘
                ▼                 ▼
            ┌──────────────────────────┐
            │   TCP Server (port 12345) │
            │   • accepts connections   │
            │   • one thread / client   │
            │   • broadcasts messages   │
            └──────────────────────────┘
                ▲
 ┌──────────┐   │
 │ Client B │ ──┘   (basic client or Streamlit UI)
 └──────────┘
```

## 📂 Project Structure

```
client-server-chat/
│
├── server.py          # Multi-client TCP server (broadcasts messages)
├── client.py          # Basic command-line socket client
├── streamlit_app.py   # Streamlit UI client
├── requirements.txt   # Dependencies
└── README.md          # Project documentation
```

## ⚙️ Features

- ✅ Multi-client chat support
- ✅ Real-time messaging with broadcast to all clients
- ✅ Reliable communication over TCP
- ✅ Streamlit web UI for sending and viewing messages
- ✅ Graceful handling of client connections and disconnections
- ✅ Beginner-friendly, readable code

## 🔄 How It Works

1. The server starts and listens for incoming connections on port `12345`.
2. Each client connects using the server's IP address and port.
3. A TCP connection is established through the 3-way handshake.
4. The server starts a new thread to handle each connected client.
5. When a client sends a message, the server broadcasts it to all connected clients.
6. The Streamlit UI displays incoming messages dynamically.
7. Wireshark can be used to observe the packet flow.

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- (Optional) Wireshark, for packet analysis

### Installation

```bash
git clone https://github.com/malya01/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

### Run

**1. Start the server**
```bash
python server.py
```

**2. Start a client** (open a new terminal for each client)

Streamlit UI:
```bash
streamlit run streamlit_app.py
```

or the basic command-line client:
```bash
python client.py
```

**3. Open multiple clients** and chat. Every message appears for all connected users.

> By default everything runs on `127.0.0.1` (localhost). To chat across devices, run the server on one machine and set the server's IP address in the client.

## 🔬 Network Analysis with Wireshark

Traffic was captured on the loopback interface using the filter:

```
tcp.port == 12345
```

### What the capture shows

| Packets | Meaning |
|---|---|
| `[SYN]` → `[SYN, ACK]` → `[ACK]` | TCP 3-way handshake: connection established |
| `[PSH, ACK]` (e.g. `Len=21`, `Len=6`) | Chat messages sent to the application, with acknowledgements |

**TCP 3-way handshake**
1. Client → Server: `SYN`
2. Server → Client: `SYN, ACK`
3. Client → Server: `ACK`

**Why source and destination are `127.0.0.1`:** the server and clients ran on the same computer, so traffic used the loopback interface (client → localhost → server → localhost → client). This is normal for local testing.

**Ports:** the server listens on `12345`. Each client uses a temporary (ephemeral) port assigned by the OS, such as `55523` or `60403`.

### Screenshots

<!-- Add your images to a /screenshots folder and update the paths below -->
| Streamlit UI | Wireshark capture |
|---|---|
| ![UI](screenshots/ui.png) | ![Wireshark](screenshots/wireshark.png) |

## 📚 What I Learned

- How TCP establishes a connection and delivers data reliably
- Designing a threaded server that serves multiple clients concurrently
- Using Wireshark to read and verify real network traffic
- Connecting a socket client to a Streamlit interface

## 🔧 Future Enhancements

- 🔐 User authentication
- 👤 Username support
- 💾 Chat history stored in a database
- 🔒 Private (one-to-one) messaging
- 🌐 Deployment on a cloud server

## 👩‍💻 Author

**Malya Chaturvedi**
MCA, Jaypee Institute of Information and Technology
GitHub: [@malya01](https://github.com/malya01) · Email: malyachaturvedi20@gmail.com
