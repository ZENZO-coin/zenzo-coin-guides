![ZENZO Core wallet explainer](assets/zenzo-guide-article-banner.png)

# ZENZO Core Wallet Explained: Tabs, Tools and Features

Take a tour of ZENZO Core: Home, Staking, Masternodes, Swap and Repair in one map.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Install the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> and follow this tour inside the app.

ZENZO Core is the desktop wallet for ZENZO. One window holds your coins, stakes them, manages masternodes, swaps ZNZ to BTC or USDT and repairs the chain data when needed. This guide walks through the tabs and the tools in the current release, and points to the detailed guide for each task.

<!-- ARTICLE-BODY-BEGIN -->

## The Home tab and the status bar
The Home tab lists your balance and every transaction once per transaction id, grouped by time. The status bar along the bottom shows the block height, the chain tip time, the connected peers and a chain state indicator that warns when the wallet falls behind. Both come with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

Click the chain state to see what the warning means. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> tell you what to do when the height stops moving.

## Staking, Masternodes and Swap tabs
The Staking tab shows staking status, eligible balance, coin age against the 3-hour minimum, maturity against 50 blocks and the expected reward timing. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains how rewards work and how to read the panel.

The Masternodes tab checks your node's collateral, confirmations, config entries, wallet lock and network visibility, and the wizard writes masternode.conf for you. The masternode setup guide covers a full node setup.

The Swap tab quotes ZNZ against BTC and USDT, tracks each swap through its states and keeps a history with rates, fees and refund addresses. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> walks through a swap from quote to confirmed coin.

## Repair, Network and Settings
The Repair menu rebuilds the wallet when things go wrong: Resync checks the existing chain data, and Resync from bootstrap replaces it with the current bootstrap after a SHA-256 match. The Network panel under Settings lists peers and your addnode list and resets peers.dat when connections stall.

Settings > Security holds the password, the seed protection and the guided backup check. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows the backup check in full.

## HD wallets and cold staking in ZENZO Core
HD wallets became the default in version 1.3.0, so a recovery phrase restores every address. Version 2.0 added cold staking, and the current release supports cold staking for HD wallets. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md">HD wallet and cold staking explainer</a> shows how the spending side and the staking side stay separate.



## ZENZO Core FAQ
### What is the latest ZENZO Core version?
Release v2.1.1 is the current version, with the in-wallet tools described on this page.

### Does ZENZO Core need a powerful computer?
No. The wallet runs well on a normal desktop with a 64-bit system and a steady connection.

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
- [ZENZO wallet download guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md)
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [ZENZO masternode setup guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-setup-guide.md)
- [ZENZO swap guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md)
- [HD wallet and cold staking explainer](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
