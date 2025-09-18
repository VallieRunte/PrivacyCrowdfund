# Hello FHEVM: Quick Start Guide

## 🚀 Get Started in 15 Minutes

This quick start guide will get your first confidential dApp running in just 15 minutes!

### Prerequisites
- ✅ Node.js installed
- ✅ MetaMask browser extension
- ✅ Basic Solidity knowledge

## Step 1: Clone and Setup (3 minutes)

```bash
# Clone the repository
git clone [repository-url]
cd hello-fhevm-dapp

# Install dependencies
npm install

# Copy environment template
cp .env.example .env
```

## Step 2: Configure Environment (2 minutes)

Edit your `.env` file:
```env
ZAMA_RPC_URL=https://devnet.zama.ai
FHEVM_GATEWAY_URL=https://gateway.testnet.fhevm.org
```

## Step 3: Add Zama Network to MetaMask (2 minutes)

Add this network configuration:
- **Network Name**: Zama Testnet
- **RPC URL**: https://devnet.zama.ai
- **Chain ID**: 8009
- **Symbol**: ZAMA

Get test tokens: https://faucet.testnet.zama.ai

## Step 4: Deploy Smart Contract (3 minutes)

```bash
# Compile contracts
npx hardhat compile

# Deploy to Zama testnet
npx hardhat run scripts/deploy-fhevm.js --network zama
```

## Step 5: Start Frontend (2 minutes)

```bash
# Start the development server
cd frontend
npm install
npm start
```

Visit http://localhost:3000

## Step 6: Test Your dApp (3 minutes)

1. **Connect MetaMask** to your dApp
2. **Create a campaign** with encrypted target amount
3. **Make a contribution** with encrypted amount
4. **Verify privacy** - amounts are hidden but functionality works!

## 🎉 Congratulations!

You now have a working confidential dApp with:
- ✅ Encrypted campaign targets
- ✅ Private contribution amounts
- ✅ Confidential goal verification
- ✅ Full MetaMask integration

## Next Steps

1. **Read the full tutorial** for deep understanding
2. **Experiment** with different privacy features
3. **Build your own** confidential application
4. **Join the community** for support and discussions

## Need Help?

- 📖 **Full Tutorial**: `HELLO_FHEVM_TUTORIAL.md`
- 💬 **Discord**: [Zama Community](https://discord.gg/zama-ai)
- 🐛 **Issues**: Create GitHub issue for problems

Happy building with FHE! 🛡️