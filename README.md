# Payora – Offline UPI Payment System

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090979,50:302b63,100:00d4ff&height=220&section=header&text=PAYORA&fontSize=65&fontColor=ffffff&fontAlignY=38&desc=Offline%20Payment%20%7C%20Secure%20Mesh%20Networking&descAlignY=58&descSize=17&animation=fadeIn" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3000&pause=1000&color=00D4FF&center=true&vCenter=true&width=700&lines=Payments+Without+Internet+Connectivity;Secure+Encrypted+Transaction+Transfer;Intelligent+Mesh+Networking;Reliable+Deferred+Settlement" alt="Typing SVG" />

<br/>

**A Java Spring Boot-based offline-first payment simulation that demonstrates encrypted payment transfer, mesh-based packet relay, duplicate transaction prevention, and deferred settlement.**

<br/>

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?style=for-the-badge&logo=springboot)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven)
![Security](https://img.shields.io/badge/Security-RSA%20%7C%20AES--GCM-blue?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-H2-003B57?style=for-the-badge)

</div>

---

## Overview

**Payora** explores how digital payments could work when an internet connection is unavailable.

Traditional online payment systems require network connectivity to communicate with payment servers. Payora demonstrates an alternative approach: payment instructions are encrypted, transferred through a simulated mesh network, and synchronized with a backend server when an internet-connected bridge device becomes available.

The backend validates incoming payment packets, prevents duplicate processing, and performs internal account settlement.

> **Important:** Payora is an educational prototype inspired by offline UPI concepts. It does not connect to NPCI, banks, or actual UPI infrastructure. Its mesh network is simulated in software rather than using physical Bluetooth devices.

## Key Features

| Feature | Description |
|---|---|
| Offline Payment Simulation | Create payment instructions without immediate server connectivity. |
| Encrypted Transactions | Protect payment payloads using RSA and AES-GCM. |
| Mesh Networking | Simulate payment packet forwarding between virtual devices. |
| Deferred Settlement | Upload queued transactions when an internet-connected bridge becomes available. |
| Idempotency | Prevent duplicate processing of the same payment packet. |
| Replay Protection | Validate transaction timestamps before settlement. |
| Atomic Settlement | Use Spring transaction management for account updates. |
| Optimistic Locking | Use entity versioning to help prevent concurrent balance-update conflicts. |
| Transaction Dashboard | View and monitor the payment simulation. |

## How Payora Works

<div align="center">

<img src="https://img.shields.io/badge/STEP%2001-Create%20Payment-2563EB?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/STEP%2002-Encrypt%20Payload-7C3AED?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/STEP%2003-Mesh%20Packet%20Relay-0891B2?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/STEP%2004-Bridge%20Synchronization-0D9488?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/STEP%2005-Validate%20%26%20Settle-16A34A?style=for-the-badge" />

</div>

### Transaction Workflow

1. **Payment Creation:** A sender initiates a payment instruction containing sender details, receiver details, amount, nonce, and timestamp.
2. **Encryption:** The payment payload is protected using AES-256-GCM, while RSA-OAEP is used to encrypt the AES key.
3. **Mesh Relay:** Virtual devices forward encrypted payment packets between one another.
4. **Bridge Synchronization:** A virtual bridge device with internet connectivity uploads the packet to the backend.
5. **Validation:** The backend checks packet integrity, transaction freshness, and duplicate status.
6. **Settlement:** Valid transactions are processed through the settlement service, updating sender and receiver balances atomically.

## System Architecture

```mermaid
flowchart TD
    A["Sender Device"] --> B["Create Payment Instruction"]
    B --> C["Hybrid Encryption<br/>RSA + AES-GCM"]
    C --> D["Encrypted Payment Packet"]
    D --> E["Simulated Mesh Network"]
    E --> F["Virtual Relay Devices"]
    F --> G["Internet-Connected Bridge"]
    G --> H["Spring Boot Backend"]
    H --> I["Packet Validation"]
    I --> J["Idempotency & Replay Checks"]
    J --> K["Settlement Service"]
    K --> L[("Account Database")]
    K --> M["Transaction Ledger"]
```

## Technology Stack

### Backend
- Java 17
- Spring Boot 3.3
- Spring Web
- Spring Data JPA
- Maven

### Database
- H2 In-Memory Database
- Hibernate / JPA

### Security & Cryptography
- RSA-2048
- RSA-OAEP with SHA-256
- AES-256-GCM
- SHA-256 hashing

### Testing
- JUnit 5
- Concurrency testing
- Encryption and decryption tests
- Tampering and duplicate transaction tests

### Frontend
- HTML
- CSS
- JavaScript

## Security & Engineering Concepts

### 1. Hybrid Encryption

Payora uses hybrid encryption to protect payment information during transfer.

- AES-256-GCM encrypts the payment payload.
- RSA-OAEP encrypts the AES encryption key.
- GCM authentication detects unauthorized modifications to the encrypted payload.

### 2. Idempotency

A payment packet is identified using a SHA-256 hash of its encrypted content.

The backend uses atomic insertion to prevent concurrent requests from claiming the same packet simultaneously. A database uniqueness constraint provides an additional safeguard.

### 3. Replay Protection

Transaction timestamps are checked to reject packets outside the permitted freshness window.

### 4. Atomic Settlement

Spring's `@Transactional` mechanism ensures that sender debit and receiver credit are processed as one database transaction.

### 5. Concurrency Control

JPA optimistic locking with `@Version` helps protect account balances against conflicting concurrent updates.

## Project Structure

```text
Payora/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── ...
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── entity/
│   │   │       ├── repository/
│   │   │       ├── security/
│   │   │       └── config/
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

*The structure above represents the logical organization of the application. Adjust package and folder names to match your actual repository.*

## Getting Started

### Prerequisites

- Java 17 or later
- Maven (or the included Maven Wrapper)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/payora-offline-upi-payment-system.git
```

### 2. Navigate to the Project

```bash
cd payora-offline-upi-payment-system
```

### 3. Build the Application

Windows:

```bash
mvnw.cmd clean install
```

Linux / macOS:

```bash
./mvnw clean install
```

### 4. Run the Application

Windows:

```bash
mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
./mvnw spring-boot:run
```

### 5. Open the Application

Check the application startup logs and configuration for the server port, then open:

```text
http://localhost:8080
```

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/demo/send` | Simulate creation and sending of a payment |
| POST | `/api/bridge/ingest` | Receive and process an uploaded payment packet |

*Refer to the controller implementation for the exact request formats and additional endpoints.*

## Current Limitations

Payora is a prototype, not a production payment application.

- Mesh communication is simulated; no physical Bluetooth or Wi-Fi Direct communication is implemented.
- No actual UPI, NPCI, or bank settlement integration exists.
- H2 is used for demonstration rather than durable production storage.
- Production-grade sender authentication and digital signatures are not implemented.
- The in-memory idempotency mechanism is not distributed across multiple backend instances.
- Offline double-spending cannot be completely prevented by the current prototype.

## Future Enhancements

- [ ] Android application with real Bluetooth Low Energy communication.
- [ ] Persistent PostgreSQL database.
- [ ] Sender identity verification and digital signatures.
- [ ] Distributed idempotency using Redis.
- [ ] Secure bridge-device authentication.
- [ ] Improved transaction retry and recovery mechanisms.
- [ ] Audit logs and transaction monitoring.
- [ ] Production-grade security and key management.

## Learning Outcomes

Through Payora, the project explores practical software engineering concepts:

- Object-Oriented Programming in Java.
- Spring Boot application architecture.
- REST API development.
- Database transactions and JPA.
- Cryptographic encryption and integrity.
- Idempotency and duplicate request handling.
- Concurrency and optimistic locking.
- Distributed systems concepts.
- Unit and integration testing.

## Author

<div align="center">

**Aditya Hogade**

Software Engineer Intern | Java | Spring Boot | DSA

<a href="https://github.com/adityahogade">
<img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" />
</a>

</div>

---

<div align="center">

### PAYORA

**Payments Without Boundaries. Settlement With Trust.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090979,50:302b63,100:00d4ff&height=120&section=footer" width="100%" />

</div>