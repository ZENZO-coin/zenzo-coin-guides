![ZENZO network status page](assets/zenzo-guide-article-banner.png)

# ZENZO Network Status: Chain, Wallet and Ecosystem Today

Read the live chain state, confirm what is running and see the state of the ecosystem tools.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> shows the live status in its status bar.

Status questions have two parts: the chain itself and the software around it. The chain runs block after block and the status bar in your wallet is the fastest read. The project side includes the current wallet release, the in-wallet tools and the ecosystem apps. This page shows where each figure comes from, so you can read the current state yourself.

<!-- ARTICLE-BODY-BEGIN -->

## Check the chain status in your wallet
The status bar shows the block height, the chain tip time, the connected peers and a chain state indicator. A tip time a few seconds old with a green state means the chain is producing blocks and your wallet follows it.

If the state turns amber or red, your wallet is behind or on the wrong chain. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> cover a wallet that stops moving.

## Wallet and release status
The current wallet release is v2.1.1, published in December 2026 for Windows, macOS and Linux. It carries the interface introduced with version 2.0, cold staking, masternode voting, the in-wallet swap and the repair tools. The files, the checksums and the release date sit on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">official ZENZO Core release page</a>.

When a new version appears on the release page, the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-update.md">ZENZO Core update guide</a> shows the update order. Updates install over the old version and keep your keys and settings.

## Ecosystem tools and where they stand
The ecosystem brings three tools alongside the wallet: ZENZO Arcade as the marketplace, ZENZO Forge as the mesh network and game client, and the ZENZO SDK as the developer library. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-arcade-guide.md">ZENZO Arcade guide</a> covers the marketplace side.

Each tool publishes its code on the ZENZO-coin GitHub account, which is the first place to look for a version number or a release date. The Forge and SDK guides in this series cover the other two tools.

## Market access and where to check it
Trading follows the listings, and listings change. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md">where to buy ZENZO guide</a> shows how to check the live markets, and the exchanges and listings guide explains how to verify a listing before you trust it.

This page records no price and makes no forecast; prices come from the market you trade on.

## ZENZO network status FAQ
### Is the ZENZO network online?
Read the chain tip time in the status bar of your wallet: a current tip time with connected peers means the chain is producing blocks.

### Where is the current ZENZO version listed?
On the ZENZO Core release page on GitHub, with the files, checksums and release date.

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
- [ZENZO wallet not syncing fixes](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md)
- [ZENZO Arcade guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-arcade-guide.md)
- [ZENZO Forge guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md)
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
