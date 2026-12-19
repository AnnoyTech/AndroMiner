# Corresponding source

The files under `lib/` are XMRig, XMRigCC and XLArig, licensed GPL-3.0-or-later (see `LICENSE`),
plus libuv (MIT) and, in TLS builds, OpenSSL (Apache-2.0). Other notices: `licenses/`.

They were built from these unmodified upstream commits with the patches in `patches/`:

- xmrig: https://github.com/xmrig/xmrig.git at b2ca72480c58d197e18c885d9fc1a0c8d517e60a
- xmrigcc: https://github.com/Bendr0id/xmrigCC.git at 648405af69d160dd737e5b2cb1f1bf0800084e42
- xlarig: https://github.com/scala-network/XLArig.git at 6b500b9f5656d2a25f7577438e22bf9a1a5fa5aa
- libuv: https://github.com/libuv/libuv.git at e9f29cb984231524e3931aa0ae2c5dae1a32884e
- openssl: https://github.com/openssl/openssl.git at 11b7b6ea3b65a584e1d31408ed1bdb139465cffd

Build scripts: https://github.com/AnnoyTech/AndroMiner/tree/b9bd4dfe2a3a579b07cc420bca4ba41c75a13877/miner-builder
Each AndroMiner release also attaches a source bundle with these trees.
