# sidestr:dreamlab — mirror

The DreamLab root sidechain beside Bitcoin testnet4 (`parent: tbtc4`), a [sidestr](https://github.com/sidestr/spec) chain: level 1, one signer, coins with no value.

This repository is a **mirror** in the sense of SPEC §11: `chain.json` (the sealed document; its `signer` is the key that announces the tip on Nostr as kind 33333), `blocks.dat` (`[u32 height][u32 size][block]`) and `blocks.json` (the index). Served by GitHub Pages at `https://dreamlab-ai.github.io/sidestr-dreamlab` with open CORS and Range requests.

Explorer: `https://sidestr.com/explorer/?chain=sidestr:dreamlab` · Directory: `https://play-grounds.github.io/sidestr/`.

## Read a block

1. Read [chain.json](chain.json) and match the chain identifier to `network` in [blocks.json](blocks.json).
2. Find the height in the index. Keep its hash, offset and size with the same revision of [blocks.dat](blocks.dat).
3. Compare the block with the chain rules using a verifier such as [sidestr-rs](https://github.com/DreamLab-AI/sidestr-rs). The mirror copies sealed blocks. Its latest indexed height can lag a tip announcement.

The [other DreamLab test chain](https://github.com/DreamLab-AI/sidestr-dreamlab-txbt4) has a separate parent and block history. Equal heights do not identify the same block.
