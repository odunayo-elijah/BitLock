# **BitLock Protocol**

### *Bitcoin-Backed Liquidity Through Trustless Collateralization*

---

## **Overview**

**BitLock Protocol** transforms **idle Bitcoin** into **productive capital** through a fully **trustless collateralization** system built on **Stacks smart contracts**.
The protocol enables users to **lock BTC** as collateral, **mint stablecoin liquidity**, and **retain full Bitcoin price exposure**, all while benefiting from **on-chain transparency**, **algorithmic risk controls**, and **automated liquidation safeguards**.

BitLock is designed with **institutional-grade security**, **modular configuration**, and **scalable financial primitives** that form the foundation for Bitcoin-native DeFi on Stacks.

---

## **System Overview**

The BitLock system operates as a **collateralized lending protocol** leveraging Stacks' smart contract capabilities to securely represent and manage Bitcoin-backed assets.

### **Core Functions**

* **BTC Collateralization:** Users deposit Bitcoin and establish overcollateralized positions.
* **Stablecoin Minting:** Loans are issued in synthetic stablecoins against BTC collateral.
* **Dynamic Risk Management:** Collateral ratios and liquidation thresholds ensure system solvency.
* **Oracle-Based Valuation:** BTC prices are securely maintained via trusted oracle feeds.
* **Automated Liquidation:** Positions below safety thresholds are automatically liquidated to preserve collateral integrity.

---

## **Architecture**

### **1. Contract Layers**

| Layer                   | Component                                           | Responsibility                                                                          |
| ----------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Core Protocol Layer** | `BitLock.clar`                                      | Manages user positions, collateral locking, loan issuance, repayments, and liquidations |
| **Oracle Layer**        | `collateral-prices` map                             | Maintains BTC and supported asset prices for valuation                                  |
| **Governance Layer**    | Admin functions (`initialize-platform`, `update-*`) | Provides parameter tuning and system initialization controls                            |
| **Accounting Layer**    | Data variables and maps                             | Tracks system metrics, user loans, and platform configuration                           |

---

### **2. Contract Architecture**

```
                    +-------------------------------+
                    |         BitLock Protocol       |
                    +-------------------------------+
                                |
           ---------------------------------------------------
           |                        |                         |
   +---------------+        +----------------+       +------------------+
   | User Loans    |        | Price Oracles  |       | Governance/Admin |
   |  (positions)  |        |  (BTC, STX)    |       |  Config, Updates |
   +---------------+        +----------------+       +------------------+
           |                        |                         |
           ---------------------------------------------------
                                |
                    +-------------------------------+
                    |       Core Protocol Logic      |
                    |  - Collateral Locking          |
                    |  - Loan Issuance               |
                    |  - Repayment & Liquidation     |
                    +-------------------------------+
```

---

## **Contract Components**

### **1. Constants & Error Definitions**

Defines standard error codes for authorization, validation, oracle errors, and loan operations.
Ensures predictable, gas-efficient error handling.

Key constants:

* `CONTRACT-OWNER` – Owner and initializer of the protocol
* `VALID-ASSETS` – Supported assets (currently `"BTC"`, `"STX"`)
* Error families: Authorization (100–106), Loan Ops (107–109), Oracle/Pricing (110–111)

---

### **2. Data Variables**

| Variable                   | Type   | Description                                        |
| -------------------------- | ------ | -------------------------------------------------- |
| `platform-initialized`     | `bool` | Tracks contract initialization state               |
| `minimum-collateral-ratio` | `uint` | Minimum collateral ratio required (default `150%`) |
| `liquidation-threshold`    | `uint` | Ratio triggering liquidation (default `120%`)      |
| `platform-fee-rate`        | `uint` | Protocol-level fee parameter                       |
| `total-btc-locked`         | `uint` | Aggregate BTC collateral in the system             |
| `total-loans-issued`       | `uint` | Cumulative loan count                              |

---

### **3. Data Maps**

| Map                 | Key                         | Value                                          | Description                             |
| ------------------- | --------------------------- | ---------------------------------------------- | --------------------------------------- |
| `loans`             | `{loan-id: uint}`           | Loan details (borrower, amounts, rate, status) | Stores each individual loan record      |
| `user-loans`        | `{user: principal}`         | `{active-loans: (list 10 uint)}`               | Tracks user loan IDs for easy reference |
| `collateral-prices` | `{asset: (string-ascii 3)}` | `{price: uint}`                                | Maintains oracle price feed per asset   |

---

### **4. Core Functions**

| Function                       | Type    | Description                                              |
| ------------------------------ | ------- | -------------------------------------------------------- |
| `initialize-platform`          | Public  | One-time setup by contract owner                         |
| `update-collateral-ratio`      | Public  | Adjusts minimum collateral requirement                   |
| `update-liquidation-threshold` | Public  | Adjusts system liquidation ratio                         |
| `update-price-feed`            | Public  | Updates oracle prices (owner-only)                       |
| `deposit-collateral`           | Public  | Records BTC deposit and updates totals                   |
| `request-loan`                 | Public  | Creates a new loan, validates collateralization          |
| `repay-loan`                   | Public  | Repays loan and releases collateral                      |
| `check-liquidation`            | Private | Evaluates and executes liquidation if threshold breached |
| `liquidate-position`           | Private | Marks loan as liquidated, resets user mapping            |

---

## **Data Flow**

### **1. Loan Creation**

```
[User] → deposit-collateral(amount)
          ↓
     [Protocol updates total-btc-locked]
          ↓
[User] → request-loan(collateral, loan-amount)
          ↓
  [BTC price fetched from oracle]
          ↓
  [Collateral ratio validated against requirement]
          ↓
  [Loan stored in 'loans' map]
          ↓
  [User loan index updated in 'user-loans']
```

### **2. Repayment & Liquidation**

```
[User] → repay-loan(loan-id, amount)
          ↓
 [Interest computed based on blocks elapsed]
          ↓
 [Loan marked 'repaid' + collateral released]
          ↓
 [Platform metrics updated]

or if ratio < threshold:
          ↓
 [check-liquidation → liquidate-position]
          ↓
 [Loan marked 'liquidated']
```

---

## **Security & Risk Management**

* **Collateralization Enforcement:** Loans can only be issued if BTC value ≥ `minimum-collateral-ratio × loan amount`.
* **Oracle Integrity:** Pricing sourced from verified feed via admin-set price maps.
* **Automated Liquidations:** Prevents undercollateralized loans from threatening solvency.
* **Administrative Safeguards:** Owner-only access for configuration changes.
* **Predictable Error Codes:** Reduces transaction ambiguity for front-end integrations.

---

## **Extensibility**

BitLock’s modular architecture allows for:

* Integration with **multi-asset collateral pools**.
* Expansion to **synthetic asset issuance**.
* Plug-in **automated market makers (AMMs)** for liquidation auctions.
* Future **DAO-controlled governance** via `CONTRACT-OWNER` role delegation.

---

## **Deployment Notes**

* Contract must be **initialized once** via `initialize-platform` by the `CONTRACT-OWNER`.
* BTC oracle price must be updated regularly using `update-price-feed`.
* Users interact only after initialization and valid pricing setup.
