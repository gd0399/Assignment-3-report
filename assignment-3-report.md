# Assignment 3 — Build, Deploy & Operate a Production-Style ERC-20 on DIDLab

**Student:** Dinesh Gunda  
**Team:** 12  
**Network:** Localhost (Hardhat)

---

## 1. Token Deployment Details

We implemented and deployed a custom ERC-20 smart contract named **CampusCreditV2**, which extends the OpenZeppelin ERC-20 standard and includes several production-style features:

- **Capped supply**
- **Pausable transfers**
- **Role-based access control**
- **Batch airdrops**

**Deployment parameters (from `.env`):**

- Token Name: `CampusCredit`
- Symbol: `CAMP`
- Cap (maximum supply): `2,000,000 CAMP`
- Initial Mint: `1,000,000 CAMP` (sent to deployer account)

**Deployer Address:**  
`0xfabb0ac9d68b0b445fb7357272ff202c5651694a`

**Deployed TOKEN_ADDRESS:**  
`0x6bdbb69660e6849b98e8c524d266a0005d3655f7`

**Deploy Block:** 1

---

## 2. Roles and Permissions

CampusCreditV2 uses OpenZeppelin’s **AccessControl**:

- **DEFAULT_ADMIN_ROLE** → Assigned to deployer (manages all roles).  
- **MINTER_ROLE** → Assigned to deployer (can mint tokens up to the cap).  
- **PAUSER_ROLE** → Assigned to deployer (can pause/unpause transfers).  

This role-based model is more secure and flexible than a single-owner model.  
In production:
- `PAUSER_ROLE` → could be given to a monitoring service.  
- `MINTER_ROLE` → could be restricted to a treasury contract.

---

## 3. Development & Deployment Workflow

### Step 1 — Compile the Contract
- Successfully compiled with **Solidity 0.8.24**.  

![Compile](./screenshots/compile.png)

---

### Step 2 — Deploy the Contract
- Used `deploy.ts` script with Hardhat + Viem.  
- Cap and initial mint passed as constructor args.  
- Logged contract address & tx hash.  

![Deploy](./screenshots/deploy.png)

---

### Step 3 — Interaction (Transfer & Approve)
- Executed `transfer-approve.ts`.  
- Performed:
  - Transfer: `100 CAMP`
  - Approve: `50 CAMP`
- Checked balances and allowance.  

![Transfer & Approve](./screenshots/transfer-approve.png)

---

## 4. Gas Awareness (Batch Airdrop vs Singles)

We tested the **batch airdrop function** vs individual transfers.

### Results
- **Batch Airdrop:** Gas = `92,403`  
- **Singles:** Gas = `102,380`  
- **Gas Saved:** ≈ **9.75%**

![Airdrop](./screenshots/airdrop.png)

### Why It’s Gas-Aware
- Uses **unchecked loops** for lower gas.  
- Includes **array length checks** to avoid wasted gas.  
- Enforces **cap** to prevent failed transactions.  
- Single transaction amortizes overhead.

---

## 5. Event Logs & Verification

Queried logs with `logs-query.ts` to verify role assignments and ERC-20 events.

![Logs 1](./screenshots/logs-1.png)  
![Logs 2](./screenshots/logs-2.png)  
![Logs 3](./screenshots/logs-3.png)  
![Logs 4](./screenshots/logs-4.png)

---

## 6. MetaMask & Network Setup (Optional)

For Localhost:

- **Network:** Hardhat Localhost  
- **RPC:** `http://127.0.0.1:8545`  
- **Chain ID:** `31337`  
- **Token Address:** `0x6bdbb69660e6849b98e8c524d266a0005d3655f7`

✔️ You should also add a screenshot here when you import the token into MetaMask:

```
screenshots/metamask.png
```

---

## 📂 Suggested Repo Structure

```
assignment-3-report/
│
├── assignment-3-report.md   # This markdown report
├── instructions.docx        # Original instructions
├── assignment-3-report.docx # Your Word report
└── screenshots/             # Folder with screenshots
    ├── compile.png
    ├── deploy.png
    ├── transfer-approve.png
    ├── airdrop.png
    ├── logs-1.png
    ├── logs-2.png
    ├── logs-3.png
    ├── logs-4.png
    └── metamask.png
```
