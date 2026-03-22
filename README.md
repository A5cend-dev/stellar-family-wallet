# stellar-family-wallet
Multi-user family wallet with role-based permissions and spending controls on Stellar
A multi-user Stellar wallet designed for families — with spending controls, allowances, savings goals, and role-based permissions for every family member.

![Stellar](https://img.shields.io/badge/Stellar-Network-blue?logo=stellar)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

Managing family finances requires structure, transparency, and trust. This platform creates a shared Stellar-based financial system where parents set the rules, children learn responsible spending, and every transaction is visible to the right people.

### Key Features
- **Role-Based Access** — Admin (parents), Member (teens), Junior (kids)
- **Spending Limits** — Per-member daily/weekly spend caps
- **Allowance Automation** — Schedule weekly/monthly allowances
- **Savings Goals** — Visual piggybank goals for children
- **Transaction Approval** — Large purchases require parent approval
- **Family Budget Overview** — See total family spending by category
- **Financial Education Mode** — Tips and lessons for younger members
- **Emergency Fund** — Protected reserve accessible only in emergencies

---

## 📁 Folder Structure

```
stellar-family-wallet/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── family.js           # Family group management
│   │   │   ├── members.js          # Add/manage family members
│   │   │   ├── transactions.js     # Send money & history
│   │   │   ├── allowances.js       # Allowance scheduling
│   │   │   ├── goals.js            # Savings goals
│   │   │   └── approvals.js        # Spend approval workflow
│   │   ├── services/
│   │   │   ├── stellarService.js   # Multi-sig wallet management
│   │   │   ├── allowanceEngine.js  # Automated allowance scheduler
│   │   │   ├── budgetService.js    # Spending categorization
│   │   │   ├── notificationService.js
│   │   │   └── roleService.js      # Permission enforcement
│   │   ├── models/
│   │   │   ├── Family.js
│   │   │   ├── Member.js           # With role & spending limits
│   │   │   ├── Transaction.js
│   │   │   ├── Allowance.js
│   │   │   ├── Goal.js
│   │   │   └── ApprovalRequest.js
│   │   └── middleware/
│   │       ├── roleCheck.js        # Enforce RBAC
│   │       └── spendingLimit.js    # Block over-limit transactions
│   └── config/
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── FamilyOverview/
│       │   ├── MemberCard/
│       │   ├── SpendingMeter/      # Visual spending limit bar
│       │   ├── SavingsJar/         # Kids' goal visualization
│       │   ├── ApprovalQueue/      # Parent approval inbox
│       │   ├── AllowanceScheduler/
│       │   └── BudgetBreakdown/
│       ├── pages/
│       │   ├── FamilyDashboard.jsx
│       │   ├── MemberView.jsx      # Each member's own view
│       │   ├── Goals.jsx
│       │   ├── Approvals.jsx
│       │   └── Settings.jsx
│       ├── hooks/
│       │   ├── useFamily.js
│       │   ├── useRole.js
│       │   └── useGoal.js
│       └── context/
│           └── FamilyContext.js
│
├── contracts/
│   ├── family_wallet.rs            # Soroban: multi-sig family account
│   └── spending_guard.rs           # Soroban: limit enforcement
│
├── docs/
│   ├── ROLES_AND_PERMISSIONS.md
│   ├── ALLOWANCE_SETUP.md
│   └── PARENT_GUIDE.md
│
└── tests/
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-org/stellar-family-wallet.git
cd stellar-family-wallet && npm install
cp .env.example .env && npm run dev
```

---

## 🔐 Role Permissions Table

| Feature | Admin (Parent) | Member (Teen) | Junior (Child) |
|---------|---------------|--------------|----------------|
| Send Money | ✅ Unlimited | ✅ Within limit | ❌ Request only |
| View All Txns | ✅ | Own only | Own only |
| Set Limits | ✅ | ❌ | ❌ |
| Approve Requests | ✅ | ❌ | ❌ |
| Savings Goals | ✅ | ✅ | ✅ |

---

## 📄 License

MIT © 2025 — Built on the Stellar Network
