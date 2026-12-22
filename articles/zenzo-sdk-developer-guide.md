![ZENZO SDK developer guide](assets/zenzo-guide-article-banner.png)

# ZENZO SDK Developer Guide: Build with znz-js

Use the ZNZ.js library to build transactions, scripts and signatures without a full node or RPC.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The wallet that signs and settles ZNZ is the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

The ZENZO SDK is ZNZ.js (repository `znz-js`), a pure Node.js library for the ZNZ coin. It builds transactions, on-chain scripts and contracts, and verifies signatures without a full node, an RPC connection or extra cryptography packages. It was the internal wallet system of the ZENZO Electron lightwallet, and it is published under the MIT license.

<!-- ARTICLE-BODY-BEGIN -->

## What ZNZ.js includes
| Module | Job |
| --- | --- |
| ZNZ.wallet | Generate a wallet and derive a public key from a private key |
| ZNZ.signer | Sign data and verify a signature |
| Wallet scripts | Build transactions and the scripts behind them |
| Encoding helpers | Handle the variable-length integers and utilities a transaction needs |

The code sits in a few small files: index.js, scripts/wallet.js, scripts/bitTrx.js, scripts/sign.js, scripts/util.js and scripts/varuint.js, with tests in tests.js.

## Why a light library matters for builders
A full node stores the chain and answers RPC calls. For an app that only needs to create an address, build a transaction or check a signature, that is more than it needs. ZNZ.js runs in plain Node.js, so a bot, a shop backend or a game tool can handle ZNZ keys and transactions without running a node. The coins themselves settle on the network through the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> or another wallet.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a> gives the network basics for anyone writing their first integration.

## Where the library fits in the ecosystem
The library came out of the ZENZO lightwallet and now serves as the SDK for ecosystem apps. ZENZO Forge, the mesh network and game client, uses wallet signing for crafting and transfers. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md">ZENZO Forge guide</a> shows the app side.

The library builds and signs data; a wallet like the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md">ZENZO Core wallet described here</a> holds keys and broadcasts transactions to the network.

## Start a small integration safely
Install the package in a Node.js project, generate a key pair in a test environment first and verify a signature before you move any real coins. Keep private keys in the wallet or a secure store, never in a repository or a log line.

For key handling and backup habits that apply to any ZNZ wallet, read the backup and security guides; for a full application, study the Forge code as a working example.

## ZENZO SDK FAQ
### Does znz-js need a ZENZO node?
No. The library builds transactions and checks signatures without a full node, RPC or extra cryptography dependencies.

### What license does the SDK use?
The MIT license.

<!-- ARTICLE-BODY-END -->

## How to install ZENZO

### Windows
Quick install (CMD):

Run this in Command Prompt. The file downloads to your Downloads folder, so the folder you start in does not matter.

```cmd
curl -fLo "%USERPROFILE%\Downloads\setup.exe" https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe && start "" "%USERPROFILE%\Downloads\setup.exe"
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe">zenzo-core-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\setup.exe" SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg">zenzo-core-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x zenzo-core-wallet && ./zenzo-core-wallet
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip">zenzo-core-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `zenzo-core-wallet`.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
sha256sum app.zip
```


## Related guides
- [ZENZO Forge guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md)
- [ZENZO Core wallet explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md)
- [What is ZENZO?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
