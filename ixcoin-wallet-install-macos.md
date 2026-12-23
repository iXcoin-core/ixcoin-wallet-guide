![iXcoin Wallet macOS install](assets/ixcoin-wallet-article-banner.png)

# How to Install Ixcoin Wallet on macOS

Open the DMG, move the app to Applications and clear the first-launch prompt.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Take the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> from the official page and confirm the DMG name first.

To install iXcoin Wallet on macOS, download the DMG disk image from the official release page, verify its SHA-256 value, open it and drag the app to your Applications folder. macOS 12 or later is required. On the first launch, right-click the app and choose Open. Back up any existing wallet file before you install the new version.

<!-- ARTICLE-BODY-BEGIN -->

## Check the DMG before you open it

The macOS file is the DMG disk image for the current release. Open the release page, read the file name and compare it with the file in your Downloads folder. Select the file in Finder and choose Get Info to read the full name.

Get the disk image from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet macOS release</a> and compare its name with the release page before you open it.

If this Mac already holds an Ixcoin wallet, copy the wallet file to another drive or folder before you install. A separate copy keeps your keys safe while the app is replaced. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> covers the copy and the restore test.

Before you open the disk image, use the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download verification guide</a> to confirm the file name and SHA-256 value.

## Install iXcoin Wallet on macOS

1. Open the downloaded DMG file.
2. Drag iXcoin Wallet to the Applications folder.
3. Eject the disk image.
4. Open Applications, right-click iXcoin Wallet and choose Open.
5. Confirm the prompt, then let the wallet connect and sync.

macOS asks for confirmation the first time you open an app from a new publisher. Right-click and Open adds that confirmation step. If the app still does not open, check that the file name matches the release page and that the SHA-256 value matches.

## First launch and your wallet file

The wallet creates wallet.dat in your user data folder at first launch. That file holds your private keys. Set a passphrase from Settings, then save a copy of the file to a device you control.

The status panel shows the wallet version, block height and peer count. When the count stays at zero, add a peer from the node settings. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md">ixcoin wallet peers and sync fix</a> explains the addnode step.

For the full file list and requirements, return to the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md">ixcoin wallet download guide</a>.

## macOS install questions

### Why does macOS block the first launch?

macOS confirms apps from a new publisher on the first launch. Right-click the app in Applications and choose Open, then confirm. A copy from outside the official release page does not pass this check.

### Which macOS version does the wallet need?

iXcoin Wallet requires macOS 12 or later. Check the Apple menu, then About This Mac, to see the version you run.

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
