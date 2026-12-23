![iXcoin Wallet sync fix](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet Not Syncing: Fix Peers and First Sync

Get connections back with manual peers and a clean sync.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Update to the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> before you change any network setting.

An Ixcoin Wallet that shows no connections or stays at the same block height usually has no peer. The wallet can then open normally but never finish the sync. Add a peer from the node settings, restart the wallet and check the peer count and block height in the status panel. A corrupted database needs a repair or a restore from backup.

<!-- ARTICLE-BODY-BEGIN -->

## Why the wallet shows no connections

The wallet finds peers through DNS seed servers and through peers it already knows. When a seed server does not answer, a fresh installation has no address to try, and the status panel stays at zero connections. That is the most common cause of a wallet that looks stuck at the start.

A firewall, a virtual private network or a captive network can also block the peer port. Check that your connection allows outgoing traffic, then open the node settings and add a peer address by hand. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md">ixcoin node setup and peer guide</a> explains how addnode works and where to read the current peer list.

Run the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> first, because it includes the fallback peer list and the repair action.

## Add a peer and restart the sync

1. Open iXcoin Wallet and go to Settings, then Node.
2. Add a peer address with the Add node field.
3. Save the setting and close the wallet completely.
4. Start the wallet again and open the status panel.
5. Wait for connections to appear and the block height to move.

The wallet asks the peer for the block headers and then downloads the blocks. Keep the wallet open until the sync reaches the current height. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md">ixcoin network status guide</a> explains how to read the height and peer count against the chain.

## How long the first sync takes

The first sync downloads the full Ixcoin block history. On a normal home connection it takes from some minutes to a few hours, depending on the disk and the peers. The second start is much faster because the blocks are already stored.

If the sync was moving and then stops with a database error, use the Repair Database action in the Settings menu. When the repair does not fix the database, close the wallet, replace wallet.dat with a backup copy and sync again. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md">ixcoin wallet download guide</a> helps you confirm that you run the current release before you start over.

## Sync questions

### Why do the seed servers not connect?

The original seed servers do not always answer on every network. The wallet keeps working when you add a peer by hand from the node settings.

### What does crash and corrupted database mean for my wallet?

The wallet closed during a write and left the block database inconsistent. Start it again, choose Repair Database if the wallet asks, and restore wallet.dat from your backup when the repair fails.

### Do I need a node to use the wallet?

No. The wallet connects to the network on its own. A local node gives you another peer and a full local copy of the chain.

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

- [Ixcoin node setup and peer guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md)
- [Ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md)
- [Ixcoin wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
