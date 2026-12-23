![iXcoin Wallet guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet Guide: What It Is and How It Works

The official desktop wallet for Ixcoin (IXC), explained in plain words.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Download the current <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">iXcoin Wallet v0.14.2 release</a> and check the file before you install it.

iXcoin Wallet is a free, self-custody desktop wallet for Ixcoin (IXC). It runs on Windows, macOS and Linux, keeps your private keys in a wallet file on your own computer, and connects to the Ixcoin mainnet. You can send and receive IXC, protect the wallet with a passphrase, swap between IXC and BTC or USDT, and check the network from one window.

<!-- ARTICLE-BODY-BEGIN -->

## What iXcoin Wallet is and which chain it uses

iXcoin (IXC) is a peer-to-peer digital currency announced in August 2011 as a fork of Bitcoin's code. It has its own genesis block, its own chain and its own addresses. iXcoin Wallet is the official desktop client for that chain, maintained in the iXcoin-core account on GitHub under the MIT license.

The wallet gives you a full view of your IXC balance, a send and receive screen, a transaction history and a network status panel. Because it connects directly to Ixcoin peers, you do not need an account with any company to hold or move coins. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md">ixcoin wallet download guide</a> lists the Windows, macOS and Linux packages and the system requirements for each one.

## How the desktop wallet keeps your keys

The wallet is self-custodial. At first launch it creates a file named wallet.dat on your computer, and that file holds your private keys. There is no seed phrase to write down. You can add a passphrase to encrypt the file, and you can copy the file to off-line storage for backup.

Your keys never leave your computer, and the project does not hold your coins or move them for you. That design puts full control in your hands. It also means that a lost wallet file or a forgotten passphrase cannot be recovered by anyone, including the project. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md">ixcoin wallet.dat file guide</a> explains where the file lives, what it contains and how to protect it.

Run the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet desktop release</a> to create the wallet file, then make a copy of it before you receive any coins.

## Supported assets, platforms and built-in tools

The wallet runs on Windows 10 (1909) or later 64-bit, macOS 12 or later, and Linux x64 (Ubuntu 20.04 or later, or equivalent). The desktop app is the full wallet. A mobile companion app connects in watch-only mode so you can read balances and addresses on a phone.

The asset list is short and clear:

- Ixcoin (IXC) on mainnet, as the native coin.
- USDT on the TRC20 network, with a network check before every send.
- BTC and USDT swap pairs inside the wallet through a third-party swap partner.

Built-in tools include a fee display before every send, an address book, transaction history, a block explorer shortcut, a CSV export for bookkeeping, a fee estimator, an import tool for private keys, a status panel and a Verify Download check. The wallet is free. Sending coins costs only the network fee, which goes to the miners. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md">iXcoin Wallet safety and audit guide</a> covers the source code, the license and the audit status of the release.

## Questions about the iXcoin Wallet basics

### Which wallets support Ixcoin?

iXcoin Wallet is the official desktop wallet for Ixcoin (IXC). It is the client published by the iXcoin-core account, with releases for Windows, macOS and Linux and a watch-only mobile companion.

### Does iXcoin Wallet support other coins?

The wallet holds Ixcoin on mainnet and USDT on TRC20. It also swaps IXC with BTC and USDT through its third-party partner. Other coins are outside the wallet.

### Is my money safe with the project?

The project never takes custody of your coins. Your keys stay on your computer, and only you can sign a transaction. Safety depends on a tested backup, a strong passphrase and a download that you verified.

<!-- ARTICLE-BODY-END -->

## How to install iXcoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe">ixcoin-core-wallet-v0.14.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `23ad0d87c4ffe57e59171f19f7636efc3a14e25baab5d8b508d4983391324487`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg">ixcoin-core-wallet-v0.14.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `1fb294ba96df76e4b517a008b3d9cd075c593505561f9a26aefcc14d15c84887`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz && tar -xf app.tar.gz && chmod +x ixcoin-qt && ./ixcoin-qt
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz">ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz</a>.
2. Extract the archive.
3. Run `ixcoin-qt`.

Check the download: run the command below and compare the result with `0b9cc80afa3fa48833004617fc867cd2c9ce8d835f5b462b87243a0138e92231`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Ixcoin wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md)
- [Ixcoin wallet.dat file guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md)
- [Ixcoin Wallet safety and audit guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
