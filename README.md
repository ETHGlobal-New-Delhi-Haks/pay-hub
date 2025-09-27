<p align="center">
  <img src="logo.png" alt="Pay Hub Logo" width="160"/>
</p>

<h1 align="center">Pay Hub — PYUSD Ecosystem for B2C Merchants</h1>

<p align="center">
  <b>Built at ETHGlobal New Delhi 2025</b> 🚀  
</p>

<p align="center">
  <a href="https://ethglobal.com/showcase"><img src="https://img.shields.io/badge/ETHGlobal-New%20Delhi%202025-blueviolet?logo=ethereum" alt="ETHGlobal Badge"></a>
  <a href="https://www.paypal.com/pyusd"><img src="https://img.shields.io/badge/Powered%20by-PYUSD-00b2ff?logo=paypal" alt="PYUSD Badge"></a>
  <a href="https://github.com/exadel-inc/CompreFace"><img src="https://img.shields.io/badge/Face%20Pay-CompreFace-green" alt="CompreFace Badge"></a>
</p>

---

## 🚀 Problem
Today, merchants—especially in the B2C sector—face a huge barrier: **cryptocurrency is complicated**.  
Most shop owners don’t understand private keys or DeFi infrastructure. What they really want is to **accept payments from customers easily** and be confident that the funds will arrive.

On the other hand, customers already hold different tokens across multiple wallets, but there is **no unified standard or simple UX** to use those tokens to pay in PYUSD.

---

## 💡 Our Solution
We built **Pay Hub**, an ecosystem that bridges this gap between customers and merchants.

- For merchants — everything is simple: they just install the app and start accepting **PYUSD**, no crypto knowledge needed.
- For customers — an aggregator that connects multiple wallets, requests permissions for tokens, and at checkout **automatically converts assets into PYUSD and sends them to the merchant** (conversion and routing are orchestrated by the backend/client through pre-defined paths).

This means:
- 🛍 Merchants always receive **PYUSD** in a single, unified standard.
- 👤 Customers can pay with any assets they hold, with no extra steps.
- ⚡ All the swapping and routing happens seamlessly “under the hood.”

---

## 🔥 Killer Feature — Face Pay
We introduced biometric payments: **Face Pay**.
- Customers can confirm payments using facial recognition — making checkout faster and more intuitive for both online and offline use cases.
- We leverage the open-source solution **CompreFace**: [https://github.com/exadel-inc/CompreFace](https://github.com/exadel-inc/CompreFace).
- At this stage, protection is basic (weak protection), but we plan to integrate full **liveness detection** and additional safeguards for production-ready security.

---

## 🧩 Repository Architecture

- **[pay-hub-evm-contracts](https://github.com/ETHGlobal-New-Delhi-Haks/pay-hub-evm-contracts)**  
  Smart contracts for token permissions and routing.
    - Escrow and transfer logic
    - Permit2 integration for secure approvals
    - **No automatic swaps are built-in**, but a **multi-transactor** is implemented, enabling automated conversions if paths are preconfigured.

- **[pay-hub-user-app](https://github.com/ETHGlobal-New-Delhi-Haks/pay-hub-user-app)**  
  The customer-facing wallet aggregator app.
    - Connects multiple wallets (EVM and more)
    - Manages tokens and approvals (permit flow)
    - One-click payments — “swap and send” (orchestration handled by the app/backend)
    - Built with **React + Capacitor** for iOS/Android support

- **[pay-hub-backend](https://github.com/ETHGlobal-New-Delhi-Haks/pay-hub-backend)**  
  Backend services and APIs.
    - Integrations with liquidity aggregators (1inch, etc.)
    - Orchestration of token swaps into PYUSD (via predefined routes)
    - REST API for both apps

- **[pay-hub-merchant-app](https://github.com/ETHGlobal-New-Delhi-Haks/pay-hub-merchant-app)**  
  The simple merchant application.
    - Accepts PYUSD with no crypto knowledge
    - Transaction notifications and merchant dashboard
    - Intuitive “install and start using” interface

---

## 🎯 Why This Matters
- 📈 PYUSD gets real **B2C adoption**, not just usage among crypto enthusiasts.
- 🏪 Merchants unlock new payment rails without any technical expertise.
- 🧑‍🤝‍🧑 Customers pay with their existing assets, no need to pre-convert to PYUSD.
- 🧾 Face Pay provides a frictionless checkout option, boosting adoption both online and offline.

**Pay Hub = the bridge between traditional business and crypto payments.**

---
