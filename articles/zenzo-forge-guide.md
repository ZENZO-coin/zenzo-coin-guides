![ZENZO Forge guide](assets/zenzo-guide-article-banner.png)

# ZENZO Forge Guide: The Mesh Network and Game Client

Run ZENZO Forge, connect it to ZENZO Core and understand how the mesh network links games and assets.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Sign Forge transfers with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>.

ZENZO Forge is a desktop app (built with Electron) that acts as a mesh network and game or asset client. It connects game clients and asset owners in a peer-to-peer network, and it can use ZENZO Core for crafting and transfers. Its code, guides and integration docs are published on GitHub under the ZENZO-coin account.

<!-- ARTICLE-BODY-BEGIN -->

## What the ZENZO Forge does
The Forge links game clients, asset data and players over a mesh network. Each Forge instance joins the network, shares the data it holds and finds other instances. On top of that network sit crafting and transfers, which touch ZNZ and therefore use the wallet.

The project ships with guides for the REST interface, smart contracts and Unity integration, so a game developer can connect an existing project to the network. Transfers settle in the wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

## Run ZENZO Forge on your computer
1. Download the Forge app from the ZENZO-coin GitHub account and unpack it.
2. Start the app and follow the setup, either automated or manual.
3. Start ZENZO Core and unlock it so the Forge can perform crafting and transfers.
4. Add the items or game client you work with and check that the Forge lists the connected peers.

The Forge never needs your recovery words or private keys. It asks the wallet to perform a transfer, and the wallet does the signing.

## Link the Forge with the Arcade
ZENZO Arcade is the marketplace side of the ecosystem, and the Forge is the network and client side. Items created or traded through the Arcade reach game clients through the Forge.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-arcade-guide.md">ZENZO Arcade guide</a> describes the marketplace and its place beside the wallet.

## Build on the Forge with the SDK
The ZENZO SDK is the JavaScript library behind the ecosystem apps: it builds transactions, on-chain scripts and signatures without a full node or RPC. The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-sdk-developer-guide.md">ZENZO SDK developer guide</a> shows what it offers to builders.

For the current state of the Forge and the other tools, check the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md">ZENZO network status page</a>.

## ZENZO Forge FAQ
### Does ZENZO Forge need ZENZO Core open?
Yes. Unlock ZENZO Core before the Forge performs a crafting step or a transfer, so the wallet can sign it.

### Is the Forge the same as a game?
No. The Forge is the network and asset client that games and marketplaces connect to.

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
- [ZENZO Arcade guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-arcade-guide.md)
- [ZENZO SDK developer guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-sdk-developer-guide.md)
- [ZENZO network status page](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-network-status.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
