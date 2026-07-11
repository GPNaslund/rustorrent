# rustorrent

A BitTorrent client I'm writing by hand in Rust, as a way to learn the language on
something real.

It isn't trying to compete with qBittorrent. The point is to build a working client from
the protocol up, so the parts of Rust I actually want to learn (ownership of byte
buffers, error handling with `Result`, async and concurrency) come up because the problem
needs them rather than because a tutorial said so.

## How it fits together

A torrent client does four things, and the code is laid out as those four layers,
bottom-up:

1. Read the `.torrent` file, decoding its bencoded metadata.
2. Ask a tracker who has the data. An HTTP request that comes back with a list of peers.
3. Talk to those peers over a TCP wire protocol, fetching pieces of the file and checking
   each one against its SHA-1 hash.
4. Assemble the verified pieces into the original file.

Each layer is testable on its own and they stack, so there's always an obvious next step.

## Roadmap

M4 is the MVP. Everything before it is needed to get a file out the other end; everything
after it is improvement.

| Milestone | Scope | Done when |
|---|---|---|
| M0 | Bencode codec: encoder and decoder for the four types (`i42e`, `4:spam`, lists, dicts). Pure, no I/O, unit tested. | A real `.torrent` file round-trips byte for byte. |
| M1 | Metainfo and `info_hash`: deserialize the metainfo into structs, SHA-1 the bencoded `info` dict to get the torrent's identity. | Prints name, size, piece count, and an `info_hash` matching what other clients report. |
| M2 | Tracker to peers: HTTP GET to the announce URL, parse the compact peer list (6 bytes each: 4-byte IP, 2-byte port). | Prints a list of peers currently seeding the file. |
| M3 | Handshake and one piece: TCP handshake, message framing, the interested/unchoke exchange, requesting 16 KiB blocks, SHA-1 check on the completed piece. | One verified piece written to disk. |
| M4 | Full download (MVP): loop M3 over every piece, sequentially, from a single peer, and write the file out. | A complete, correct file that opens. |
| M5 | Concurrency with `tokio`: a task per peer, a shared piece picker and work queue, blocks coming back over channels. | Downloads get meaningfully faster. |
| M6 | Robustness: multi-file torrents, rarest-first piece selection, choke/unchoke handling, resume from partial state, progress output. | Handles torrents found in the wild. |
| M7+ | Stretch: magnet links and the extension protocol (BEP 9/10), DHT (BEP 5), seeding, UDP trackers (BEP 15), maybe a TUI. | Open-ended. |

Current state: starting M0. Nothing works yet.

## Hand-written vs. crates

The protocol logic is the interesting part, so that's what I write myself. Hashing and an
async runtime are not worth reimplementing.

By hand:

- The bencode parser and encoder.
- The peer wire protocol and its message framing.
- The piece/block download state machine and piece selection.

From crates.io:

- `sha1` for piece and info-hash verification
- `tokio` for the async runtime, from M5 onwards
- `reqwest` for the tracker request
- `clap` for CLI arguments
- `anyhow` / `thiserror` for errors

Not using `serde_bencode`, since writing bencode by hand is most of what M0 is for.

The dependencies live in this list rather than in `Cargo.toml`. I add each one when the
milestone that needs it arrives, so nothing sits in the manifest unused.

## Building

Rust 1.96 (via `rustup`).

```sh
cargo build
cargo test
cargo run
```

M0 is test-first: bencode is self-contained, so the decoder gets written against known
byte strings, then the encoder, then a round-trip assertion.

## References

Byte layouts are worth confirming against the primary sources rather than a summary:

- [BEP 3](https://www.bittorrent.org/beps/bep_0003.html), the official protocol spec.
- [wiki.theory.org](https://wiki.theory.org/BitTorrentSpecification), the unofficial spec.
  Better for exact handshake and message byte layouts.
- [BEP 5](https://www.bittorrent.org/beps/bep_0005.html) (DHT),
  [BEP 9](https://www.bittorrent.org/beps/bep_0009.html) /
  [BEP 10](https://www.bittorrent.org/beps/bep_0010.html) (magnet links, extension
  protocol), [BEP 15](https://www.bittorrent.org/beps/bep_0015.html) (UDP trackers), for
  the M7+ stretch goals.
