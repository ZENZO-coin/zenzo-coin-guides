![ZENZO exchanges and listings guide](assets/zenzo-guide-article-banner.png)

# ZENZO Exchanges and Listings: How to Check a Market

Verify where ZNZ trades today, compare an exchange with the in-wallet swap and move coins to your own wallet.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Between trades, hold ZNZ in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

A ZENZO listing is a market for ZNZ on an exchange or a swap service. Lists change: an exchange adds a pair, pauses deposits or changes verification rules. The safe approach is to read the current list from a live source, verify a listing before you send coins and keep long-term holdings in your own wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Where to check current ZENZO listings
Three places give a current view: the live market lists on the market data sites, the official ZENZO channels, and the Swap tab inside ZENZO Core for the swap pairs.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md">ZENZO network status page</a> explains how to read the project side. A listing that does not appear on any of the three deserves a check before you trust it.

## Verify a listing before you send coins
On a real exchange, ZNZ has a market page with a live order book, a deposit address and a withdrawal page. Check that the exchange accepts deposits for the ZNZ network and read the withdrawal rules first.

A site that offers ZNZ at a fixed price, asks you to send coins to a personal wallet or promises a bonus for depositing is not an exchange. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md">ZENZO legit check</a> lists the tests that separate a real project page from a copy.

## Compare an exchange with the in-wallet swap
An exchange asks for an account, identity verification and often a deposit fee. The in-wallet swap needs no exchange account: you send BTC or USDT to the provider address and receive ZNZ in your own wallet.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> walks through the swap tabs and states, and the buying guide compares both routes side by side, including card purchases and their extra cost.

## Move holdings into ZENZO Core
Copy a receiving address from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>, withdraw the ZNZ to it and wait for the confirmations. Open the Home tab after sync and confirm the balance. From there the coins can stake, or fund a masternode.

Keep the recovery words on paper and offline. If the wallet reports a sync problem after the deposit, the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> list the steps; the coins arrive once the wallet reaches the chain height.

## ZENZO listings FAQ
### Which exchanges list ZENZO?
Listings change, so read the live list from the market data sites and the official ZENZO channels on the day you trade.

### Is the exchange price the same as the wallet swap price?
No. Each market sets its own price and fees. Compare the final amount you receive before you choose.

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
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [ZENZO swap guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md)
- [ZENZO network status page](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md)
- [Is ZENZO legit?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
