# Rental Manager – Property & Tenant Management Backend API

[![TypeScript](https://shields.io)](https://typescriptlang.org)
[![NestJS](https://shields.io)](https://nestjs.com)
[![Node.js](https://shields.io)](https://nodejs.org)

## Overview

**Rental Manager** is a server-side REST API built with **NestJS** and **TypeScript** to streamline property, lease, and tenant management workflows. It provides a modular, scalable backend foundation for tracking rental units, managing occupancy records, handling rent payments, and storing property-related documents or media uploads.

---

## Key Features

* **Property & Unit Management:** Create, update, and organize rental properties, individual units, and availability statuses.
* **Tenant & Lease Tracking:** Manage tenant profiles, lease agreements, and occupancy lifecycles.
* **Payment & Billing Records:** Track rent schedules, payment histories, and outstanding balances.
* **File & Document Uploads:** Built-in support for uploading and storing property photos, lease documents, and receipts (`uploads/`).
* **Modular NestJS Architecture:** Clean separation of concerns across controllers, services, DTOs, and validation pipes.

---

## Project Structure

```text
Rental-Manager/
├── src/                  # Core NestJS modules, controllers, services, and entities
├── test/                 # End-to-end (e2e) and unit test suites
├── uploads/              # Local storage for uploaded property images and documents
├── .env.development      # Development environment variables configuration
├── .eslintrc.js          # ESLint code quality and style rules
├── .prettierrc           # Prettier code formatting configuration
├── nest-cli.json         # NestJS CLI configuration
├── package.json          # Project dependencies and npm scripts
├── tsconfig.json         # TypeScript compiler configuration
└── tsconfig.build.json   # Production build TypeScript configuration
```

---

## Getting Started

### Prerequisites

* **Node.js** (v18 or higher recommended)
* **npm** (v9 or higher)
* A running database instance (configured via `.env.development`)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Rental-Manager
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Configuration:**
   Review and update `.env.development` (or create a `.env` file for production) with your database connection string, server port, and authentication secrets.

### Running the Application

```bash
# Standard start
npm run start

# Development mode with hot-reload (watch mode)
npm run start:dev

# Build and run in production mode
npm run build
npm run start:prod
```

### Running Tests

```bash
# Run unit tests
npm run test

# Run end-to-end tests
npm run test:e2e

# Generate test coverage report
npm run test:cov
```

---

## Author

**Wilfred Kisitu**  
* **GitHub:** [@wilfred130](https://github.com/wilfred130)
