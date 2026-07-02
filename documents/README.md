# WAVE Frontend

Smart Automated Motorbike Wash Management System with Advanced Booking & Loyalty Program

## Subject Information

- **Subject:** WDP301
- **Class:** SE1822

---

## Overview

WAVE is a web-based motorbike wash management system designed to improve customer experience and optimize daily operations.

The system provides:
- Online booking
- Tier-based loyalty program
- Customer and vehicle management
- Promotion management
- Wash history tracking

The platform helps businesses increase customer retention through personalized rewards and priority booking features.

---

## Main Features

### Customer Features
- Online booking
- Loyalty points tracking
- Wash history management
- Vehicle management
- Tier-based booking priority

#### Loyalty Tiers

| Tier | Booking Window |
| :--- | :--- |
| Member | 7 days |
| Silver | 10 days |
| Gold | 12 days |
| Platinum | 14 days |

---

### Loyalty System
- Earn points based on spending
- Automatic tier upgrade/downgrade
- Redeem points for:
  - Discounts
  - Free washes
  - Additional services

---

### Admin Features
- Manage bookings and customers
- Configure loyalty rules
- Create promotions
- Monitor business performance

---

## Main Entities

- Customer
- Customer Vehicles
- Booking / Wash History
- Loyalty Points
- Promotions

---

## Project Scope

- Booking management
- Loyalty management
- Promotion management
- Customer management

---

## Tech Stack

- Next.js
- TypeScript
- Tailwind CSS
- pnpm

---

## Getting Started

### Prerequisites

- Node.js >= 18
- pnpm

Install pnpm globally:
```bash
npm install -g pnpm
```

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project folder:
   ```bash
   cd <project-folder>
   ```

3. Install dependencies:
   ```bash
   pnpm install
   ```

---

### Running the Project

Start the development server:
```bash
pnpm dev
```

Open your browser at [http://localhost:3000](http://localhost:3000).

#### Test Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | admin@washauto.local | Admin@123 |
| Manager | manager@washauto.local | Manager@123 |
| Cashier | cashier@washauto.local | Cashier@123 |
| Washer | washer@washauto.local | Washer@123 |
| Customer | kha@gmail.com | 123123123 |