# Fastest Top-10 Word Counter

Entry for the make.fun bounty `u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4`.

`main.ts` (Node 22) reads the single test file in `/input` (`<id>.in`) and
writes the 10 most frequent words to `/output/<id>.out`, one `word count`
line each — count descending, ties by word in byte order.

Method: one pass over the input bytes with an open-addressing hash table in
typed arrays. No string is materialised per word occurrence; each distinct
word is stored as (hash, offset, length, count) into the input buffer.
Words are ASCII letter runs, compared case-insensitively.

Local check: `node cli/makefun.mjs grade-local --kit <kit> --bot <repo>`
from the bounty kit, or run `main.ts` directly with the mount variables:
`MAKEFUN_INPUT_DIR=<input-dir> MAKEFUN_OUTPUT_DIR=<output-dir> node main.ts`.
