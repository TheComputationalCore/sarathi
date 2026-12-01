<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Sarathi — Civilizational Mobility Network (@TheComputationalCore)          -->
<!--  Distributed Real-Time Transit & Heritage Booking Infrastructure            -->
<!--  Dual-Theme Vector Architecture (Auto-adapts to Dark & Light Mode)          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Sarathi — Civilizational Mobility Platform" />
</picture>

<p align="center">
  <a href="https://github.com/TheComputationalCore/sarathi/actions/workflows/ci.yml">
    <img src="https://github.com/TheComputationalCore/sarathi/actions/workflows/ci.yml/badge.svg" alt="CI Status" />
  </a>
</p>

<p align="center">
  <a href="https://sarathi-frontend-3zg8.onrender.com"><strong>🌐 Live Frontend Application</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/api/api_reference.md"><strong>📘 API Reference</strong></a>
  &nbsp;·&nbsp;
  <code>Java 17+ · Spring Boot 3</code>
  &nbsp;·&nbsp;
  <code>React · TailwindCSS</code>
  &nbsp;·&nbsp;
  <code>PostgreSQL (Neon)</code>
  &nbsp;·&nbsp;
  <code>Redis</code>
  &nbsp;·&nbsp;
  <code>STOMP WebSockets</code>
  &nbsp;·&nbsp;
  <a href="LICENSE"><code>MIT License</code></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ticker-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/ticker-light.svg" />
    <img src="assets/ticker-dark.svg" width="880" alt="Animated Distributed Mobility Ticker" />
  </picture>
</p>

<p align="center">
  <em>Production-grade real-time transit booking platform modeling <strong>civilizational mobility networks</strong> across heritage circuits, pilgrimage corridors, and cultural destinations—engineered with <strong>Redis distributed seat locking, STOMP WebSocket state synchronization, and Razorpay payment verification</strong>.</em>
</p>

<p align="center">
  <a href="#-executive-overview">Overview</a>
  &nbsp;·&nbsp;
  <a href="#-distributed-system-architecture">Architecture</a>
  &nbsp;·&nbsp;
  <a href="#-concurrency--booking-sequence">Seat Locking</a>
  &nbsp;·&nbsp;
  <a href="#-civilizational-domain-model">Domain Model</a>
  &nbsp;·&nbsp;
  <a href="#-application-interface-showcase">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#-technology-stack">Tech Stack</a>
  &nbsp;·&nbsp;
  <a href="#-running-locally">Run Locally</a>
  &nbsp;·&nbsp;
</p>

> [!NOTE]
> **Live Cloud Deployment:** Access the React frontend at [`sarathi-frontend-3zg8.onrender.com`](https://sarathi-frontend-3zg8.onrender.com). Backend services run on Render's free tier and may take **~30 seconds** to spin up on initial request after idle periods.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  EXECUTIVE OVERVIEW & CORE CAPABILITIES                                     -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧠 Executive Overview

**Sarathi** reimagines transit reservation systems as a **heritage mobility infrastructure**. Rather than modeling isolated point-to-point bus routes, the platform encodes historical and cultural topology:

```text
Civilizational Circuit ──▶ Transit Route ──▶ Heritage Nodes (YatraPoints) ──▶ Travelers
```

### Core Engineering Capabilities

* **🚍 Intelligent Circuit & Route Exploration:** Interactive discovery across heritage circuits, historical eras, and pilgrimage destinations with Leaflet map integration.
* **🎟 Distributed Seat Locking (Redis Concurrency Control):** Atomic TTL-based seat locks (`EX 300s`) prevent double-booking race conditions while users complete checkout.
* **⚡ Real-Time WebSocket Synchronization:** STOMP over WebSockets (`/topic/seat-updates`) broadcasts live seat lock, release, and booking events to all connected clients instantaneously.
* **💳 Cryptographically Verified Payments:** End-to-end **Razorpay** order creation and server-side signature verification prior to state commitment.
* **📄 Automated Digital Ticketing:** Generates downloadable **PDF e-tickets** embedded with scannable **QR codes** and booking confirmation metadata.
* **🛠 Administrative Operations Console:** Full governance over circuits, routes, fleet schedules, user accounts, and system bookings.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  DISTRIBUTED SYSTEM ARCHITECTURE                                            -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🏗 Distributed System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend Layer (React + Zustand + STOMP Client)"]
        UI[Interactive Seat Map &amp; Circuit Explorer]
        WS_SUB[WebSocket Subscriber<br/>/topic/seat-updates]
    end

    subgraph Backend["Backend Core (Spring Boot 3 + Spring Security + JWT)"]
        API[REST Controllers &amp; Auth Filter]
        LOCK_SVC[Seat Lock Coordinator]
        BOOK_SVC[Transactional Booking Service]
        PAY_SVC[Razorpay Verification Service]
        BROKER[STOMP Message Broker]
    end

    subgraph Data["Persistence &amp; Distributed State"]
        REDIS[(Redis Cache<br/>TTL Seat Locks · 300s)]
        PG[(PostgreSQL · Neon<br/>ACID System of Record)]
        RZP[Razorpay Payment Gateway]
    end

    UI -->|HTTPS / JWT| API
    API --> LOCK_SVC
    API --> BOOK_SVC
    API --> PAY_SVC

    LOCK_SVC <-->|SET NX EX 300| REDIS
    BOOK_SVC <-->|JPA / Hibernate| PG
    PAY_SVC <-->|Order &amp; Signature Verify| RZP

    LOCK_SVC -->|Publish Lock/Release| BROKER
    BOOK_SVC -->|Publish Confirmed| BROKER
    BROKER -.->|Real-Time Push| WS_SUB
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  CONCURRENCY CONTROL & BOOKING SEQUENCE                                     -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🔒 Concurrency & Real-Time Booking Sequence

To guarantee zero double-bookings under concurrent seat selection, Sarathi acquires an atomic **Redis TTL lock** before initiating payment:

```redis
SET seat:bus_12:seat_22 locked NX EX 300
```

* **5-Minute Checkout Window (`EX 300`):** Automatically releases abandoned seats back into the available pool if payment is not completed within 300 seconds.
* **Instant Fan-Out (`/topic/seat-updates`):** Every lock acquisition, TTL expiration, or confirmed reservation triggers a WebSocket event updating seat maps across all active browsers.

```mermaid
sequenceDiagram
    autonumber
    actor User as Traveler (React)
    participant API as Spring Boot API
    participant Redis as Redis Lock Store
    participant WS as STOMP WebSocket Broker
    participant RZP as Razorpay Gateway
    participant DB as PostgreSQL (Neon)

    User->>API: Select Seat (bus_12, seat_22)
    API->>Redis: SET seat:bus_12:seat_22 locked NX EX 300
    alt Seat Already Locked
        Redis-->>API: nil (Conflict)
        API-->>User: 409 Conflict (Seat Unavailable)
    else Lock Acquired
        Redis-->>API: OK
        API->>WS: Broadcast LOCKED to /topic/seat-updates
        API->>RZP: Create Payment Order
        RZP-->>API: Order ID
        API-->>User: Return Lock Token &amp; Order ID
        User->>RZP: Complete Checkout
        RZP-->>User: Payment Signature
        User->>API: Verify Payment Signature
        API->>DB: Commit Booking &amp; Payment (ACID)
        API->>Redis: DEL seat:bus_12:seat_22 (Transition to Sold)
        API->>WS: Broadcast BOOKED to /topic/seat-updates
        API-->>User: Return Confirmed Booking + QR PDF Ticket
    end
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  CIVILIZATIONAL DOMAIN MODEL & DATABASE SCHEMA                              -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧭 Civilizational Domain Model

```mermaid
erDiagram
    User ||--o{ Booking : makes
    Booking ||--|{ Passenger : contains
    Booking ||--|| Payment : has

    Bus ||--o{ BusSchedule : operates
    Bus ||--o{ RouteStop : contains
    Bus }o--|| Circuit : belongs_to

    BusSchedule ||--o{ Passenger : holds

    RouteStop }o--|| YatraPoint : references

    YatraPoint }o--o{ Theme : categorized_by
    YatraPoint }o--o{ Era : belongs_to
```

### Core Relational Entities

| Domain Group | Tables / Entities | Responsibility |
| :--- | :--- | :--- |
| **Mobility Topology** | `circuits`, `buses`, `schedules`, `route_stops` | Models multi-stop transit corridors, fleet assignments, and scheduled departures. |
| **Heritage Graph** | `heritage_nodes` (`YatraPoint`), `themes`, `eras` | Enriches geographic stops with historical eras, cultural themes, and pilgrimage context. |
| **Reservations & Ledger** | `users`, `bookings`, `passengers`, `payments` | Tracks authenticated travelers, passenger manifests, Razorpay transactions, and ticket states. |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  APPLICATION INTERFACE SHOWCASE (ALL 11 SCREENSHOTS)                        -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🖥 Application Interface Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🏛 Civilizational Mobility Homepage</strong><br />
      <sub>Heritage circuit discovery &amp; journey search</sub><br /><br />
      <img src="docs/screenshots/homepage1.png" alt="Homepage" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>🎨 Dynamic Theme &amp; Circuit Exploration</strong><br />
      <sub>Curated cultural themes &amp; historical eras</sub><br /><br />
      <img src="docs/screenshots/theme.png" alt="Theme Selection" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🔐 JWT Authentication Portal</strong><br />
      <sub>Secure traveler &amp; administrator sign-in</sub><br /><br />
      <img src="docs/screenshots/login.png" alt="Login" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>📝 Traveler Onboarding</strong><br />
      <sub>Account registration &amp; profile initialization</sub><br /><br />
      <img src="docs/screenshots/register.png" alt="Register" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🚌 Available Journeys &amp; Schedules</strong><br />
      <sub>Real-time route availability &amp; stop itineraries</sub><br /><br />
      <img src="docs/screenshots/AvailableJourneys.png" alt="Available Journeys" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>💺 Interactive Seat Map Selection</strong><br />
      <sub>Live WebSocket-synchronized coach layout</sub><br /><br />
      <img src="docs/screenshots/seatselection.png" alt="Seat Selection" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>⏱ Redis TTL Seat Lock Hold</strong><br />
      <sub>5-minute atomic reservation countdown</sub><br /><br />
      <img src="docs/screenshots/seatlocking.png" alt="Seat Locking" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>💳 Razorpay Checkout Options</strong><br />
      <sub>Integrated multi-mode payment gateway</sub><br /><br />
      <img src="docs/screenshots/paymentoptions.png" alt="Payment Options" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>✅ Server-Verified Payment Confirmation</strong><br />
      <sub>Cryptographic signature validation &amp; booking commit</sub><br /><br />
      <img src="docs/screenshots/payment.png" alt="Payment Success" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>👤 Traveler Profile &amp; Booking History</strong><br />
      <sub>Active journeys, past circuits &amp; ticket management</sub><br /><br />
      <img src="docs/screenshots/profile.png" alt="User Profile" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <strong>📄 Generated Digital E-Ticket (PDF + QR Code)</strong><br />
      <sub>Instant downloadable boarding pass with embedded QR verification</sub><br /><br />
      <img src="docs/screenshots/ticketpdf.png" alt="Ticket PDF" width="65%" />
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  TECHNOLOGY STACK & PROJECT STRUCTURE                                       -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🛠 Technology Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend & Security** | Java 17+ · Spring Boot 3 · Spring Security · JWT Authentication · Spring Data JPA |
| **Distributed State & Realtime** | Redis (Atomic TTL Locks) · STOMP WebSockets (`/topic/seat-updates`) |
| **Database & Payments** | PostgreSQL (Neon Serverless) · Razorpay Payment Gateway |
| **Frontend & UI** | React · React Router · TailwindCSS · Zustand · Framer Motion · Leaflet Maps · STOMP Client · Axios |
| **Infrastructure & CI/CD** | Docker · Docker Compose · GitHub Actions (`ci.yml`) · Render Cloud |

## 📂 Repository Architecture

```text
sarathi/
├── .github/workflows/
│   └── ci.yml                      # Automated build & verification pipeline
├── assets/
│   ├── banner-dark.svg             # Animated dark-mode mobility & lock telemetry banner
│   ├── banner-light.svg            # Animated light-mode mobility & lock telemetry banner
│   ├── ticker-dark.svg             # Animated dark-mode feature ticker
│   └── ticker-light.svg            # Animated light-mode feature ticker
├── frontend/
│   └── src/                        # React SPA, Zustand stores, Leaflet maps & STOMP client
├── src/
│   ├── controllers/                # REST endpoints & WebSocket message handlers
│   ├── services/                   # Redis lock coordinator, booking & Razorpay logic
│   ├── repositories/               # Spring Data JPA persistence interfaces
│   ├── entities/                   # Domain entities (Circuit, YatraPoint, Booking, Payment)
│   └── security/                   # JWT filters & Spring Security configuration
├── docs/
│   ├── api/
│   │   └── api_reference.md        # Complete REST & WebSocket API specification
│   ├── architecture/               # System design documentation
│   ├── database/                   # Schema & migration references
│   └── screenshots/                # 11 end-to-end UI walkthrough captures
├── Dockerfile                      # Backend container image definition
├── docker-compose.yml              # Multi-service local orchestration
└── README.md
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  DEPLOYMENT & LOCAL SETUP                                                   -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🚀 Cloud Deployment Topology

Sarathi runs across a decoupled cloud architecture on **Render**:

| Service Tier | Infrastructure | Role |
| :--- | :--- | :--- |
| **Frontend** | Render Static Site | Serves the compiled React SPA (`sarathi-frontend-3zg8.onrender.com`) |
| **Backend API** | Render Web Service | Runs Spring Boot 3 REST APIs & STOMP WebSocket broker |
| **Primary Database** | PostgreSQL (Neon) | Stores relational circuits, heritage nodes, bookings, and payment ledgers |
| **Distributed Cache** | Redis | Manages atomic `300s` seat locks and ephemeral concurrency state |

## ⚙️ Running Locally

### Prerequisites

* **Java 17+**
* **Node.js 18+ & npm**
* **PostgreSQL** & **Redis** (or run via `docker compose up`)

### 1. Clone Repository

```bash
git clone [https://github.com/TheComputationalCore/sarathi.git](https://github.com/TheComputationalCore/sarathi.git)
cd sarathi
```

### 2. Start Backend (Spring Boot 3)

```bash
./mvnw spring-boot:run
```

Backend API & WebSocket endpoint will be available at: **`http://localhost:8080`**

### 3. Start Frontend (React)

```bash
cd frontend
npm install
npm start
```

Frontend application will be available at: **`http://localhost:3000`**

---

<p align="center">
  <strong>MIT License</strong> © 2025–2026 <a href="https://github.com/TheComputationalCore"><strong>Dinesh Chandra (@TheComputationalCore)</strong></a><br />
  <sub>Engineered with distributed concurrency control, real-time WebSocket synchronization, and civilizational domain modeling.</sub>
</p>
