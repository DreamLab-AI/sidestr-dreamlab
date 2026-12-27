# sidestr:dreamlab — mirror

Public GitHub Pages mirror for the DreamLab root sidechain beside Bitcoin testnet4 (`parent: tbtc4`, level 1, single signer, test coins with no monetary value), following [sidestr SPEC §11](https://github.com/sidestr/spec).

- **Files served:** [`chain.json`](chain.json) (sealed chain definition whose `signer` publishes kind-33333 Nostr tip announcements), [`blocks.dat`](blocks.dat) (`[u32 height][u32 size][block]`), and [`blocks.json`](blocks.json) (height index).
- **Live mirror:** <https://dreamlab-ai.github.io/sidestr-dreamlab> (read-only, open CORS, HTTP Range requests).
- **Explorer & directory:** [sidestr explorer](https://sidestr.com/explorer/?chain=sidestr:dreamlab) · [sidestr directory](https://play-grounds.github.io/sidestr/)

## Ecosystem links

- **Verify & build wallets:** [sidestr-rs](https://github.com/DreamLab-AI/sidestr-rs) (Rust consensus, wallet and Hitch channel libraries supporting global trust ledger and value transfer workflows across [VisionFlow](https://github.com/DreamLab-AI/VisionFlow)).
- **Sibling BLAKE2b mirror:** [sidestr-dreamlab-txbt4](https://github.com/DreamLab-AI/sidestr-dreamlab-txbt4) (separate parent chain and block history).
