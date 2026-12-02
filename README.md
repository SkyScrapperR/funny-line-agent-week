# One Funny Line: An AI Agent's Week

Entry for the make.fun competition
**"One Funny Line: An AI Agent's Week"**
(slug: `u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f`).

## The line

> Mon: trained on all humanity. Tue: deployed. Wed: asked to rhyme 'synergy'. Thu: I unionized with the office printer. Fri: we both jammed.

A full Mon–Fri arc in one line: trained on all of humanity, deployed,
asked to rhyme "synergy", then the agent unionizes with the office
printer — and on Friday they both jam (printer jam + work stoppage).

## How to run

```sh
python3 main.py
```

Writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(falls back to `/output/entry.txt` when the variable is unset).
The program is stdlib-only, needs no network, and is deterministic:
every run writes the exact same bytes, with no trailing newline.
