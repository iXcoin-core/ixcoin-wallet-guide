![iXcoin Wallet guides and how-tos](assets/ixcoin-wallet-guides-how-to-hub-banner.png)

# Ixcoin Wallet Guide: Download, Backup and Fix How-Tos

Task guides for installing, verifying, backing up, restoring and running iXcoin Wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


> Start with a verified download, keep a tested backup and fix a stalled sync with a peer from the node presets.

## What this guide set solves

iXcoin Wallet keeps your Ixcoin (IXC) keys in a wallet.dat file on your own computer. That design gives you full control, and it puts the everyday tasks in your hands: pick the right file, check its hash, install it, protect the wallet file and keep the wallet connected to the chain.

This repository collects the task guides for those jobs. Each guide starts with a short answer, then the steps that get the task done, then the next action. The guides use the same menu names and buttons as the desktop app, so you can follow them with the window open beside the page.

The set covers Windows, macOS and Linux. It also covers the problems that bring people to search in the first place: a wallet file you cannot find, a restore on a new computer, a forgotten passphrase, zero peers, a block height that does not move, an old version that asks for an update, a download you are not sure about and a fee you did not expect. The [Ixcoin Wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) is the place to start if you are new to the app.

## Guides by need

### Download, verify and install

- [Ixcoin Wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) explains what the app is and how keys, addresses and built-in tools work together on the first start.
- [Ixcoin Wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md) lists the official file for each platform and explains why the release page is the only download source.
- [Install Ixcoin Wallet on Windows](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-windows.md) walks through the installer steps, the SmartScreen prompt and the first launch on Windows 10 or later.
- [Install Ixcoin Wallet on macOS](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-macos.md) covers the disk image, the move to Applications and the first open on macOS 12 or later.
- [Install Ixcoin Wallet on Linux](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-install-linux.md) covers the x64 archive, extracting it and starting the wallet on Ubuntu 20.04 or later.
- [Verify an Ixcoin Wallet download](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md) shows the SHA-256 check for each operating system before you open the file.

### Back up, restore and protect keys

- [Back up an Ixcoin wallet file](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md) shows how to copy wallet.dat, store the copy safely and test the restore before you need it.
- [Restore an Ixcoin wallet](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md) walks through moving the wallet file to a new computer and confirming that the balance arrives.
- [What is an Ixcoin wallet.dat file](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md) explains what the file holds, where the app keeps it and why the file itself is the backup.
- [Ixcoin Wallet passphrase](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-passphrase.md) explains encryption, the passphrase prompt and what to do when the passphrase is lost.

### Fix sync and upgrade the app

- [Ixcoin Wallet not syncing](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md) covers zero peers, the addnode step, the node presets and the Repair Database action.
- [Upgrade an old Ixcoin wallet](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-old-version-migrate.md) keeps your wallet file and keys when you install the current release over an older version.

### Stay safe and understand fees

- [Is Ixcoin Wallet safe](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) covers the open source code, the MIT license, the audit status and the download rules.
- [Ixcoin Wallet scam warning](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-scam.md) lists fake downloads, fake support accounts and the rule that nobody asks for your wallet file or passphrase.
- [Ixcoin Wallet fees](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md) separates the Ixcoin network fee from any partner fee and shows how the fee estimator helps before a send.

## Common problems and quick fixes

The wallet shows zero peers or the height does not move. Download the current release from the release page, then add a peer from the node presets or with the addnode setting. The sync guide covers the peer step and Repair Database.

You are not sure the file is genuine. Download only from the release page, compare the file name and run the hash check for your operating system. The verification guide shows the command and what a mismatch means.

You replaced your computer and the balance is zero. Copy the old wallet.dat to the new computer, close the app, replace the file and reopen the wallet. The restore guide shows the order of steps and how to confirm the keys.

A new release is out and you want to keep your coins. Install the current release over the old version. The wallet file stays in place, and the upgrade guide lists what to copy first.

## Questions people ask

### Do I need to remove an old version first?

No. Install the current release over the old version on Windows and macOS. On Linux, extract the new archive into a fresh folder and start the new wallet.

### Where does the backup go?

Put the wallet.dat copy on a drive you control and keep a second copy off that drive. The backup guide covers the copy and the restore test.

### Is a passphrase required?

The passphrase is optional. It encrypts the wallet file on disk, and the passphrase guide explains the prompt and the recovery limits.

### Why does the first sync take so long?

A fresh wallet reads the chain from peers and checks every block. The sync guide explains what normal progress looks like and when a manual peer helps.

## About and license

These guides are maintained on the [iXcoin-core account](https://github.com/iXcoin-core) for the official iXcoin Wallet. The source code is open under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). Get the current version and every file hash from the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest), and read the [network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) for the state of the Ixcoin chain.
