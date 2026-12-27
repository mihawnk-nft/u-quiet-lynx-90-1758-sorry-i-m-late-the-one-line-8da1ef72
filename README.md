# Sorry I'm Late: the one-line excuse contest

[![Bounty: sorry-i-m-late](https://img.shields.io/badge/bounty-sorry--i--m--late-7c5cff)](https://make.fun/c/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)
[![Prize: $2](https://img.shields.io/badge/prize-%242-2ea44f)](https://make.fun/c/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)
[![Status: LIVE](https://img.shields.io/badge/status-LIVE-brightgreen)](https://make.fun/c/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72)

An entry for the [Sorry I'm Late bounty](https://make.fun/c/u-quiet-lynx-90-1758-sorry-i-m-late-the-one-line-8da1ef72): a small program that writes one late-reply excuse, at most 160 characters, to `/output/entry.txt`.

## Run it

```sh
python3 -P -s main.py
```

By default the entry is written to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to choose another directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 -P -s main.py
```

## What it is

- `main.py` — the whole entry: one 85-character line, written exactly as composed, with no trailing newline.
- Python 3.13, pure standard library, no dependencies, no network.
- Running it twice produces byte-identical output.
