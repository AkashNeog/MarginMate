# MarginMate

### Know what every order actually earns.

**Live Website:** https://marginmate-eight.vercel.app/

**GitHub Repository:** https://github.com/AkashNeog/MarginMate

MarginMate is a restaurant profitability calculator designed for small restaurant owners and cloud-kitchen operators selling through food delivery platforms like Swiggy and Zomato.

It helps restaurant owners understand how much they actually earn from an individual order after accounting for platform commissions, GST, discounts, advertising, packaging, ingredient costs and other expenses.

## The Problem

Restaurant owners often see their sales revenue but struggle to understand the actual profit earned from each delivery order.

Platform commissions, taxes, discounts and operational expenses can significantly reduce earnings. MarginMate aims to make these costs easier to calculate and understand.

## Features

- **Order Profit Calculator:** Calculate estimated profit and profit margin for individual orders.
- **Expense Breakdown:** Account for platform commission, GST on commission, payment gateway fees, restaurant-funded discounts, advertising, packaging, ingredients and other operating costs.
- **Save Orders:** Save calculated orders for future reference.
- **Order History:** Review previously saved order calculations.
- **Dashboard:** View an overview of saved order information and profitability.
- **User Authentication:** Account registration and login using Firebase Authentication.
- **Restaurant Onboarding:** Set up restaurant information before using the application.

## Tech Stack

- React.js – Frontend
- Vite – Development and build tool
- Tailwind CSS – Styling
- Firebase Authentication – User authentication
- Cloud Firestore – Database
- Vercel – Deployment

## How It Works

1. Create an account or sign in.
2. Complete your restaurant onboarding.
3. Enter an order's value and associated expenses.
4. Calculate total expenses, estimated profit and profit margin.
5. Save the order.
6. Review saved calculations through the dashboard and order history.

## Getting Started

### Prerequisites

- Node.js
- npm
- A Firebase project

### Installation

Clone the repository:

```bash
git clone https://github.com/AkashNeog/MarginMate.git
```

Navigate to the project directory:

```bash
cd MarginMate
```

Install dependencies:

```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory and add your Firebase configuration:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

Replace the placeholder values with your Firebase project's configuration.

**Important:** Never commit your private `.env` file or expose sensitive credentials.

### Run Locally

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

## Current Scope

- Manual order and expense entry.
- Order-level profitability calculations.
- Saved order history and dashboard.
- Estimated results based on user-entered costs.

Automatic Swiggy and Zomato data integration is not currently implemented.

## Future Improvements

- Detailed ingredient-level cost breakdown.
- Flexible ingredient quantities and costs for individual orders.
- CSV payout imports.
- Automatic platform data integration.
- Dish-level profitability analysis.
- Business insights and recommendations.

## Project Vision

The goal of MarginMate is to make restaurant profitability easier to understand, starting with one simple question:

**After all the expenses, how much money does each order actually make?**

---

Built by **Akash Neog** with React, Firebase and a focus on solving real problems for restaurant owners.

**MarginMate — Know what every order actually earns.**
