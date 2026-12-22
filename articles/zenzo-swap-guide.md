![ZENZO swap guide](assets/zenzo-guide-article-banner.png)

# How the ZENZO In-Wallet Swap Works

Swap ZNZ for BTC or USDT inside ZENZO Core, from the first quote to the confirmed coin.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The swap lives in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> under the Swap tab.

ZENZO Core includes a swap that connects your wallet to a third-party swap provider. You choose a pair, the wallet shows a quote, you send the input to the provider address, and the provider sends the output back to your wallet address. No exchange account is needed, and the Swap history records each step.

<!-- ARTICLE-BODY-BEGIN -->

## Pairs and limits in the Swap tab
The Swap tab shows the pairs the provider offers and the last update time. ZNZ swaps against BTC and USDT, in both directions. Each quote shows the rate, the network fee, the provider fee and the limits for the pair. The Swap tab arrives with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

Read the limits before you start: a swap below the minimum or above the maximum will not be accepted. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-fees-limits.md">ZENZO swap fees and limits guide</a> explains how the fees are built and where the limits come from.

## Walk through a swap step by step
1. Open the Swap tab and pick the pair and the amount.
2. Read the quote: rate, fees, estimated time and limits.
3. Enter a refund address, which must be an address you own for the input coin.
4. Confirm and send the exact input amount to the provider address the wallet shows.
5. Wait for the provider to confirm the deposit and send the output to your wallet.

The wallet tracks the swap through its states: quoted, sent, confirming, completed. The Swap history keeps the provider reference, the rate and the fees for each one.

## What a swap asks of you
A swap does not create an account, and the provider does not hold your coins: you send from your own wallet and receive to your own address. The provider still applies its own checks and region rules, which it states before you confirm.

The swap route differs from an exchange purchase. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md">where to buy ZENZO guide</a> compares an exchange account with the in-wallet swap so you can choose.

## When a swap does not complete
A swap can stop if the input arrives late, below the minimum or with the wrong amount. The Swap history shows the refund address you entered, and the provider returns the input there when a swap fails.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md">ZENZO swap failed fixes</a> list the states and the step to take in each one. Keep the refund address in your own wallet so a refund reaches you.

## ZENZO swap FAQ
### Which coins can I swap inside ZENZO Core?
ZNZ against BTC and USDT, in both directions, as listed in the Swap tab.

### Does a swap need identity verification?
No wallet account is created for a swap. The provider applies its own rules, and the region limits appear before you confirm.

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
- [ZENZO swap fees and limits guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-fees-limits.md)
- [ZENZO swap failed fixes](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md)
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
