![What is ZENZO](assets/zenzo-guide-article-banner.png)

# What Is ZENZO (ZNZ)? Coin, Wallet and Staking Basics

Learn what the ZENZO coin does, how the wallet works and where ZNZ fits in its own chain.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Download the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> to try everything in this guide.

ZENZO is a proof-of-stake cryptocurrency with its own blockchain, its own coin (ticker ZNZ) and a desktop wallet called ZENZO Core. Holders stake coins from the wallet, operators run masternodes with a 15,000 ZNZ collateral, and the wallet includes an in-wallet swap to BTC and USDT. This guide gives the short version of each piece and links to the full guide.

<!-- ARTICLE-BODY-BEGIN -->

## ZENZO in one paragraph
ZENZO (ZNZ) is a peer-to-peer digital currency secured by proof of stake. Miners do not compete for blocks; coin holders do, by staking from a wallet that stays online. The network uses the Xevan hashing algorithm and targets 1-minute blocks. Total supply is capped at 83,000,000 ZNZ, of which 16,800,000 ZNZ was created in the premine.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-tokenomics-supply.md">ZENZO tokenomics and supply guide</a> breaks down the cap, the premine and the block reward split.

The desktop wallet for the coin is on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">official ZENZO Core release page</a>.

## The ZENZO wallet holds your keys
ZENZO Core is the official desktop wallet for Windows, macOS and Linux. It holds your keys, stores ZNZ, stakes coins, manages masternodes and runs the in-wallet swap. HD wallets have been the default since version 1.3.0, so a recovery phrase restores the whole wallet.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md">ZENZO Core wallet explainer</a> describes each tab and what it does. The coin itself runs on its own blockchain, secured by stakers and masternodes.

## Staking, masternodes and transactions
Staking is the easy way to take part: keep coins in a synced wallet and the wallet stakes them after the 3-hour minimum age. A masternode needs 15,000 ZNZ and a server, and it earns the 65% masternode share of block rewards. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-purpose.md">ZENZO masternode purpose explainer</a> covers the node path and the reward split that pays for it.

ZENZO transactions are fast and low cost, with 1-minute blocks. The wallet also performs instant, private transactions through the masternode network, the same design family used by PIVX.

## Where ZNZ is available
ZNZ trades on exchanges and can be swapped inside the wallet for BTC and USDT. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md">where to buy ZENZO guide</a> shows how to check the live market list and how to choose between an exchange purchase and the in-wallet swap.

Nothing in this guide is investment advice. Check current figures and make your own decision.

## ZENZO basics FAQ
### What is the ZENZO ticker?
The ticker is ZNZ.

### Does ZENZO have its own blockchain?
Yes. ZENZO runs its own proof-of-stake chain, secured by stakers and masternodes.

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
- [ZENZO tokenomics and supply guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-tokenomics-supply.md)
- [ZENZO Core wallet explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md)
- [ZENZO blockchain explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md)
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
