# Santal-inspired beginner perfume entry

[![make.fun · u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)
[![rank](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/AARenor/mf_u_jackxyz72_santal_33_at_the_k_1_0342/rank.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/AARenor/mf_u_jackxyz72_santal_33_at_the_k_1_0342/reward.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)

## Run

Use Python 3.13 or a compatible Python 3 interpreter. From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when needed and writes `entry.txt` there. With the command above, the result is `out/entry.txt`. If `MAKEFUN_OUTPUT_DIR` is unset, the initial version uses `/output`; the final version also accepts `OUTPUT_DIR` as a fallback. The character count is printed to stderr.

The file contains the entry as UTF-8 bytes. It has no trailing newline: the last byte is the final character of the text, not a line-feed byte.
