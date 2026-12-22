![ZENZO tokenomics and supply guide](assets/zenzo-guide-article-banner.png)

# ZENZO Tokenomics: Supply, Premine and Block Rewards

See the 83 million ZNZ cap, the 16.8 million premine and where each new block reward goes.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The reward split shows live in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO has a fixed supply cap and a simple reward model. Total supply cannot pass 83,000,000 ZNZ. The first coins, 16,800,000 ZNZ, were created in the premine at launch. New coins come only from block rewards, and every block reward divides 35% to stakers and 65% to masternodes.

<!-- ARTICLE-BODY-BEGIN -->

## Total supply and the premine
| Item | Amount |
| --- | --- |
| Maximum supply | 83,000,000 ZNZ |
| Premine at launch | 16,800,000 ZNZ |
| Block time | 1 minute |
| Staking share of block reward | 35% |
| Masternode share of block reward | 65% |
| Masternode collateral | 15,000 ZNZ |

The premine paid for the launch of the network and its early development. The remaining coins enter circulation block by block as rewards.

## Where block rewards go
Each new block pays a reward that splits between the two groups that secure the chain. Stakers take 35%, paid to the wallet that produces the block. Masternodes take 65%, shared across the enabled nodes.

The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains how a wallet earns the staking side.

The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md">ZENZO masternode collateral explainer</a> covers the 15,000 ZNZ lock on the masternode side.

## How the supply reaches its cap
Rewards leave the block schedule until the cap. Because the cap is fixed, ZENZO has no endless emission and no inflation beyond the published schedule. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a> puts the coin, the wallet and the chain in one place.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md">ZENZO blockchain explainer</a> shows how a block is produced and how the reward is assigned.

## Check the numbers yourself
The wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> shows current supply figures as coins move, and each block on the chain records its reward and the split. When a figure matters to a decision, read it from the chain rather than from a table that may be months old.

Nothing here is investment advice or a price view; the numbers describe the supply schedule only.

## ZENZO tokenomics FAQ
### How many ZNZ exist in total?
The maximum supply is 83,000,000 ZNZ. Circulating supply grows by block rewards until it reaches the cap.

### What was the ZENZO premine?
16,800,000 ZNZ, created at launch before block rewards began.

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
- [ZENZO masternode collateral explainer](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-masternode-collateral.md)
- [ZENZO blockchain explainer](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-blockchain-explained.md)
- [What is ZENZO?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
