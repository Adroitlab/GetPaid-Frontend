GetPaid – Frontend Repository

## Overview

**GetPaid** is a cross-border freelance payment platform designed to help contributors, freelancers, and remote workers get paid **instantly, affordably, and reliably**, regardless of geography. The platform abstracts blockchain complexity while leveraging the **Stellar network** as a high-speed, low-cost settlement layer.

This repository contains the **frontend application** for GetPaid. It is responsible for delivering a clean, intuitive, and trust-driven user experience that feels familiar to Web2 users while operating on Web3 financial rails.

---

## Product Aims

The GetPaid frontend exists to achieve the following core objectives:

### 1. Frictionless Payments Experience

Enable freelancers to receive and manage payments without needing prior blockchain knowledge. Users should be able to:

* View incoming payouts in real time
* Withdraw funds to local fiat rails with minimal steps
* Understand payment status clearly and confidently

### 2. Web2-Grade UX on Web3 Infrastructure

The interface must feel comparable to modern fintech products such as Payoneer, Wise, or PayPal:

* Clear language, not crypto jargon
* Predictable flows and feedback
* Strong visual hierarchy and accessibility

### 3. Trust and Transparency

Payments are financial interactions. The frontend must:

* Clearly show transaction states (pending, completed, failed)
* Provide visibility into escrowed funds and releases
* Reinforce user confidence through consistent design and messaging

### 4. Global-First Design

GetPaid is built for a global audience, especially freelancers in emerging markets:

* Mobile-responsive by default
* Localized currency and payout method presentation
* Performance-conscious for low-bandwidth environments

---

## Scope of the Frontend

The frontend application is responsible for:

* User onboarding and authentication flows
* Freelancer dashboard (balances, payouts, history)
* Escrow and milestone status visibility
* Withdrawal initiation and confirmation
* Platform notifications and alerts
* Settings, profile, and compliance status views

The frontend **does not**:

* Handle private key management directly
* Execute blockchain transactions independently
* Perform compliance or payout orchestration logic

Those responsibilities are delegated to the backend and smart contract layers.

---

## Technology Stack

The GetPaid frontend is built using a modern, production-grade React stack.

### Core Technologies

* **React** – Component-based UI framework
* **TypeScript** – Type safety and maintainability
* **Next.js** – Routing, rendering, and performance optimization
* **Tailwind CSS** – Utility-first styling system

### State & Data

* Client-side state management (React-based store)
* API-driven data fetching from the GetPaid backend
* Webhook and polling-based UI updates for payout status

### Design Principles

* Mobile-first layouts
* Consistent spacing, typography, and color usage
* Accessibility-aware components (WCAG-aligned where possible)

---

## High-Level User Flows

### Freelancer Payout Flow

1. User logs in to the dashboard
2. Incoming payout appears in balance view
3. User reviews payout details
4. User initiates withdrawal
5. UI reflects real-time status updates until completion

### Escrow Visibility Flow

1. User views active escrowed payments
2. Milestones and conditions are clearly displayed
3. Release or approval status updates automatically

---

## Repository Structure (Indicative)

```
getpaid-frontend/
│
├── src/
│   ├── components/      # Reusable UI components
│   ├── pages/           # Application routes
│   ├── layouts/         # Page-level layouts
│   ├── hooks/           # Custom React hooks
│   ├── services/        # API clients
│   ├── styles/          # Global styles
│   └── utils/           # Helpers and constants
│
├── public/              # Static assets
└── README.md
```

---

## Design Philosophy

The GetPaid frontend should consistently communicate three ideas:

* **Speed** – Payments happen instantly
* **Clarity** – Users always know what is happening
* **Reliability** – Funds are safe, traceable, and predictable

Every UI decision should reinforce these principles.

---

## Contribution Guidelines

This repository is intended to be:

* Modular and maintainable
* Friendly to open-source contributors
* Easy to reason about for new maintainers

Contributors are expected to:

* Follow established component and naming conventions
* Write clear, self-documenting code
* Prioritize user clarity over technical cleverness

---

## Relationship to Other Repositories

* **getpaid-backend**
  Handles authentication, payouts, compliance, and integrations.

* **getpaid-contracts**
  Contains Soroban smart contracts for escrow and on-chain settlement.

The frontend communicates exclusively with the backend and does not directly orchestrate blockchain transactions.

---

## Long-Term Vision

As GetPaid scales, the frontend will evolve to support:

* Advanced payout analytics
* Multi-currency and multi-asset views
* Platform and enterprise dashboards
* Deeper localization and accessibility support

This repository is a foundational layer for building a **global, inclusive payment experience** for the modern workforce.

---

## License

This project is open-source and governed under the license defined in the repository.

---

**GetPaid — Built to help the world’s contributors get paid, instantly.**


