![iXcoin Wallet wallet.dat guide](assets/ixcoin-wallet-article-banner.png)

# What Is an Ixcoin wallet.dat File and How to Protect It

Where the wallet file lives, what it holds and how to keep it safe.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Create the file with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> and copy it before you receive any IXC.

The Ixcoin wallet file is named wallet.dat. It sits in the wallet data folder on your computer and holds the private keys for every address in the wallet. It has no seed phrase. Protecting the wallet means encrypting the file with a passphrase and keeping tested copies in more than one place.

<!-- ARTICLE-BODY-BEGIN -->

## What the iXcoin wallet file holds

wallet.dat stores the key pairs that control your IXC. It also records the labels and transactions the wallet shows for your addresses. It is the single object that a backup must copy.

Because the wallet uses the Bitcoin Core design, there is no recovery phrase. The phrase you may know from other wallets does not exist here. Any message, site or app that asks for an Ixcoin seed phrase is not from this project. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> shows the copy and restore test.

## Where the wallet file sits on each platform

The wallet creates its data folder at first launch under your user account:

- Windows: your user profile's AppData folder.
- macOS: your user Library folder in Application Support.
- Linux: a hidden folder in your home directory.

The exact folder is created the first time you start the wallet. Keep the file in that folder and do not move it to a synced cloud folder. A cloud copy is a second copy that you do not control.

Run the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> once so the data folder exists in the right place on your machine.

If you want a second copy for the same computer, use the File menu in the wallet. It saves a dated copy of the wallet file.

## Protect the file with a passphrase and tested copies

Set a passphrase from the Settings menu as soon as the wallet opens. The wallet encrypts wallet.dat on disk, and it asks you to unlock the file before a send. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md">ixcoin wallet passphrase guide</a> explains what the passphrase covers and what to do if you forget it.

Keep two copies on separate devices, one of them offline. Test the copy on a second computer before you trust it. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md">ixcoin wallet restore steps</a> cover the move to a new machine and the balance check after the first sync.

## Wallet file questions

### What is the Ixcoin wallet file name?

The file is named wallet.dat on Windows, macOS and Linux. The wallet creates it in your user data folder at first launch.

### Does the wallet use a seed phrase?

No. The keys live in the wallet file. There is no word list and no recovery phrase screen.

### What happens if I delete wallet.dat?

The wallet creates an empty file on the next start, and the old coins are no longer reachable from that computer. Restore your backup copy before you spend anything from the new empty wallet.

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

- [Ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md)
- [Ixcoin wallet passphrase guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md)
- [Ixcoin wallet restore steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
