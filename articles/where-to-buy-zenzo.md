![Where to buy ZENZO](assets/zenzo-guide-article-banner.png)

# Where to Buy ZENZO (ZNZ): Exchanges and In-Wallet Swap

Compare the two ways to get ZNZ, check a market before you buy and move coins to your own wallet.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Keep the coins you buy in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> on your own computer.

You can get ZNZ in two ways: buy it on an exchange that lists ZNZ, or swap BTC or USDT for ZNZ inside ZENZO Core. The exchange route uses an account and a trading pair; the swap route uses the wallet and a swap provider. Check which markets are live right now before you decide.

<!-- ARTICLE-BODY-BEGIN -->

## Check the current ZENZO markets first
Exchange listings change. Before you sign up anywhere, check the live lists maintained by the market data sites and the official ZENZO channels; the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-exchanges-listings.md">ZENZO exchanges and listings guide</a> shows where the lists sit and how to read them.

A search result that promises ZNZ at a fixed discount, or a "presale" site, is not an exchange. Treat it with the checks in the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md">ZENZO legit check</a>.

## Buy ZNZ on an exchange
On an exchange that lists ZNZ, create an account, complete the exchange's own verification, and deposit the currency you want to trade from. Buy ZNZ against BTC or USDT, then withdraw the coins to your own ZNZ address.

Exchanges hold the coins for you until you withdraw. Keep only what you plan to trade on the exchange and move the rest to the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> wallet. Buying on an exchange usually asks for identity documents; the rules depend on the exchange and your country.

## Swap from the wallet without an exchange account
The in-wallet swap turns BTC or USDT into ZNZ for a normal wallet address. No exchange account is needed. Open the Swap tab, choose the pair, read the quote, and send the input to the address the provider gives you.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> walks through a swap from quote to confirmed coin. The swap asks for less personal data than an exchange account; region limits still apply and the provider states them before you confirm.

## Send what you buy into your own wallet
Copy a receiving address from ZENZO Core and withdraw the coins to it. Wait for the confirmations, then check the Home tab: the balance appears after the wallet syncs.

If the coins need staking, the <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains the 3-hour minimum age and the 50-block maturity. For a masternode, send exactly 15,000 ZNZ in one transaction.

## ZENZO buying FAQ
### Can I buy ZNZ with a debit or credit card?
Card purchases depend on the exchange or provider and your country. Card routes usually cost more than a bank transfer or a crypto deposit, so compare the total cost before you pay.

### Where should I store ZNZ after buying?
In ZENZO Core on your own computer, with the recovery words backed up on paper. Exchanges are for trading, not for holding.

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
- [ZENZO exchanges and listings guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-exchanges-listings.md)
- [ZENZO swap guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md)
- [Is ZENZO legit?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md)
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
