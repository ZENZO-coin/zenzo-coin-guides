![ZENZO help and support guide](assets/zenzo-guide-article-banner.png)

# ZENZO Support: Official Help Channels and What to Send

Find the right help for a wallet problem, send the details an expert needs and spot fake support.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Version facts come from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> page.

Support works best in two steps: try the documented fixes first, then send a report with the details that make the problem reproducible. This page lists the official channels, what to include and what no legitimate helper asks for.

<!-- ARTICLE-BODY-BEGIN -->

## Start with the documented fixes
Most wallet problems have a known fix. A wallet that does not sync follows the peer checks and bootstrap resync; staking and masternodes have their own checklists. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> are the fastest first stop for a stuck wallet.

Write down what you tried and what happened. Those lines become the useful part of any report. First check that you run the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> and note its version number.

## Official ZENZO channels
- GitHub issues on the ZENZO-coin repositories: the right place for bugs and feature requests.
- Release notes on the ZENZO Core release page: the right place to confirm a version and its changes.
- The links shown inside ZENZO Core under Help: the verified list of official pages.

Before you write, confirm that the account or page is the official one. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md">ZENZO legit check</a> shows how to verify each link back to the repository.

## Write a report an expert can act on
Include the wallet version, the operating system, the steps that show the problem and what you expected to happen. For a transaction, add the transaction id and the number of confirmations. Attach the last lines of debug.log from the data folder if the wallet stopped syncing.

Never include recovery words, private keys, wallet.dat or a screenshot that shows them. Remove your addresses if you prefer to keep them private.

## Stay safe from fake support
A fake support account will message you first, ask for your recovery words or offer a remote session. Real support never does either. Recovery words typed into a website or a chat hand over your coins.

Report a lookalike site or account through the official GitHub channels and the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">fake ZENZO wallet site check</a>.

For a stuck swap, collect the provider reference and the input transaction id before you write; the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md">ZENZO swap failed fixes</a> explain each swap state.

The ZENZO network status page covers the current state of the chain and the ecosystem tools.

## ZENZO support FAQ
### Where do I report a ZENZO wallet bug?
Open an issue on the ZENZO-coin GitHub repositories with the version, platform, steps and details listed above.

### Does ZENZO support ask for my recovery phrase?
No. No member of the team or any official channel asks for recovery words or private keys. Treat any such request as a scam.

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
- [ZENZO wallet not syncing fixes](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md)
- [Fake ZENZO wallet site check](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md)
- [Is ZENZO legit?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md)
- [ZENZO swap failed fixes](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-failed-fix.md)
- [ZENZO network status page](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
