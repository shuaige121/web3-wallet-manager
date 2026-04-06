# Web3 Wallet Manager

A batch Web3 wallet management tool built with Tauri v2. Native Windows desktop app, single-file portable EXE. Custom build for a friend.

![screenshot](docs/screenshot.png)

## Download

**[Download Latest Release](../../releases/latest)** — Single EXE, no installation needed. Just double-click and run.

## Features

### Wallet Generation
- Unlimited batch generation via Web Worker (non-blocking)
- HD Wallet (BIP-39 mnemonic + BIP-44 derivation), 12/24 words
- Vanity address generation (custom prefix/suffix)
- Fun mnemonic mode (prioritizes interesting BIP-39 words)
- Enhanced randomness (multi-source entropy mixing)

### Secure Shard Storage
- Private key split into 3 parts (22+21+21 hex chars)
- Address split into 3 parts (14+13+13 hex chars)
- Mnemonic split into 3 parts
- Auto-packaged export (N wallets per package, 3 CSVs + zip)
- AES-GCM encrypted export/import (SubtleCrypto)
- Any single shard leak cannot reconstruct the full key

### Batch Operations
- **Batch Collect** (many → one): auto-deduct gas, nonce management
- **Batch Distribute** (one → many): fixed or custom amounts
- **Inter-wallet Random Transfer**: simulate on-chain activity with random amounts & delays
- **Chain Transfer**: A → B → C → ... → A (ring)
- **Equal Distribute**: selected wallet splits evenly to others
- **Cross-network Task Queue**: execute across multiple chains sequentially
- ERC-20 token balance query + batch transfer
- Gas estimation + real-time transaction tracking

### Management
- Wallet naming/aliases with search
- Wallet tags & grouping (airdrop, market-making, hot wallet, etc.)
- Address QR code + one-click copy
- Balance snapshot history comparison
- Export address list only (no private keys, for sharing airdrop lists)
- Operation log export

### Multi-chain Support
Ethereum / BSC / Polygon / Arbitrum / Optimism / Base / Avalanche / Custom RPC

### Desktop Experience
- Windows Mica/Acrylic glassmorphism background
- Custom titlebar with neon glow border
- Splash animation (particles + dual spinning rings)
- System tray (right-click: show/hide, balance widget, quit)
- Floating balance widget (always-on-top transparent mini window)
- Dark/Light theme auto-follows system
- GPU-accelerated 60fps animations
- Responsive container-query layout

### Security
- Pure frontend — private keys never leave local machine
- Zero CDN dependency — JS libraries embedded
- innerHTML XSS protection (escapeHtml)
- Shard merge integrity validation
- Offline detection + offline-capable

## Build from Source

Requirements: Rust 1.94+, Visual Studio Build Tools (MSVC)

```bash
git clone https://github.com/shuaige121/web3-wallet-manager.git
cd web3-wallet-manager

cargo install tauri-cli

cd src-tauri
cargo tauri build
```

Output: `src-tauri/target/release/wallet-manager.exe`

## Tech Stack

- **Tauri v2** — Rust native shell, WebView2 rendering
- **ethers.js v6** — Wallet generation, signing, transactions
- **JSZip** — Package zip bundling
- **window-vibrancy** — Windows Mica/Acrylic effects
- **SubtleCrypto** — AES-GCM encryption

## License

[MIT](LICENSE)
