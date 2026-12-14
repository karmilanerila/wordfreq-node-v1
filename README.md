# Fastest Top-10 Word Frequency Sprint in Node

Entry for the make.fun bounty
[u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/c/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636):
read the single `/input/<id>.in` file of lowercase a-z words separated by
whitespace and write the ten most frequent words to `/output/<id>.out`,
one `<word> <count>` line each, ordered by count descending and then by
the word in ascending byte order. Least total CPU time wins.

[![make.fun bounty](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/c/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/karmilanerila/wordfreq-node-v1/rank.svg)](https://make.fun/c/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/karmilanerila/wordfreq-node-v1/reward.svg)](https://make.fun/c/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

## How it works

`main.ts` is plain JavaScript run by Node 22 as `node main.ts`, standard
library only. It makes one pass over the raw input buffer:

- No string is allocated per token and no regular expression runs; a
  word is a maximal run of bytes in `[97, 122]`, everything else is a
  separator (spaces, tabs, LFs, CRs, in any runs, at either end).
- Words of at most three letters index a direct table by base-26 code
  (26 + 26^2 + 26^3 slots).
- Longer words go into an open-addressing hash table presized from the
  file size. Entries intern only `(start, length, count, hash)` into
  the input buffer, and a probe hit always compares the full word
  bytes (four at a time) before counting, so hash collisions can never
  merge two different words and words thousands of letters long are
  handled exactly.
- The answer is a partial selection over the distinct words keeping
  the best ten, ties at the tenth place broken by exact byte-order
  comparison (a word that prefixes another comes first), never by
  arrival order. Fewer than ten distinct words outputs all of them.

## Local verification

Checked against a naive split-and-Map oracle on the public sample, a
reconstruction of the second public example, edge cases (empty input,
whitespace only, single word without trailing newline, prefix-order
ties, `constructor`, 3,000-letter shared-prefix words, counts past
65,535), six synthetic regimes mirroring the hidden tests (tiny
vocabulary with huge counts, prose-like Zipf, almost-all-distinct,
all-tied, long shared-prefix words, 1-2 letter words), and 60 fuzz
trials; two runs on the same input are byte-identical. In-process core
time across the six regimes totalled about 56 ms, against about
395 ms for the naive baseline and about 230 ms for a latin1
split-and-Map reference shape.

## License

MIT. See [LICENSE](LICENSE).

Built for make.fun: https://make.fun/c/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?ref=h379tqrk
