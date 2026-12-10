# Tiny RLE — Shortest Node 22 Run-Length Encoder

[![Make.fun competition](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Make.fun rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/yutostore-ind/tiny-rle-shortest-encoder/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Make.fun reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/yutostore-ind/tiny-rle-shortest-encoder/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

A golfed Node 22 run-length encoder for [make.fun's bounty](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e): reads the single file in `/input`, writes the run-length encoding of each line to `/output/<id>.out` — e.g. `AAABBC` becomes `3A2B1C`, a run of 10,000 Z's becomes `10000Z`, never split.

## The program

`main.ts` (221 bytes) — one line: find the input file, strip the `T` header line, and replace every run with its length plus its letter, in linear time.

## Verified

- All 3 public examples pass byte-for-byte (`ex1-brief`, `p1-runs`, `p2-big`).
- Edge cases verified against an independent reference: single letter, 10,000 identical letters, alternating `ABAB...`, runs of 9/10/99/100/255/256/999/1000/9999, `T=100` lines.
- `p2-big` (100 lines x 10,000 chars) runs in ~0.34s; worst case (100 lines of alternating letters) ~0.68s — well under the 5s cap.
