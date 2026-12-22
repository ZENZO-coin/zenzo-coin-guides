![ZENZO swap failed fixes](assets/zenzo-guide-article-banner.png)

# ZENZO Swap Stuck or Failed: What the States Mean

Read the swap status, find out what went wrong and get your coins back through the refund address.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Swap history ships in the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

A ZENZO swap runs in steps between your wallet and a third-party provider. The Swap history shows which step finished and which one stopped: quoted, sent, confirming, completed, refunded. Most worries end in one of three states, and each has a clear next step.

<!-- ARTICLE-BODY-BEGIN -->

## Read the swap status first
Open the Swap tab and select the swap under history. Each entry shows the pair, the amounts, the provider reference, the rate, the fees and the refund address. The Swap tab and its history come with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

- Quoted: the provider gave a rate and you have not sent yet.
- Sent: your input left the wallet and is on its way.
- Confirming: the provider sees the deposit and waits for the confirmations it needs.
- Completed: the output arrived at your wallet address.
- Refunded: the swap did not finish and the provider returned the input.

A swap that sits in Sent for a long time usually means the deposit transaction is still unconfirmed.

## The swap is stuck in Confirming
The provider waits for a set number of confirmations before it releases the output. ZENZO blocks arrive about once a minute, so the wait is usually short. If your wallet is not synced, the transaction count looks frozen in the wallet even though the chain moved on.

Check the block height in the status bar, and repair a stalled wallet with the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a>.

## The swap failed or shows Refunded
A failed swap returns the input to the refund address you entered. Common causes are an amount below the minimum, an amount above the maximum, a late deposit after the quote expired or a refund address in the wrong format.

Open the Swap history and confirm the refund address belongs to your wallet. Refunded coins arrive at that address after the provider sends them. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-fees-limits.md">ZENZO swap fees and limits guide</a> explains the minimums and maximums so the next swap clears.

## Understand the quote before the next swap
A quote is a rate at a moment in time, with a limit that covers the exchange rate move. Sending after the limit expires produces a refund instead of a swap. Reopen the Swap tab, read the new quote and only then send the input.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md">ZENZO swap guide</a> walks through the full sequence in order. If the history does not show the swap at all, check the fees guide for the minimum amount and keep the provider reference.

If the refund has not arrived after several hours, collect the provider reference, the input transaction id and the refund address, and contact the provider through the links shown in the Swap tab. Opening a chat with the provider never requires your recovery words or private keys.

## ZENZO swap FAQ
### Where does my refund go if a swap fails?
To the refund address you entered in the swap form. Use an address from your own wallet so you can spend the refund.

### My swap says Completed but the balance is unchanged. Why?
The wallet needs to sync the block that holds the output. Wait for the chain height to catch up.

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
- [ZENZO swap guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-swap-guide.md)
- [ZENZO help and support guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-help-support.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
