# Monad DEX CLI

A command-line tool for interacting with the Monad-based DEX. This tool allows you to manage wallets and interact with the DEX from your terminal.

## Features
- Manage multiple wallets securely (wallets are stored locally and ignored by git)
- Interact with the Monad DEX via CLI commands

## Getting Started

### Prerequisites
- Node.js installed
- GitHub CLI installed

### Installation
1. Clone the repository:
   ```powershell
   gh repo clone atechwebsol01/monad-dex-cli
   cd monad-dex-cli
   ```
2. Install dependencies:
   ```powershell
   npm install
   ```

### Usage
- Run the CLI tool:
  ```powershell
  node monad-cli.js
  ```
- Configure your wallets in `wallets.json` (this file is ignored by git for security).

## Security
- **Never share your `wallets.json` or private keys.**
- All sensitive files are included in `.gitignore`.

## License
MIT
