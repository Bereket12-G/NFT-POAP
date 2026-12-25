# NFT-POAP

# 🎟️ Blockchain Event POAP

A decentralized Proof of Attendance Protocol (POAP) built on the Ethereum Sepolia testnet. Event attendees can mint a commemorative ERC-721 NFT badge by entering a secret event password.

## 🔗 Live Demo & Contract
- **Live Website:** [Paste your Netlify/Vercel link here]
- **Smart Contract (Sepolia):** `0xYourContractAddressHere`
- **Block Explorer:** [View on Sepolia Etherscan](https://etherscan.io)

## 🛠️ Tech Stack
- **Smart Contract:** Solidity (`^0.8.20`), OpenZeppelin (ERC-721, Ownable)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Ethers.js (v6)
- **Deployment & Testing:** Remix IDE, MetaMask, Ethereum Sepolia Testnet

## ✨ Key Features
- **Password-Gated Minting:** Uses `keccak256` hashing on-chain so the event password isn't stored in plain text.
- **Sybil Resistance (1 per wallet):** Tracks claimed addresses via a `mapping(address => bool)` to prevent duplicate mints.
- **Admin Controls:** Contract owner can rotate the secret password for future club events using `setSecretWord()`.

## 🚀 How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `frontend/index.html` in a browser with the **MetaMask** extension installed.
3. Switch MetaMask to the **Sepolia Test Network** (ensure you have a small amount of Sepolia test ETH).
4. Connect your wallet, enter the event password, and click **Mint My Badge**.
