# xegap

xegap handles subject summary for email addresses and headers with no configuration and no third-party packages.

xegap - subject summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/wa-ba/releases) and [wiki](https://github.com/gomyx/wa-ba/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/wa-ba
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xegap sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted.

## Sample output

```
xegap [note] address #1: plus addressing (user+tag) is supported by many providers bu
xegap [note] address #2: the local part is case-sensitive by spec but almost never in
xegap [repair] address #3: a valid syntax says nothing about whether the mailbox exists
xegap [pass] address #4: header lines must be folded under 998 characters
xegap [note] address #5: internationalized addresses need SMTPUTF8 support end to end
xegap [note] address #6: display names with commas must be quoted
xegap [pass] address #7: plus addressing (user+tag) is supported by many providers bu
xegap [note] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
