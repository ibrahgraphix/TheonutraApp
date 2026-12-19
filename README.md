# Theonutra – Distributor Management & Sales Platform

A full-stack cross-platform mobile application built for **Theonutra Company** to streamline product distribution, sales operations, and distributor management across East Africa.

The platform combines a React Native mobile application with a TypeScript-powered backend, providing a centralized system for managing business operations, tracking performance, and supporting distributor activities.

## Project Overview

Theonutra is designed to help Theonutra Company manage its distribution network through a digital platform.

Instead of relying on disconnected processes, the system brings important business operations together, including product catalog management, orders, payments, distributor teams, commissions, and performance tracking.

**Project Type:** Full-Stack Mobile Application  
**Platforms:** Android, iOS and Web  
**Architecture:** Mobile Application + REST API  
**Development:** TypeScript-based Monorepo

## Key Features

- **Product Catalog Management** – Manage and organize products available across the distribution network.
- **Order Management** – Support order processing and sales operations.
- **Payment Management** – Handle payment-related business workflows.
- **Digital Wallet** – Manage distributor wallet-related operations.
- **Commission Management** – Support commission calculations and tracking.
- **Distributor & Team Management** – Organize distributor networks and team activities.
- **Sales Analytics** – Monitor sales performance and business metrics.
- **Rank & Performance Tracking** – Support distributor rank and performance-volume calculations.
- **Customer Sales Management** – Track customer-related sales activities.
- **Notifications & Scheduled Tasks** – Support background and time-based operations.

## Technology Stack

| Area | Technologies |
|---|---|
| Mobile Development | React Native, Expo |
| Programming Language | TypeScript |
| Backend | Node.js, Express.js |
| Database & Backend Services | Supabase |
| State Management | Zustand |
| Form Management | React Hook Form |
| Validation | Zod |
| Navigation | React Navigation |
| Media Management | Cloudinary |
| Real-time Communication | WebSockets |
| Scheduled Tasks | Node Cron |
| Authentication & Tokens | JOSE |

## System Architecture

Theonutra follows a modular monorepo structure that separates mobile application development from backend API responsibilities.

```text
TheonutraApp/
│
├── apps/
│   ├── mobile/          # React Native / Expo application
│   │
│   └── api/             # Node.js / Express backend
│
├── packages/            # Shared packages
│
├── package.json         # Workspace configuration
├── tsconfig.base.json   # Shared TypeScript configuration
└── README.md
```

### Architecture Components

**1. Mobile Application**

Built with React Native and Expo, providing the user-facing experience across supported mobile platforms.

**2. Backend API**

Built with Node.js, Express and TypeScript to handle application logic, business operations, and communication with external services.

**3. Data & External Services**

Supabase provides backend and database services, while Cloudinary supports media management.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js 22 or later
- npm
- Android Studio (for Android development)
- Xcode (for native iOS development on macOS)
- Expo Go (for testing on a compatible physical device)

### 1. Clone the Repository

```bash
git clone https://github.com/ibrahgraphix/TheonutraApp.git

cd TheonutraApp
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Configure the required environment variables for the backend services and integrations.

Check the application's configuration files and source code for the required variable names.

Never commit credentials, API keys, or production secrets to GitHub.

### 4. Start the Backend

```bash
npm run dev:api
```

The API health check is available at:

```text
http://localhost:3001/health
```

### 5. Start the Mobile Application

Open another terminal and run:

```bash
npm run dev:mobile
```

Use the Expo CLI interface to launch the application on a supported device or emulator.

For Android:

```bash
npm -w mobile run android
```

For web:

```bash
cd apps/mobile

npm run web
```

### 6. Build the Backend

To compile the backend:

```bash
npm -w api run build
```

To start the compiled application:

```bash
npm -w api run start
```

## Development & Testing

The backend includes dedicated scripts for testing different business modules, including:

- Catalog operations
- Team management
- Orders and payments
- Commissions
- Analytics and accounts
- Wallet operations
- Distributor ranks and performance volume
- Customer sales
- Team bonuses
- Loyalty and audit events

These tests help validate individual business workflows and backend functionality.

## Project Goals

Theonutra aims to improve how distribution businesses operate by providing:

- Centralized business management.
- Better visibility into sales and distributor performance.
- More organized order and payment workflows.
- Improved distributor and team management.
- A scalable foundation for future business expansion.

## Author

**Ibrahim Suphian Shelukindo**  
Full-Stack Developer | Founder & CEO, Tanzania Apps Solutions

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/)

---

*Developed to solve real-world business challenges through practical software engineering.*
