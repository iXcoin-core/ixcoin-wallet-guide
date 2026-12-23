![iXcoin Wallet Linux install](assets/ixcoin-wallet-article-banner.png)

# How to Install Ixcoin Wallet on Linux

Extract the official archive, check the file and start the wallet.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Get the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> and check the Linux archive name before you extract it.

To install iXcoin Wallet on Linux, download the GNU/Linux x64 tar.gz archive from the official release page, verify its SHA-256 value, extract it into a folder you control and start the wallet program inside. Linux x64 with Ubuntu 20.04 or later, or an equivalent distribution, is required. Back up an existing wallet file before you upgrade.

<!-- ARTICLE-BODY-BEGIN -->

## Check the Linux archive before you extract it

The Linux file is the tar.gz archive named for the current version and ending in linux-gnu.tar.gz. Save it from the official release page and compare the full name. A file with a different name or from another site is not the official package.

Get the archive from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet Linux release</a> and compare its name with the release page before you extract it.

If you already have an Ixcoin wallet on this machine, copy the wallet file to another location first. The new wallet opens the same file after you start it. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> shows how to make that copy and test the restore.

Before you extract the archive, use the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download check</a> to confirm the file name and SHA-256 value.

## Install iXcoin Wallet on Linux

1. Open a file manager and go to your Downloads folder.
2. Extract the tar.gz archive into a folder you control.
3. Open the extracted folder and find the wallet program inside it.
4. Start the wallet program. If the file manager asks, allow it to run as a program.
5. Let the wallet connect and sync with the Ixcoin network.

Keep the extracted folder in a permanent place. If you move it later, create a new menu shortcut to the program inside it.

## First launch, wallet file and peers

At first launch the wallet creates wallet.dat in your user data folder. That file holds your private keys. Set a passphrase from Settings, then save a copy of the file to a second device.

The status panel shows the wallet version, block height and peer count. When no peers connect, add a peer from the node settings. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md">ixcoin wallet no connections fix</a> gives the addnode steps and the first sync check.

The full file list and requirements are in the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md">ixcoin wallet download guide</a>.

## Linux install questions

### Do I need root access to run the wallet?

No. Extract the archive into a folder in your home directory and run the wallet program as your normal user. Root access is not needed for the wallet or for the wallet file.

### Which Linux version does the wallet need?

Use a 64-bit distribution equivalent to Ubuntu 20.04 or later. Check the release page for the current file name and its SHA-256 value.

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

- [Ixcoin wallet download verification steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md)
- [Ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md)
- [Ixcoin wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
