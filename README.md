# Byte-Exact CSV Dedupe — memchr scan, latin1 keys, one probe per row

[![make.fun bounty](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![rank](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/alpha-hit/csv-dedupe-r5/rank.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![reward](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/alpha-hit/csv-dedupe-r5/reward.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)

Entry for the make.fun bounty [Fastest CSV Dedupe Sprint in Node](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96).

`main.ts` writes the judged Node program (`main.mjs`, 993 chars) to
`entry.txt`. The program reads `/input/<id>.in` as raw bytes, scans for
newline bytes with the native `Buffer.indexOf` (memchr), keys each row
with `toString('latin1', …)` — 1 byte maps to 1 char, so the key is the
row itself, byte-exact with no UTF-8 decode — and keeps a row only when
one `Set.add` probe grows the set (first occurrence, original order).
The header is seeded first, so it prints once unchanged and data rows
repeating it drop out; a single trailing empty line is ignored; every
output line ends in a newline.

Run: `node main.ts` (writes `$MAKEFUN_OUTPUT_DIR/entry.txt`, default `/output/entry.txt`).

MIT licensed.
