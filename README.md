<div align="center">

# Theonutra

**A distributor management and sales platform designed to digitize product distribution, orders, payments, and business operations across East Africa.**

[GitHub Repository](https://github.com/ibrahgraphix/TheonutraApp)

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)](https://reactnative.dev/) [![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)](https://expo.dev/) [![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/) [![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)](https://expressjs.com/) [![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)

</div>

---

## 1. Overview

Theonutra is a full-stack mobile application developed for Theonutra Company to support its product distribution and distributor network across East Africa.

The system provides a centralized digital platform for managing distribution activities, customer orders, payment-related operations, distributor accounts, and business performance.

The project is structured as a TypeScript monorepo, separating the React Native mobile application from the Node.js backend API.

### Project Information

| Attribute | Details |
|---|---|
| Project | Theonutra |
| Category | Distributor Management & Sales |
| Application | Cross-platform mobile application |
| Frontend | React Native + Expo |
| Backend | Node.js + Express |
| Language | TypeScript |
| Architecture | Mobile Client + REST API |
| Repository | GitHub |

## 2. Core Business Modules

The application is organized around business operations and distributor workflows.

### Product & Sales Management
- Product catalog operations.
- Customer sales management.
- Order-related workflows.
- Sales activity tracking.

### Distributor Management
- Distributor account management.
- Team management.
- Distributor performance tracking.
- Rank and qualification calculations.
- Commission-related operations.

### Financial Operations
- Wallet-related functionality.
- Payment management workflows.
- Commission tracking.
- Team bonus calculations.
- Financial activity records.

### Business Intelligence
- Sales analytics.
- Distributor performance metrics.
- Volume tracking.
- Business activity monitoring.

### Platform Operations
- Authentication and access management.
- Image and document selection.
- QR code-related functionality.
- Scheduled backend tasks.
- Audit and loyalty-related business workflows.

## 3. Technology Stack

| Layer | Technologies |
|---|---|
| Mobile | React Native, Expo |
| Language | TypeScript |
| Backend | Node.js, Express.js |
| Database & Backend Services | Supabase |
| State Management | Zustand |
| Form Management | React Hook Form |
| Validation | Zod |
| Navigation | React Navigation |
| Media Integration | Cloudinary |
| Real-time Communication | WebSockets |
| Scheduled Tasks | Node Cron |
| Authentication Utilities | JOSE |

## 4. System Architecture

Theonutra follows a client-server architecture using a monorepo structure.

The mobile application handles user interactions and communicates with the backend through API requests. The backend manages application logic, data operations, and integrations with supporting services.

### High-Level Architecture

```mermaid
flowchart TB
    USER[Distributor / Customer / Admin]
    MOBILE[React Native + Expo Mobile App]
    API[Node.js + Express REST API]
    AUTH[Authentication & Authorization]
    DB[(Supabase / Database)]
    MEDIA[Media Storage]
    JOBS[Scheduled Background Jobs]
    REALTIME[Real-time Communication]

    USER --> MOBILE
    MOBILE --> API
    API --> AUTH
    API --> DB
    API --> MEDIA
    API --> JOBS
    API --> REALTIME
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Mobile Client | User interface and mobile application workflows |
| Backend API | Business logic and request processing |
| Authentication | Identity verification and access control |
| Database | Persistent business and application data |
| Media Services | Image and document handling |
| Background Jobs | Scheduled business operations |
| Real-time Services | Live application communication |

## 5. Backend Architecture

The backend is implemented using Node.js, Express and TypeScript.

It acts as the central application layer between the mobile client, database, and supporting services.

### Request Processing Flow

```text
Mobile Application
       |
       v
  HTTP Request
       |
       v
   API Routes
       |
       v
  Middleware
       |
       v
 Controllers
       |
       v
 Business Services
       |
       v
 Database / External Services
       |
       v
   API Response
       |
       v
 Mobile Application
```

### Architectural Principles

- Modular business logic.
- Separation of API routes and request handling.
- Centralized data operations.
- Reusable application services.
- Type-safe backend development.
- Integration with external services.

## 6. Database & Business Domain Design

The application uses Supabase as part of its backend infrastructure.

The database supports the application's core business domains.

### Business Data Domains

| Domain | Responsibility |
|---|---|
| Users & Accounts | User identities and account information |
| Products | Product catalog and availability |
| Orders | Order and sales records |
| Customers | Customer-related information |
| Distributors | Distributor account and profile data |
| Teams | Distributor team relationships |
| Commissions | Commission-related records |
| Wallets | Wallet-related financial operations |
| Payments | Payment-related records |
| Analytics | Business performance information |
| Audit | Business activity tracking |

*This is a conceptual business-domain overview, not a complete database schema.*

## 7. REST API Architecture

The backend exposes API functionality to the mobile application.

API responsibilities are organized around the application's business domains.

### API Health

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check backend service availability |

### Business API Modules

The following table describes the API domain structure. Exact route paths and HTTP methods should be documented from the backend route definitions.

| API Domain | Responsibility |
|---|---|
| Authentication | Login, identity and session management |
| Products | Product catalog operations |
| Orders | Order processing and management |
| Customers | Customer-related operations |
| Distributors | Distributor account management |
| Teams | Team relationships and management |
| Commissions | Commission calculation and tracking |
| Wallet | Wallet-related operations |
| Payments | Payment workflows |
| Analytics | Sales and performance reporting |
| Loyalty | Loyalty-related operations |
| Audit | Business activity records |

### API Design Considerations

- Centralized backend request processing.
- Business-domain-based API organization.
- TypeScript for request and response type safety.
- Server-side validation.
- Authentication and authorization.
- Consistent error handling.

## 8. Monorepo Structure

The project uses npm workspaces to organize multiple applications within one repository.

```text
TheonutraApp/
│
├── apps/
│   │
│   ├── mobile/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── screens/
│   │   │   ├── navigation/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   └── utils/
│   │   │
│   │   └── package.json
│   │
│   └── api/
│       ├── src/
│       │   ├── routes/
│       │   ├── controllers/
│       │   ├── services/
│       │   ├── middleware/
│       │   ├── config/
│       │   └── index.ts
│       │
│       └── package.json
│
├── packages/
│   └── shared/
│
├── package.json
├── package-lock.json
├── tsconfig.base.json
└── README.md
```

*The directory tree above illustrates the intended architectural organization; adjust individual subdirectories to match the current implementation.*

## 9. Mobile Application Architecture

The mobile application is developed using React Native and Expo.

It provides the primary interface through which users interact with the platform.

### Responsibilities

- Screen rendering and navigation.
- User interaction and form handling.
- Application state management.
- API communication.
- Image and document selection.
- QR code-related interfaces.
- Data presentation and business workflows.

The separation between mobile and backend applications allows each component to evolve independently while maintaining a shared codebase.

## 10. Deployment & Environment Architecture

The repository contains separate mobile and API applications.

### Deployment Components

| Component | Technology |
|---|---|
| Mobile Application | Expo / React Native |
| Android Distribution | Android build and publishing workflow |
| iOS Distribution | iOS build and publishing workflow |
| Backend | Node.js / Express |
| Database Services | Supabase |
| Media Integration | Cloudinary |

### Deployment Flow

```text
          GitHub Repository
                 |
                 v
          Development Build
                 |
          +------+------+
          |             |
          v             v
     Mobile App      Backend API
          |             |
          v             v
    Expo / EAS      API Hosting
          |             |
          v             v
    Android / iOS   Database Services
                    External Integrations
```

**Production deployment:** Add the actual API hosting provider, production API URL, Android distribution link, and iOS distribution link when available.

### Environment Configuration

The mobile and backend applications should use separate environment configurations.

Typical configuration categories include:

| Configuration | Purpose |
|---|---|
| API Base URL | Backend communication |
| Supabase URL | Database service connection |
| Supabase Keys | Backend service access |
| Media Configuration | Image and file handling |
| Authentication Configuration | Token and identity management |

Use the actual variable names defined in the respective application configurations. Never commit production credentials or secrets.

## 11. Getting Started

### Prerequisites

- Node.js 22 or later.
- npm.
- Android Studio for Android development.
- Xcode for native iOS development on macOS.
- Expo Go for compatible physical-device testing.

### 1. Clone Repository

```bash
git clone https://github.com/ibrahgraphix/TheonutraApp.git

cd TheonutraApp
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Set up the required configuration for the mobile application and backend.

Ensure the mobile application points to the correct backend API URL.

### 4. Start Backend API

```bash
npm run dev:api
```

The backend runs locally at:

```text
http://localhost:3001
```

Health check:

```text
http://localhost:3001/health
```

### 5. Start Mobile Application

In another terminal:

```bash
npm run dev:mobile
```

Launch Android:

```bash
npm -w mobile run android
```

For web development, where configured:

```bash
cd apps/mobile
npm run web
```

### 6. Build Backend

```bash
npm -w api run build
```

Start production build:

```bash
npm -w api run start
```

## 12. Testing & Quality Assurance

The backend includes dedicated testing scripts covering several business domains.

The test coverage areas include:

- Product catalog.
- Orders and payments.
- Distributor teams.
- Commission calculations.
- Wallet operations.
- Customer sales.
- Analytics and accounts.
- Distributor ranks and performance volume.
- Team bonuses.
- Loyalty operations.
- Audit events.

These domain-specific tests support the validation of important business workflows.

## 13. Screenshots

Add application screenshots under a `docs/screenshots/` directory.

```text
docs/
└── screenshots/
    ├── login.png
    ├── home-dashboard.png
    ├── products.png
    ├── orders.png
    ├── wallet.png
    ├── team-management.png
    └── analytics.png
```

Display selected screens here:

| Dashboard | Products |
|---|---|
| ![Dashboard](docs/screenshots/home-dashboard.png) | ![Products](docs/screenshots/products.png) |

| Orders | Wallet |
|---|---|
| ![Orders](docs/screenshots/orders.png) | ![Wallet](docs/screenshots/wallet.png) |

## 14. Engineering Considerations

This project demonstrates practical software engineering concepts:

- **Monorepo architecture:** Multiple applications maintained within one repository.
- **Cross-platform development:** Shared React Native codebase for supported platforms.
- **Backend API design:** Centralized business logic and API communication.
- **Database integration:** Persistent data management through Supabase.
- **Business logic implementation:** Distribution, commissions, wallets and performance workflows.
- **Background processing:** Scheduled application operations.
- **External integrations:** Supporting media and communication services.
- **Type safety:** TypeScript across application and backend codebases.

## 15. Future Improvements

- Expanded business analytics.
- Improved real-time distributor communication.
- Additional reporting and export capabilities.
- Further optimization of mobile application performance.
- Expanded automated integration testing.

## 16. Author

**Ibrahim Suphian Shelukindo**

Full-Stack Developer | Founder & CEO, Tanzania Apps Solutions

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [Your LinkedIn Profile]([https://www.linkedin.com/](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/))

---

*Building scalable digital systems that simplify business operations and empower distribution networks.*
