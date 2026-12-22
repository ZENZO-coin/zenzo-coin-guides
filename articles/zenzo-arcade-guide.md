![ZENZO Arcade guide](assets/zenzo-guide-article-banner.png)

# ZENZO Arcade Guide: The Marketplace in the ZENZO Ecosystem

Learn what ZENZO Arcade is, how it connects to your wallet and where it sits beside Forge and the SDK.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Pay for Arcade items from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO Arcade is the marketplace side of the ZENZO ecosystem. It is one of three tools that sit around the ZENZO Core wallet: Arcade for the marketplace, Forge for the mesh network and game client, and the SDK for developers who build on the same pieces. This guide explains where Arcade fits and how a wallet connects to it.

<!-- ARTICLE-BODY-BEGIN -->

## What ZENZO Arcade is
ZENZO Arcade is the marketplace where items and assets in the ZENZO ecosystem change hands. The coin behind it is ZNZ, the same coin that stakes and secures the chain, so a purchase and a staking reward use the same wallet and the same balance.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a> gives the coin and network background for anyone new to the ecosystem.

## How Arcade uses your ZENZO wallet
Get the wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">official ZENZO Core release page</a>. Your ZENZO Core wallet holds the ZNZ that pays for an item, and the address you give the marketplace is a normal receiving address from that wallet. Keep the keys in ZENZO Core and the recovery words on paper, offline.

Never type recovery words or private keys into a marketplace, a game client or any page linked from them. A legitimate purchase needs an address, not your keys or your phrase.

## Arcade, Forge and the SDK together
ZENZO Forge is the mesh network and game client, built as a desktop app that can use ZENZO Core for crafting and transfers. The ZENZO SDK is the JavaScript library that builds the transactions and signatures behind apps in this family.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md">ZENZO Forge guide</a> covers the app and the mesh network, and the ZENZO SDK guide covers the library behind it.

## Check what is live today
Ecosystem tools run on their own release cycles. The code for each sits on the ZENZO-coin GitHub account, and the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md">ZENZO network status page</a> shows where to read the current state of the chain, the wallet and the tools.

## ZENZO Arcade FAQ
### Is ZENZO Arcade the same as ZENZO Core?
No. ZENZO Core is the desktop wallet. ZENZO Arcade is the marketplace in the ecosystem, and the wallet pays for items.

### Do I need a separate account for Arcade?
You need a wallet address that holds ZNZ. Your wallet keys stay in ZENZO Core; the marketplace never needs them.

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
- [ZENZO Forge guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md)
- [ZENZO SDK developer guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-sdk-developer-guide.md)
- [ZENZO network status page](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md)
- [What is ZENZO?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
