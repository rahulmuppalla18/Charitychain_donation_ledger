# CharityChain 🧾 — Blockchain-Powered Donation Management System

**CharityChain** is a secure, Python-based system designed to manage and verify charitable donations using blockchain technology. It ensures transparency, accountability, and integrity in the donation process through HMAC signatures, proof-of-work mining, and Merkle tree validation.

---

## 🌟 Key Features

- ✅ Register and manage **Donors** and **Charitable Foundations**
- 🔐 Verify donations using **HMAC challenge-response authentication**
- ⛓️ Store transactions in a **secure blockchain** with mining and nonce verification
- 🌲 Ensure transaction integrity via **Merkle Tree** root hashes
- 📜 View detailed **donation histories** for both donors and foundations
- 📊 Inspect the **entire blockchain ledger** with metadata

---

## 🛠️ Architecture Overview

- **`Donors` & `CharitableFoundation`**: Classes to manage users and donation tracking
- **`Transactions`**: Handles donation data, digital signature generation, and challenge-response verification
- **`Block` & `Blockchain`**: Structure and validate blocks using Proof-of-Work and Merkle roots
- **`MerkleTree`**: Constructs a tree of transaction hashes for block integrity
- **`block.py`**: Main executable containing all logic and user interaction

---

## 🚀 Getting Started

### Requirements

- Python 3.7 or higher
- No external dependencies (uses Python standard libraries only)

### Setup & Run

```bash
git clone https://github.com/your-username/charitychain-donation-ledger.git
cd charitychain-donation-ledger
python block.py
```

---

## 💡 How It Works

Upon launching the CLI application, you can:

1. Register a **Charity** or a **Donor**
2. Make a **donation**, authenticated by a challenge
3. View **donation history** by donor or foundation
4. Inspect the **blockchain** and its blocks
5. Exit the system

When enough verified transactions accumulate, a new **block** is created through mining and added to the blockchain.

---

## 🔐 Security & Integrity Mechanisms

- **HMAC Signatures**: Ensures the authenticity of each transaction using a shared secret key.
- **Challenge-Response Mechanism**: Lightweight authentication step to validate donors before accepting donations.
- **Merkle Trees**: Enable tamper-evident verification of transactions inside a block.
- **Proof-of-Work**: Blocks are mined using a nonce that meets the set difficulty threshold (default: 4 leading zeros in hash).

---

## 📌 Example Output

```
Block 1:
  Timestamp       : 2025-07-17 14:00:00
  Previous Hash   : 0000abc...123
  Merkle Root     : a91cdef...890
  Transactions:
    - Donor ID     : 1
      Foundation ID: 2
      Amount       : $100
      Signature    : 6eaf...3c1b
```

---


