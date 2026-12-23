![iXcoin Wallet backup guide](assets/ixcoin-wallet-article-banner.png)

# How to Back Up an Ixcoin Wallet File Safely

Copy wallet.dat, encrypt it and prove the restore before you hold coins.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Make your first copy with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> before you receive any IXC.

To back up an iXcoin Wallet, close the wallet, copy the wallet.dat file from your user data folder to a device you control, encrypt the file with a passphrase, store a second copy in another place and test the restore on a second computer. There is no seed phrase. The wallet file is the only backup.

<!-- ARTICLE-BODY-BEGIN -->

## What the iXcoin wallet file contains

The wallet keeps your private keys in a file named wallet.dat. Every address you create and every coin you receive sits behind the keys in that file. No server holds a copy, and the project cannot restore the file for you.

A backup is therefore a copy of that file. Copy it when the wallet is closed so the file is complete and consistent. Do not copy only the address list and do not rely on a screenshot of a balance. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md">ixcoin wallet.dat file guide</a> covers the file name, the folder and the passphrase in more detail.

## Make the first backup before funds arrive

Install the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet desktop release</a> and let it sync before you copy any file.

1. Open iXcoin Wallet and let it finish the first sync.
2. Set a passphrase from the Settings menu. The wallet encrypts wallet.dat with it.
3. Close the wallet completely.
4. Find wallet.dat in your user data folder.
5. Copy the file to a USB drive or an encrypted disk you control.
6. Make a second copy and keep it in a different place.

The File menu also saves a copy of the wallet file. Use it when you want a dated copy. Keep at least two copies, and keep them away from the computer that runs the wallet. A copy on the same disk does not protect you if the disk fails.

If a coin is already in the wallet, make a fresh copy after each large change to your address list. The older copy still works for the keys it contains, but a new copy catches every address you added since.

## Store the copies offline and test the restore

Offline storage means a device that is not connected to the internet. A USB drive in a drawer, an encrypted external disk or a printed copy of the encrypted file in a safe all work. Label the drive with the date and the wallet version.

A backup you have not restored is only a guess. Test the restore on a second computer: install the current release there, close it, put a copy of wallet.dat in the data folder, start the wallet and wait for the sync. When the balance appears, the backup works. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md">ixcoin wallet restore steps</a> walk through the same test.

Never share wallet.dat with anyone who offers to fix it or check it. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md">ixcoin wallet passphrase guide</a> explains what the passphrase protects and what happens if you lose it.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md">ixcoin wallet safety guide</a> explains why no legitimate support person asks for the file.

## Backup questions

### What happens if I lose my wallet file?

The coins stay on the Ixcoin chain, but nobody can spend them without the keys. The project cannot recover the file. That is why you keep two tested copies.

### Does Ixcoin Wallet use a seed phrase?

No. The wallet follows the Bitcoin Core design and keeps keys in wallet.dat. Any site or message that asks for an Ixcoin seed phrase is not from this project.

### Can I back up the wallet while it is open?

Copy the file only after the wallet is closed. A copy taken during a write can be incomplete.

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

- [Ixcoin wallet restore steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md)
- [Ixcoin wallet.dat file guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md)
- [Ixcoin wallet passphrase guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md)
- [Ixcoin wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
