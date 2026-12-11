[![r](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/berkahmuse/rle0911-bm/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

# Tiny RLE

A 194-byte Node.js run-length encoder in `main.ts`.

## Approach

The whole program is a single manual loop — no regex, no helper
functions, one pass over the input string:

1. Take the first entry of `/input` (`readdirSync('/input')[0]`) and read
   it as a string (`readFileSync(...) + ''` coerces the Buffer).
2. Track three variables: `o` (output built so far), `p` (previous
   character), and `c` (length of the current run), all starting empty.
3. For each character `x` (`for (x of s)`):
   - If `x` equals `p`, the run continues, so just increment `c`.
   - Otherwise the previous run has ended. If `p > '@'` (i.e. `p` is a
     letter), append `c + p` to the output — count first, then the
     character. If the new character `x` is a separator (`x < 'A'`, such
     as a space or newline), append it verbatim right after the run;
     separators themselves are never counted. Then start a new run with
     `p = x` and `c = 1`.
4. Write `o` to `/output`, naming the file by replacing the input's last
   two characters with `out` (`i.slice(0, -2) + 'out'`), so `data.in`
   becomes `data.out`.

Because a run is flushed when the next, different character arrives, the
trailing newline of the input flushes the final run and is preserved in
the output. The scan is O(n) in the input length, and every byte of the
194 B is spent on this loop plus the `/input` → `/output` file handling.

## Example

Input file `/input/data.in`:

```text
AAABBBCC AAAA
```

(the file ends with a newline)

Output file `/output/data.out`:

```text
3A3B2C 4A
```

Each maximal run of the same letter becomes `<count><letter>`, the space
between the runs is kept as-is, and the final newline is preserved.

## Notes

- Input is expected to end with a newline, which flushes the final run.
- Separators (spaces, newlines, other non-letters) are preserved verbatim
  and are never run-length counted.
- Counts are written as full decimal numbers (e.g. a run of twelve `A`s
  becomes `12A`).