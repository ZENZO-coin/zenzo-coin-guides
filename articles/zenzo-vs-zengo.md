![ZENZO vs ZenGo comparison](assets/zenzo-guide-article-banner.png)

# ZENZO vs ZenGo: Two Similar Names, Two Different Products

Tell the ZENZO coin and wallet apart from ZenGo and avoid lookalike downloads.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


The real ZENZO wallet lives on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO and ZenGo sound alike and share five letters, but they are separate products. ZENZO is a proof-of-stake cryptocurrency with its own chain and the ZENZO Core desktop wallet. ZenGo is a separate wallet app from a different company. Searches mix the two names, and lookalike sites exploit that confusion.

<!-- ARTICLE-BODY-BEGIN -->

## What ZENZO is
ZENZO is a coin and its own blockchain. The ticker is ZNZ, the network runs on proof of stake with masternodes, and the desktop wallet is ZENZO Core, published on GitHub under the ZENZO-coin account. Every release file sits on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">official ZENZO Core release page</a>.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a> covers the coin, the wallet and the staking rules in plain words.

## What ZenGo is
ZenGo is a separate wallet product from a different company with a similar name. It is not connected to ZENZO, does not hold ZNZ and does not publish the ZENZO Core wallet. An app called ZenGo will not manage your ZNZ, and ZENZO Core will not manage ZenGo accounts.

If a search result or an app store listing mixes the names, check the publisher. The real ZENZO wallet comes from the ZENZO-coin GitHub account, not from an app store listing that mentions ZenGo.

## How to avoid lookalike sites and files
- Type the GitHub address or follow the official links; do not click an advertisement.
- Check the file name: `zenzo-core-wallet-v2.1.1-windows.exe` for Windows, the .dmg for macOS and the .zip for Linux.
- Compare the SHA-256 value with the checksum on the release page before you open the file.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">guide to spotting fake ZENZO wallet sites</a> explains each check and the warning signs that go with it.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md">ZENZO legit check</a> covers the official links and how to verify them.

## Program and account names differ by product
Names such as ZENZO Core, ZENZO Forge and znz-js belong to the ZENZO ecosystem on GitHub. An app from ZenGo uses its own names, accounts and recovery design. When you read a guide, check the program name in the screenshots and the wallet title before you follow it.

## ZENZO vs ZenGo FAQ
### Are ZENZO and ZenGo the same company?
No. ZENZO is a cryptocurrency and desktop wallet published by ZENZO-coin. ZenGo is a separate wallet product from a different company.

### Can I hold ZNZ in ZenGo?
ZNZ lives on the ZENZO chain and the official desktop wallet for it is ZENZO Core. Use ZENZO Core to hold and stake ZNZ.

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
- [Guide to spotting fake ZENZO wallet sites](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md)
- [Is ZENZO legit?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
