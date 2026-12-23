![iXcoin Wallet safety guide](assets/ixcoin-wallet-article-banner.png)

# Is Ixcoin Wallet Safe? Security Audit and Official Source

Source code, license, audit status and download checks in one place.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> from the official repository and verify it before install.

iXcoin Wallet keeps private keys on your own computer. The source code is published under the MIT license on the iXcoin-core GitHub account. There is no third-party audit report for this release. Safety comes from three checks you control: get the file from the official release page, verify the SHA-256 value, and keep a tested backup of your wallet file.

<!-- ARTICLE-BODY-BEGIN -->

## How the wallet is built and licensed

iXcoin Wallet is open source. The main repository, ixcoin-core-wallet, holds the full code and the MIT license. Anyone can read the code, check the commit history and build the wallet from source. The About screen shows the version, the commit hash, the release date and the license of the build you run.

The project is self-custodial. It never holds your coins and cannot move them. Your keys sit in wallet.dat on your computer, and every send is signed locally. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md">ixcoin wallet self-custody guide</a> explains what that means for you.

Take the build from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet release</a> so the About screen reports the published commit and license.

## Audit status and what open source does not prove

The current release has no third-party audit report. The source code is public and the release files carry SHA-256 checksums. A public codebase lets reviewers check the logic, but it does not prove that the downloaded file matches the source. That is why every release lists its file hashes.

An audit is a review at one point in time, and an open codebase can still hide a bug. Use the official release page, verify the file with the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download verification guide</a> and keep your system updated. Treat any file from a forum, an advert or a direct message as a fake.

## Keep your funds safe with three habits

1. Back up wallet.dat, encrypt it with a passphrase and test the restore on a second computer.
2. Download only from the official release page and verify the SHA-256 value for every update.
3. Never share the wallet file, the passphrase or any private key with anyone. No legitimate support person asks for them.

Transactions on the Ixcoin chain are final. A confirmed send cannot be reversed, so check the address and the network before you confirm. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md">ixcoin wallet scam warning guide</a> lists the tricks that target wallet users and the steps to take after a fake download.

Report a security problem through the issue tracker on the main repository. Do not post exploit details in a public forum before the project has had time to respond. Include the release version, the steps you took and the result.

## Wallet safety questions

### Can a crypto wallet get hacked?

A wallet can be attacked through a fake download, a stolen wallet file, a weak passphrase or malware on the computer. The Ixcoin keys are never sent online. Most losses come from one of those four routes, not from a break in the cryptography.

### How do I report a security problem?

Open an issue on the ixcoin-core-wallet repository and describe the version and the problem. Keep details that could help an attacker out of public posts until the project confirms a fix.

### Can you afford to lose everything you put in?

Cryptoassets are high risk. Hold only an amount you can afford to lose completely, and read the risk notes before you hold a large balance.

### Is an audit enough?

No. An audit covers one version at one time. Verify each release file and keep your own backup.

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

- [Ixcoin wallet download verification guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md)
- [Ixcoin wallet scam warning guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md)
- [Ixcoin wallet self-custody guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
