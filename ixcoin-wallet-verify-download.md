![iXcoin Wallet verify download](assets/ixcoin-wallet-article-banner.png)

# How to Verify an Ixcoin Wallet Download Before You Install

Check the source, the file name and the SHA-256 value in three minutes.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Compare the file you saved with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet release</a> before you open it.

To verify an iXcoin Wallet download, get the file only from the official GitHub release page, compare the full file name with the release page and compare the file hash with the SHA-256 value listed there. If the source, the name or the hash differs, delete the file and download it again. A real installer needs no help to pass these checks.

<!-- ARTICLE-BODY-BEGIN -->

## Why the source check comes first

A file hash can tell you that a download finished without damage. It cannot tell you that the file came from the right place if you compare it with a fake page. Start with the source. The iXcoin-core account on GitHub is the only official download host for iXcoin Wallet.

Open the release page from the iXcoin-core profile, not from a search result, an advert or a message. Bookmark the release page once and use the bookmark each time. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md">ixcoin wallet download guide</a> shows the official path for every platform.

## Check the name, the platform and the SHA-256 value

Open the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet release page</a> from the repository and keep it open while you check the file.

1. Read the release tag on the official release page. The current tag is v0.14.2.
2. Read the full file name for your platform on that page.
3. Find the saved file and read its full name, including the ending.
4. Compare the two names character by character.
5. Compute the SHA-256 value of the saved file with a hash tool. On Windows, certutil is built in. On macOS and Linux, shasum or sha256sum works.
6. Compare the result with the SHA-256 value on the release page.

The release page lists one hash per file. A different hash means the file is not the file the project published. Delete it, clear your Downloads folder entry, and download again from the same release page.

## When a check fails or a site looks wrong

Stop when a page asks you to download from a new address, when the file name has an extra word, or when the hash does not match. Close the page and type the GitHub address yourself. Do not open the file to see what happens.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md">ixcoin wallet scam warning guide</a> lists the common tricks: a copy of the release page on another domain, a direct message with a file, and a support account that offers to fix your wallet.

The project never asks for your wallet file, your passphrase or your keys. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-github-releases.md">ixcoin GitHub release check</a> explains how to read the release list and spot the current tag.

## Download verification questions

### Do I have to verify every update?

Yes. Run the same checks for every new version. A file that passed last month does not prove that today's file is genuine.

### My hash tool gives uppercase letters. Is that a mismatch?

No. Hex letters can be upper or lower case. Compare the digits and letters, not the case.

### The release page shows three files. Do I need all of them?

No. Download only the file for your operating system.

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
- [Ixcoin wallet scam warning guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md)
- [Ixcoin GitHub release check](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-github-releases.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
