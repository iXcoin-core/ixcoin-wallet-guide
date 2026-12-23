![iXcoin Wallet scam warning](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet Scam and Fake Download Warning

Spot a fake installer, a fake site and a fake support account.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Download only the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet v0.14.2 release</a> from the iXcoin-core account.

Fake Ixcoin wallets spread through copied release pages, direct messages, adverts and a fake Android app. The real wallet is the desktop app on the iXcoin-core GitHub account, and the official mobile companion is watch-only. The project never asks for your wallet file, passphrase or private keys, and it cannot recover coins after a scam.

<!-- ARTICLE-BODY-BEGIN -->

## How a fake Ixcoin wallet reaches people

A fake release page copies the title, the logo and the file names of the real one. It sits on a different address, and the download link points at an attacker's file. Direct messages and comments on forum threads use the same trick with a file attached.

Another route is a fake support account that asks you to install a remote tool or share your wallet file to fix an error. A third is a mobile APK that uses the Ixcoin name outside the official mobile companion. Treat every file that did not come from the official release page as hostile. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download verification guide</a> shows the file check that catches these fakes.

## Check a wallet or a site in four steps

1. Open the iXcoin-core account on GitHub and go to the ixcoin-core-wallet release page.
2. Compare the full file name with the name on the release page.
3. Compare the SHA-256 value of the saved file with the value on the release page.
4. Stop when the address, the name or the hash differs. Delete the file and report the page.

Only the release page on the iXcoin-core account is the official download source. A copy on another domain is a fake even when it looks complete. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md">ixcoin wallet safety and audit guide</a> explains the source code and the checks you can run yourself.

Open the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">official iXcoin Wallet v0.14.2 release</a> for the current files and their SHA-256 values.

## What to do after a scam or a lost wallet

The project cannot reverse a transaction and cannot recover a lost wallet file or a forgotten passphrase. If you shared a wallet file or a passphrase, move any remaining coins to a new wallet file you create on a clean computer as soon as you can. That step limits the damage but does not guarantee a recovery.

Do not pay anyone who offers to recover your coins for a fee. Do not send your wallet file to a service. Report the fake page or file on the main repository so the project can warn other users. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md">ixcoin scam history explainer</a> covers why old accusations still appear in search results and how to read them.

## Scam questions

### Will someone from the project ask for my wallet file or passphrase?

No. No legitimate person asks for the wallet file, the passphrase or a private key. Close the chat and report the account.

### Is the new Ixcoin Android wallet safe?

The official mobile companion app is watch-only and connects to your desktop wallet. Any other APK that uses the Ixcoin name is not an official release.

### Which Ixcoin websites are real?

The official source for the wallet is the iXcoin-core account on GitHub. Download only from the release page of the ixcoin-core-wallet repository.

### Can you recover my coins if I was scammed?

No. No one can reverse a confirmed Ixcoin transaction. Move remaining funds to a fresh wallet and report the incident.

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
- [Ixcoin wallet safety and audit guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md)
- [Ixcoin scam history explainer](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
