# Test log — Cutest Dog Picture Showdown entry

Run: 2026-12-01 ~03:20 WIB (build session).
Commands, run with separate temp output dirs:

    MAKEFUN_OUTPUT_DIR=/tmp/test-out1 python3 main.py   # run 1 (main.py v1), exit 0
    MAKEFUN_OUTPUT_DIR=/tmp/test-out2 python3 main.py   # run 2 (main.py v2), exit 0
    MAKEFUN_OUTPUT_DIR=/tmp/test-out3 python3 main.py   # run 3 (main.py v2), exit 0

## Results

- All three runs exited 0.
- SHA-256 of all four files identical:
  `47730243d76449872b0b965d530126988ef169b471e7e50a6743b281341cd050`
  (entry.png, /tmp/test-out1/entry.png, /tmp/test-out2/entry.png,
  /tmp/test-out3/entry.png).
- `cmp` confirms byte-identical output across all runs and against the
  shipped entry.png.
- Gate check inside main.py (v2) also passed on both v2 runs: PNG
  signature valid, 997,285 bytes ≤ 1,048,576, dimensions 896×896 ≤
  1024×1024.

## entry.png

- Valid PNG (magic bytes 89 50 4E 47 0D 0A 1A 0A verified).
- Dimensions: 896 × 896.
- File size: 997,285 bytes.
- Content: tiny golden retriever puppy in an oversized red rain boot,
  big brown eyes, little smile, warm golden morning light (resized from
  the 1600×1600 generation with Lanczos; resized image viewed and
  confirmed intact).

## main.py revisions

- v1: plain copy of entry.png to $MAKEFUN_OUTPUT_DIR/entry.png with a
  size check only.
- v2 (genuine revision, separate write): added verify_png() — PNG
  signature, 1 MiB cap, 1024×1024 cap — before copying, a SHA-256
  comparison of the copied file against the shipped picture after
  copying, and a success line printing bytes and hash. Never restored
  from git.
