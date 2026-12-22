![ZENZO vs PIVX comparison](assets/zenzo-guide-article-banner.png)

# ZENZO vs PIVX: Shared Wallet Design, Separate Networks

See what ZENZO shares with PIVX and where the two coins go their own way.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Compare the wallets from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO and PIVX belong to the same design family: both are proof-of-stake coins with masternodes, instant and private transactions, and a desktop core wallet built from the same codebase. They are not the same network. Each has its own chain, its own coin and its own supply. This guide marks the line between shared design and separate project.

<!-- ARTICLE-BODY-BEGIN -->

## What ZENZO and PIVX share
Both networks are proof of stake with a masternode layer. Coin holders can stake from a wallet, and operators can lock collateral to run a masternode that earns a share of block rewards. Both wallets support instant and private transactions, and both evolve from the same core wallet code. The ZENZO build ships from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> page.

Because the code family is shared, the words look familiar: masternode.conf, collateral, cold staking, HD wallets. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a> describes the coin on its own terms.

## How ZENZO differs from PIVX
ZENZO runs its own blockchain with these settings:

- Coin: ZNZ, with a maximum supply of 83,000,000 ZNZ and a 16,800,000 ZNZ premine.
- Block time: 1 minute.
- Hashing: Xevan.
- Reward split: 35% to stakers, 65% to masternodes.
- Masternode collateral: 15,000 ZNZ.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md">ZENZO blockchain explainer</a> shows how proof of stake and Xevan work together to produce a block each minute.

## What the ZENZO wallet adds
ZENZO Core carries tools beyond the shared base: an in-wallet swap from ZNZ to BTC and USDT, a chain state indicator in the status bar, a Repair menu with bootstrap resync, a peer panel and a staking dashboard with an eligibility timer.

Version 2.0, named Kiyori, added the current interface, cold staking and masternode voting. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md">ZENZO wallet download guide</a> covers the install files for Windows, macOS and Linux.

## Staking on each network
Staking works the same way in both families: keep coins in a synced wallet and the wallet takes part in block production. ZENZO applies a 3-hour minimum coin age and 50-block maturity to new coins. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> shows how to read the Staking tab and when rewards start.

A coin belongs to one chain. ZNZ cannot be staked on a PIVX wallet and PIVX cannot be staked on ZENZO Core.

## ZENZO vs PIVX FAQ
### Is ZENZO a fork of PIVX?
ZENZO Core is built on the same core wallet codebase family as PIVX. ZENZO is its own project with its own chain, supply and features.

### Can I use PIVX guides for ZENZO?
The wallet basics transfer, but the numbers do not: collateral, supply, block time and reward split belong to ZENZO. Use ZENZO guides for those.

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
- [What is ZENZO?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md)
- [ZENZO blockchain explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md)
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
