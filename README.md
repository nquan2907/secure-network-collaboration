# Secure Network Collaboration

<p align="center">
  <strong>A Secure and Reliable Client-Server Collaboration Platform</strong>
  <br/>
  Built with Python Socket Programming, TCP/TLS, Reliable UDP and AES-256-GCM.
</p>

---

## Overview

**Secure Network Collaboration** is a distributed client-server application designed to provide secure and reliable communication between multiple clients over a network.

The application uses raw socket programming to implement communication mechanisms at the transport layer. It combines TCP/TLS for authentication and session management with a custom reliable UDP protocol for real-time messaging and file transfers.

A lightweight web-based interface allows users to communicate, exchange files and monitor delivery progress.

The project explores practical concepts in Computer Networks, Network Security, Distributed Systems and Reliable Data Transmission.

## Key Features

- **Secure Authentication:** User registration, login and logout over verified TLS connections.
- **Real-time Messaging:** Private messaging and broadcast communication between connected clients.
- **Reliable UDP Transport:** Packet sequencing, acknowledgments, selective retransmission and per-stream ordering.
- **Secure Data Transmission:** AES-256-GCM encryption and authenticated packet headers.
- **File Transfer:** Chunk-based file transmission with SHA-256 integrity verification.
- **Offline Messaging:** Persistent message queues and synchronization after reconnection.
- **Flow Control:** Receiver-advertised credit and AIMD-based congestion control.
- **Persistent Storage:** SQLite-based inbox, outbox and message deduplication.
- **Web Interface:** Browser-based UI for messaging, connection status and file transfer monitoring.
- **Network Testing:** Fault injection, packet-loss simulation, load testing and protocol verification.

## System Architecture

The application follows a modular client-server architecture.

```text
                   +----------------------+
                   |     Web Interface    |
                   |    HTML / CSS / JS   |
                   +----------+-----------+
                              |
                   +----------v-----------+
                   |      Client App      |
                   |                      |
                   |  Authentication      |
                   |  Chat & File Transfer|
                   |  Local Message Store  |
                   +----------+-----------+
                              |
                 +------------+------------+
                 |                         |
            TCP / TLS                 Reliable UDP
                 |                         |
        Authentication,             Encrypted Chat,
        Session Control,             File Chunks,
        Offline Sync                 ACK & Retries
                 |                         |
                 +------------+------------+
                              |
                   +----------v-----------+
                   |     Central Server   |
                   |                      |
                   |  Authentication      |
                   |  User Registry       |
                   |  Message Relay        |
                   |  Session Management  |
                   +----------+-----------+
                              |
                   +----------v-----------+
                   |      SQLite DB       |
                   +----------------------+
```

### Communication Design

| Component | Responsibility |
|---|---|
| TCP/TLS | Authentication, session control and offline synchronization |
| Reliable UDP | Live messaging and file transfer |
| AES-256-GCM | Payload encryption and authentication |
| SQLite | Persistent message storage and recovery |
| HTTP/HTTPS | Local browser-based user interface |

## Technologies

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11+ |
| Networking | TCP, UDP, Raw Sockets |
| Transport Security | TLS / SSL |
| Cryptography | AES-256-GCM, SHA-256 |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Testing | Python unittest, Node.js |
| Network Analysis | Wireshark, Npcap |
| Version Control | Git, GitHub |

## Repository Structure

```text
secure-network-collaboration/
│
├── app/
│   ├── client.py
│   ├── run_client.py
│   ├── run_server.py
│   ├── common/
│   ├── features/
│   ├── security/
│   ├── server/
│   ├── transport/
│   └── web/
│
├── config/
├── docs/
│   ├── architecture.md
│   └── protocol.md
│
├── report/
│   └── Technical_Explanation_Report.pdf
│
├── scripts/
├── tests/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11 or later.
- A modern web browser.
- Node.js (optional, for JavaScript UI tests).
- Wireshark and Npcap (optional, for network traffic analysis).

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/secure-network-collaboration.git

cd secure-network-collaboration
```

### 2. Create a Virtual Environment

**Windows (PowerShell):**

```powershell
py -3 -m venv .venv

.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Linux / macOS:**

```bash
python3 -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Generate Encryption Key

```powershell
.\.venv\Scripts\python.exe scripts/generate_key.py
```

### 4. Start the Server

Open a terminal and execute:

```powershell
.\.venv\Scripts\python.exe -m app.run_server
```

### 5. Start Client Applications

Open separate terminals for each client.

**Client Alice:**

```powershell
.\.venv\Scripts\python.exe -m app.run_client --name alice --ui-port 8011
```

**Client Bob:**

```powershell
.\.venv\Scripts\python.exe -m app.run_client --name bob --ui-port 8012
```

### 6. Access the Web Interface

Open the following URLs in your browser:

- Alice: http://127.0.0.1:8011
- Bob: http://127.0.0.1:8012

Both clients can now log in and exchange messages or files.

> **Note:** The commands above start the application in demo mode. For password-based authentication and persistent account storage, refer to the secure account mode instructions in the project documentation.

## Testing

The project includes unit tests, integration tests and network fault-injection scenarios.

Run the complete Python test suite:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Run the smoke test:

```powershell
.\.venv\Scripts\python.exe -m scripts.smoke_test
```

Run the load test:

```powershell
.\.venv\Scripts\python.exe -m scripts.load_test
```

Run JavaScript UI tests:

```bash
node scripts/test_ui.cjs
```

Additional experiments:

```powershell
.\.venv\Scripts\python.exe -m scripts.lossy_benchmark --help

.\.venv\Scripts\python.exe -m scripts.flow_demo

.\.venv\Scripts\python.exe -m scripts.wireshark_demo
```

## Network and Security Concepts

This project demonstrates the practical implementation of several networking and security concepts:

- **Socket Programming:** Direct communication using Python TCP and UDP sockets.
- **Reliable Data Transmission:** Sequence numbers, ACKs, retransmissions and packet ordering.
- **Flow and Congestion Control:** Receiver-advertised credit and Additive Increase Multiplicative Decrease (AIMD).
- **Transport Layer Security:** Verified TLS connections for authentication and session management.
- **Authenticated Encryption:** AES-256-GCM for confidentiality and integrity protection.
- **Data Integrity:** SHA-256 verification for completed file transfers.
- **Fault Tolerance:** Recovery from connection interruptions, packet loss and process restarts.
- **Distributed Communication:** Multi-client communication through a centralized server.

## Limitations

- AIMD is implemented as a simplified congestion-control mechanism rather than a full TCP congestion-control algorithm.
- Demo mode uses in-memory session state.
- Interrupted file transfers are cleaned up rather than resumed.
- UDP peers share a demonstration encryption key; production-grade key exchange is not implemented.
- SQLite databases are locally stored and are not encrypted at rest.
- Separate-host LAN operation and long-duration network experiments have not been fully verified.

The application is intended for educational and experimental use, not production deployment.

## Documentation

For more technical details, refer to:

- [System Architecture](docs/architecture.md)
- [Protocol Specification](docs/protocol.md)
- [Technical Explanation Report](report/Technical_Explanation_Report.pdf)

## Contributors

| Contributor | Responsibility |
|---|---|
| Ta Tuan Khai | Server, authentication, session control and message routing |
| Dang Tuan Kiet | Reliable UDP transport, acknowledgments and flow control |
| Nguyen Le Quang Truc | Messaging, file transfer and data integrity |
| Phan Thi Thanh Binh | Client application and web interface |
| Huynh Le Nghi Quan | Cryptography, security testing and project verification |

---

<p align="center">
  <strong>Computer Networks Project</strong>
  <br/>
  Distributed and Streaming-based Client-Server Collaboration Application
</p>
