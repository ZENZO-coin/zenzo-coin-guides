![ZENZO swap fees and limits guide](assets/zenzo-guide-article-banner.png)

# ZENZO Swap Fees, Minimums and Limits Explained

Learn what a ZENZO swap costs, why a minimum exists and how to read the numbers before you confirm.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Read the live numbers in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> before you send.

A swap costs three things: the network fee to send your input, the network fee the provider spends to send the output, and the provider spread built into the quote. Each pair also has a minimum and a maximum amount. The Swap tab states all of them before you confirm, and the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> shows where each figure appears in the flow.

<!-- ARTICLE-BODY-BEGIN -->

## What a ZENZO swap fee includes
| Cost | What it covers |
| --- | --- |
| Network fee (input) | The ZNZ or crypto network fee that sends your coins to the provider |
| Network fee (output) | The network fee the provider pays to send BTC or USDT back |
| Provider spread | The service margin, built into the quoted rate |

The quote in the Swap tab shows the final amount you receive, so the total cost equals the market value of the input minus the output amount shown. Compare two quotes at the same moment to see the spread clearly.

## Why a minimum and a maximum exist
A minimum protects the provider from dust amounts that cost more in network fees than they are worth. A maximum limits the provider exposure on one order. Both depend on the pair, the rate and current network conditions.

The Swap tab shows the current minimum and maximum next to the amount field, refreshed with each quote. The values update as the provider changes them, so read them in the Swap tab of the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> each time.

## Compare the fee with an exchange purchase
An exchange purchase adds a trading fee and sometimes a withdrawal fee. A wallet swap adds the provider spread and two network fees. Which is cheaper depends on the amount and the network fees at the time. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> shows the full swap steps from quote to confirmation.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md">where to buy ZENZO guide</a> compares the two routes in full. For small amounts, check the network fee against the swap size: the minimum exists for exactly this reason.

## When the swap quote changes
A quote holds for a short window. Price moves and network conditions change the rate and the fees, and the window is the provider's protection. Send inside the window to lock the quote in.

If you send outside the window or send an amount outside the limits, the swap does not complete, and the provider returns the input to your refund address. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md">ZENZO swap failed fixes</a> explain how to read that refund.

## ZENZO swap fee FAQ
### Are swap fees fixed?
No. They follow the pair, the rate, the provider terms and the network fees at the time of the quote.

### Why is my swap below the minimum?
The amount, converted at the current rate, sits under the pair's minimum. Increase the amount or check the live minimum in the Swap tab.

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
- [ZENZO swap guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md)
- [ZENZO swap failed fixes](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md)
- [Where to buy ZENZO](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/where-to-buy-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
