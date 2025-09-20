# SatoshiCore Protocol

**Next-Generation Bitcoin Lending Protocol for the Stacks Layer 2 Ecosystem**

SatoshiCore is a **trustless peer-to-peer lending infrastructure** built on the Stacks blockchain, enabling **sBTC-backed loans** with automated risk management, credit scoring, and dynamic lending tiers. It empowers Bitcoin holders to unlock liquidity without selling their BTC, while offering yield opportunities to lenders in a fully decentralized manner.

---

## 🌐 System Overview

SatoshiCore combines the following key components:

* **Trustless Lending Pools**: Lenders deposit sBTC into the pool and earn yield through loan interest.
* **Automated Credit Scoring**: Borrower creditworthiness is determined by on-chain history, balances, and repayment behavior.
* **Tiered Loan Limits**: Progressive lending tiers, from micro-loans to institutional scale.
* **Automated Interest & Repayment Tracking**: Interest rates and repayment schedules are enforced at the smart contract level.
* **Transparent Risk Assessment**: Reputation and activity-based scoring guide borrowing eligibility.
* **Permissionless Access**: No intermediaries—any Bitcoin HODLer can participate.

---

## 🏗 Contract Architecture

### 1. **Core Data Maps**

* **`lender_info`**
  Tracks lender deposits, balances, and fund lock periods.

* **`active_loans`**
  Records borrower loans with amount, due block, interest, and issuance block.

* **`account_data_map`**
  Maintains borrower reputation: total loans, on-time repayments, and late repayments.

---

### 2. **Protocol State Variables**

* **`total_lending_pool`** → total sBTC locked by lenders.
* **`interest_rate_in_percent`** → global interest policy (default 15%).
* **`loan_duration_in_days`** → loan term length (default 14 days).
* **`lock_duration_in_days`** → lender fund lock-in period.
* **`admin`** → governance authority, with capability to adjust parameters.

---

### 3. **Functional Layers**

#### 🔹 Lender Interface

* `lend(amount)` → deposit sBTC into pool.
* `withdraw(amount)` → withdraw principal + yield after lock.
* `get-withdrawal-limit(lender)` → view current withdrawal eligibility.

#### 🔹 Borrower Interface

* `apply-for-loan(amount)` → request loan, evaluated by credit engine.
* `repay-loan(who)` → repay outstanding loan with interest.
* `repayment-amount-due(who)` → view repayment requirement.
* `get-loan-limit-info(who)` → query personalized loan cap.

#### 🔹 Credit & Risk Engine

* **Activity Score** → based on average sBTC balances.
* **Repayment Score** → based on punctuality of loan repayments.
* **Loan Limit Calculation** → combines both scores to assign tiered limits.

#### 🔹 Admin Governance

* `set-admin(who)` → transfer governance.
* `set-loan-duration-in-days(duration)` → adjust loan terms.
* `set-lock-duration-in-days(duration)` → configure lender fund lock-in.
* `set-interest-rate-in-percent(rate)` → update protocol interest.

#### 🔹 Query Interface

* `get-lending-pool-info()` → pool state and balances.
* `get-lender-info()` → detailed lender account status.
* `get-borrower-info(who)` → borrower account + repayment info.
* `get-loan-eligibility-info(who)` → real-time eligibility assessment.

---

## 🔄 Data Flow

### Loan Lifecycle

1. **Lender deposits** → sBTC sent into pool and mapped under `lender_info`.
2. **Borrower applies** → system evaluates eligibility (credit + balance check).
3. **Loan issued** → sBTC transferred from contract to borrower, `active_loans` updated.
4. **Repayment** → borrower repays principal + interest; credit history updated (`account_data_map`).
5. **Late/Missed repayment** → borrower credit reputation adjusted negatively.

### Lender Yield Cycle

1. Lender locks funds into pool.
2. Interest from borrower repayments accrues proportionally.
3. Upon unlock, lender withdraws **pro-rata pool balance + earned yield**.

---

## 📊 Credit Tiers

| Tier | Limit (sats) | Description  |
| ---- | ------------ | ------------ |
| 0    | 10,000       | Entry level  |
| 1    | 50,000       | Basic        |
| 2    | 100,000      | Standard     |
| 3    | 300,000      | Premium      |
| 4    | 500,000      | Elite        |
| 5    | 1,000,000    | Maximum tier |

---

## ⚙️ Deployment Notes

* Built in **Clarity**, ensuring deterministic, auditable logic.
* Requires an sBTC token contract (`sbtc-token`) for transfers and balances.
* Admin role bootstrapped at deployment with `tx-sender`.

---

## 📜 License

Open-sourced under MIT for community-driven innovation.
