![ZENZO blockchain explainer](assets/zenzo-guide-article-banner.png)

# ZENZO Blockchain Explained: Blocks, Xevan and Finality

How the ZENZO chain produces a block each minute and who verifies it.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The chain data sits inside the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

The ZENZO blockchain is a public ledger of every ZNZ transaction. Blocks arrive about once a minute, each block is checked by the rule that it follows the previous one, and block production runs on proof of stake rather than proof of work. This guide covers the chain, the Xevan algorithm name and the order of confirmations.

<!-- ARTICLE-BODY-BEGIN -->

## Blocks and the 1-minute block time
A block is a bundle of transactions plus a header that links to the block before it. ZENZO targets a block every 1 minute, so a payment usually lands in the next block and gets more secure with each block after it. The wallet that reads the chain is the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

Each block pays a reward: 35% to stakers, 65% to masternodes. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains how a wallet earns the staking share.

## Proof of stake and the Xevan algorithm
ZENZO uses proof of stake: the right to produce a block comes from eligible coins in a wallet, not from computing power. The network hashes blocks with Xevan, the same algorithm family known from other coins, which keeps the chain deterministic and cheap to verify.

Stakers coin age counts toward eligibility; coins need 3 hours minimum age and 50 confirmations before taking part. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-purpose.md">ZENZO masternode purpose explainer</a> covers the other side, the 65% share earned by masternodes.

## Confirmations and finality
A new transaction sits in the mempool for seconds and then a block includes it. One confirmation means one block after the transaction block. More blocks make a reversal more expensive, and exchanges set their own confirmation requirement before crediting a deposit.

A wallet shows the confirmation count next to each transaction on the Home tab. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> help when a wallet cannot reach the chain tip to show confirmations.

## Total supply and which part of the chain you use
ZENZO has a total supply cap of 83,000,000 ZNZ and a premine of 16,800,000 ZNZ. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-tokenomics-supply.md">ZENZO tokenomics and supply guide</a> gives the full numbers, and the guide to what ZENZO is puts the coin in context.

The chain is public: a block explorer shows the same blocks your wallet downloads. If your wallet stops at a different height, the fix is the bootstrap resync.

## ZENZO blockchain FAQ
### How fast is one ZENZO block?
About 1 minute. Network conditions can vary slightly.

### How many confirmations should I wait for?
One confirmation proves that the transaction entered the chain. For large amounts, wait for several blocks or for the confirmation count your exchange requires.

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
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [ZENZO masternode purpose explainer](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-purpose.md)
- [ZENZO tokenomics and supply guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-tokenomics-supply.md)
- [What is ZENZO?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
