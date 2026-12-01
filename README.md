# RentApp Shop — Tool Rental Storefront

A full-stack web application for browsing rental tools, managing a shopping cart, and placing rental orders. The project includes user authentication, a personal account, and wallet-based payment logic.

Developed as an independent learning project to practice modern frontend and backend development with Next.js, TypeScript, Prisma, and PostgreSQL.

## Overview

RentApp Shop is a storefront for a tool rental service. It integrates with the RentApp backend API to retrieve inventory data and provides a user-facing interface for selecting tools and placing rental orders.

The application includes user registration and authentication, a persistent shopping cart, rental cost calculation, and a wallet system.

This is an educational project and is not intended for commercial operation. Balance top-ups are simulated and are not connected to a real payment provider.

## Screenshots

### Main Page
![Main Page](./screenshots/main.png)

### Catalog
![Catalog](./screenshots/catalog.png)

### Product Details
![Product Details](./screenshots/tool-page.png)

### Shopping Cart
![Shopping Cart](./screenshots/cart.png)

### Order History & Wallet
![Order History & Wallet](./screenshots/orders-wallet.png)

## Features

### Catalog
- Fetching inventory from the RentApp backend API
- Automatic data revalidation every 60 seconds
- Individual tool pages
- Tool availability status
- Rental prices displayed per day

### Shopping Cart
- Add and remove tools
- Persistent cart state using Zustand and localStorage
- Adjust rental duration for each item
- Automatic rental cost calculation
- Order confirmation before submission

### Authentication
- User registration and login
- Email and password authentication
- Email verification using Resend
- Form validation with React Hook Form and Zod
- Protected pages and authenticated actions

### Personal Account
- User profile with contact information
- Wallet balance
- Transaction history
- Balance top-up through a simulated mechanism

### Rental Orders
- Server-side order creation
- Validation of cart data
- Checking current tool availability through the backend API
- Balance verification before payment
- Atomic database operations using Prisma transactions
- Recording payments in the wallet transaction history

## Tech Stack

**Frontend**
- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- shadcn/ui
- Base UI
- Zustand

**Forms & Validation**
- React Hook Form
- Zod

**Backend & Database**
- Next.js Server Actions
- Prisma ORM 7
- PostgreSQL 17
- Better Auth
- Resend

**Testing & Code Quality**
- Vitest
- React Testing Library
- Biome

**Development Tools**
- pnpm
- Docker Compose

## Architecture

The application uses a separate RentApp backend as its inventory data source.

- Inventory data is retrieved through public API endpoints.
- User accounts, rental orders, wallets, and transactions are stored in a PostgreSQL database.
- Prisma is used for database access.
- Better Auth handles authentication and session management.
- Zustand manages the client-side shopping cart.

Order creation and balance deduction are handled on the server. Payment records and order data are written within a database transaction to maintain data consistency.

## Getting Started

### Prerequisites

- Node.js
- pnpm
- Docker and Docker Compose

### Installation

Clone the repository:

```bash
git clone https://github.com/LeopoldWhereAMI/reant-app-shop.git
cd reant-app-shop
```

Install dependencies:

```bash
pnpm install
```

Start the PostgreSQL database:

```bash
docker compose up -d
```

Create a `.env` file in the project root and configure the required environment variables:

```env
DATABASE_URL=
RENT_APP_API_URL=
BETTER_AUTH_URL=
NEXT_PUBLIC_APP_URL=
RESEND_API_KEY=
```

Apply database migrations:

```bash
pnpm exec prisma migrate dev
```

Start the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start the development server |
| `pnpm build` | Build the application |
| `pnpm start` | Start the production server |
| `pnpm test` | Run tests with Vitest |
| `pnpm lint` | Check code with Biome |
| `pnpm format` | Format code with Biome |

## Project Status

This project was built independently as a learning and portfolio project. It is not intended to operate as a commercial rental service.

Real payment processing is not implemented. Wallet top-ups use a simulated mechanism.
