# 💬 TCP Chat Application

A real-time, multi-client chat application built from scratch with **TCP socket programming** in Python. A threaded server accepts many clients at once and broadcasts every message to the others, while a **Streamlit** web interface gives users a chat-bubble UI. The traffic was captured with **Wireshark** to verify the TCP handshake and data transfer on the wire.

---

## ✨ Features

- **Multi-client chat:** any number of users can join and talk at the same time
- **Real-time broadcast:** a message from one client reaches all other connected clients
- **Usernames:** the server asks each client for a username when it connects
- **Join / leave notifications:** everyone is told when a user enters or leaves
- **Streamlit UI:** chat bubbles (your messages vs. others), connect/disconnect buttons, server IP field
- **Console client:** a lightweight terminal client for testing without the UI
- **Graceful disconnects:** closed or crashed clients are removed cleanly, including abrupt resets on Windows
- **Network-verified:** TCP 3-way handshake and data packets confirmed in Wireshark

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Client A<br/>Streamlit UI] <-->|TCP| S
    B[Client B<br/>Streamlit UI] <-->|TCP| S
    C[Client C<br/>Console] <-->|TCP| S
    S[(TCP Server<br/>port 12345<br/>1 thread per client)]
```

### Message flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant O as Other clients
    C->>S: SYN
    S->>C: SYN, ACK
    C->>S: ACK (connection established)
    S->>C: "Enter your username: "
    C->>S: username
    S->>O: [SERVER] username has joined the chat!
    C->>S: chat message
    S->>O: [username]: chat message
    C->>S: closes connection
    S->>O: [SERVER] username has left the chat.
```

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Language | Python 3 |
| Networking | TCP sockets (`socket`, `AF_INET`, `SOCK_STREAM`) |
| Concurrency | `threading` (one thread per client), `threading.Lock` |
| UI | Streamlit |
| Network analysis | Wireshark |

## 📂 Project Structure

```
Tcp-chat-application/
├── server.py             # Multi-client TCP server (threads + broadcast)
├── client.py             # Streamlit UI client
├── client_socketTest.py  # Console client for quick testing
├── requirements.txt      # Dependencies
├── screenshots/          # Wireshark capture (and UI screenshot)
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Streamlit 1.37 or higher (the UI uses `st.fragment`)

### Install

```bash
git clone https://github.com/malya01/Tcp-chat-application.git
cd Tcp-chat-application
pip install -r requirements.txt
```

### Run

**1. Start the server** (keep this terminal open)
```bash
python server.py
```

**2. Start one or more clients**, each in its own terminal.

Streamlit UI:
```bash
streamlit run client.py
```
Enter a username, keep the server IP as `127.0.0.1`, and click **Connect**.

Console client (optional):
```bash
python client_socketTest.py
```

Open two or more clients and start chatting.

### Chat across devices on the same network
1. In `server.py`, change `HOST = '127.0.0.1'` to `HOST = '0.0.0.0'`.
2. Start the server on one machine and find its local IP address.
3. On another device, enter that IP in the **Server IP** field and connect.
4. Allow port `12345` through the server machine's firewall if needed.

## 🔬 Network Analysis with Wireshark

The capture below was taken on the loopback interface with the display filter `tcp.port == 12345`, with two clients connected to the server.

![Wireshark capture of the chat traffic](screenshots/wireshark.png)

### What the capture proves

| Packets | What it shows |
|---|---|
| `[SYN]` → `[SYN, ACK]` → `[ACK]` | The TCP 3-way handshake, once per client (client ports `55523` and `60403`) |
| `[PSH, ACK] Len=21` from port `12345` | The server's `"Enter your username: "` prompt (21 bytes) |
| `[PSH, ACK]` from a client port | The client's username and chat messages |
| `[ACK] Len=0` | Acknowledgements, which is TCP's reliable delivery in action |
| Messages relayed to the other client | The server's broadcast (a message received from one client is forwarded to the other) |

**Why `127.0.0.1` for both source and destination?** The server and the clients ran on one computer, so packets travel over the loopback interface (`Null/Loopback` in Wireshark). That is normal for local testing.

**Ports:** the server listens on the fixed port `12345`. Each client gets a temporary (ephemeral) port from the operating system.

## 🧠 Design Notes

- **Thread per client:** the server's `accept()` call blocks, so each connection is handed to its own daemon thread. One slow client never blocks the others.
- **Lock around shared state:** the list of connected clients is protected by a `threading.Lock` so threads cannot corrupt it while broadcasting or disconnecting.
- **No echo to sender:** the server broadcasts to everyone except the sender, and the UI adds your own message locally.
- **Thread-safe UI updates:** Streamlit's `session_state` is not thread-safe, so the background receive thread only puts messages into a `queue.Queue`. The UI drains that queue and refreshes the chat every second using `st.fragment(run_every=1)`.
- **Simple protocol:** messages are sent as UTF-8 text in the form `[username]: message`; server notices use the `[SERVER]` prefix.

## ⚠️ Known Limitations

- No authentication or encryption (messages travel as plain text)
- No message history, since messages are not stored
- No private (one-to-one) messaging
- Messages are read with a single `recv(4096)`, so there is no message framing for very large or back-to-back messages

## 🔧 Future Enhancements

- 🔐 User authentication and TLS encryption
- 💾 Chat history stored in a database
- 🔒 Private messaging
- 📏 Message framing (length-prefixed protocol)
- 🌐 Deployment on a cloud server

## 📚 What I Learned

- How TCP sets up a connection and delivers data reliably, and how to see it in real packets
- Building a concurrent server with threads and protecting shared state with locks
- Why UI frameworks need thread-safe hand-off (queues) from background network threads
- Using Wireshark to filter, read and explain real network traffic

## 👩‍💻 Author

**Malya Chaturvedi**, MCA student at Jaypee Institute of Information and Technology
GitHub: [@malya01](https://github.com/malya01) · Email: malyachaturvedi20@gmail.com
