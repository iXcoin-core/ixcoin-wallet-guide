![iXcoin Wallet download guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet Download Guide for Windows, macOS and Linux

Get the real iXcoin Wallet file from the official GitHub release page.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Start with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">iXcoin Wallet v0.14.2 release page</a> and read every file name before you click.

The official iXcoin Wallet download is published on the iXcoin-core GitHub account in the ixcoin-core-wallet repository. The current release is v0.14.2. It has one file for Windows, one for macOS and one for Linux. The download is free, needs no account and comes with a SHA-256 checksum so you can confirm the file is intact.

<!-- ARTICLE-BODY-BEGIN -->

## Where the real iXcoin Wallet download lives

Every official file comes from the Releases section of the main repository. That is the one download source the project publishes. A file sent to you in a forum post, an advert, a search ad or a direct message is not an official release, even if the file name looks correct.

Open the repository release page, read the release tag, and check that the version matches the wallet you want to install. The release page lists each file with its SHA-256 value. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download verification steps</a> show how to compare the file you saved with that value.

## Which file matches your computer

Pick the file for your operating system and check the system requirements first:

- Windows: the EXE installer for Windows 10 (1909) or later, 64-bit.
- macOS: the DMG disk image for macOS 12 or later.
- Linux: the GNU/Linux x64 archive for Ubuntu 20.04 or later, or an equivalent distribution.

Do not rename the file and do not open a file that appears with a different ending. Windows hides file endings by default, so switch on file name extensions in File Explorer before you compare names. On macOS use Get Info in Finder to read the full name.

## Download and check the file step by step

1. Open the official release page on GitHub.
2. Save the file for your operating system to your Downloads folder.
3. Read the full file name and compare it with the release page.
4. Compute the SHA-256 value of the file and compare it with the release page.
5. Open the file and follow the install steps for your platform.

Open the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet release page</a> from the iXcoin-core account before you save any file.

The platform guides continue from here. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-windows.md">ixcoin wallet Windows install steps</a> cover the EXE installer and the SmartScreen prompt.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-macos.md">ixcoin wallet macOS install steps</a> cover the DMG and the first launch.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-linux.md">ixcoin wallet Linux install steps</a> cover the archive, permissions and the launch file.

If you already have a wallet from an earlier version, copy the wallet file to a safe place before you install anything new. The new version opens the same wallet file and shows the same balance once it syncs.

## Questions before you download

### Does the wallet run on a phone?

Yes. The desktop app is the full wallet. The mobile companion app connects to your wallet in watch-only mode for balances and addresses on a phone.

### Is Ixcoin Wallet free?

Yes. The download is free and needs no account, email address or payment. Sending coins later costs a network fee, and the wallet adds no fee of its own to a standard send.

### Is this the official site?

The official source is the iXcoin-core account on GitHub. Download only from the release page of the ixcoin-core-wallet repository. The project does not publish installers on any other site.

### Does Ixcoin have a mobile wallet?

Yes. Use the mobile companion app in watch-only mode. It does not hold keys on the phone.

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
- [Ixcoin wallet Windows install steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-windows.md)
- [Ixcoin wallet macOS install steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-macos.md)
- [Ixcoin wallet Linux install steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-linux.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
