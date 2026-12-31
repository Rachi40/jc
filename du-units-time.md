du: support sizes with a unit (du -h) and dates (du --time)

## What does this change?

`du -h` loses the unit, so 12K and 12G are both `12`. With a decimal comma, `1,2G` is `12`, too. The documentation says that `-h` is not supported, but people run into it (#239, #312). And `du --time` puts the date into the name:

```
$ du -h --time apache2 | jc --du
[{"size":24,"name":"2026-12-30 23:43\tapache2/conf-available"}, ...]
```

Now:

```json
[{"size":24,"size_bytes":24576,"date":"2026-12-30 23:43","epoch":1798702980,"epoch_utc":null,"name":"apache2/conf-available"}, ...]
```

- `size_bytes` is the same field as in the `ls` parser for `ls -lh`. It only exists if a size in the listing has a unit. `size` stays the number before the unit, and is `1` for `1,2G`.
- `date`, `epoch` and `epoch_utc` are the same fields as in the `ls` parser. They only exist if every line has a date, since a file name can contain a tab. The `long-iso` (default), `full-iso` and `iso` styles are supported. With a custom `+FORMAT` the output is as before.

The output of plain `du` doesn't change. With `--si`, `size_bytes` is too high for M and larger, because `du` prints the same letters as for `-h`. This is in the documentation, as it is for `ls`.

## Real command output

- Command: `du -h --time apache2` in `/etc`
- Tool version: du (GNU coreutils) 9.4
- OS and version: Ubuntu 24.04.5 LTS

```
24K	2026-12-30 23:43	apache2/conf-available
4.0K	2026-12-30 23:43	apache2/mods-enabled
692K	2026-12-30 23:43	apache2
```

The full output is a new fixture, with a second one from `du -a --time --time-style=full-iso apt`. The sizes in the unit tests are written by hand after the output of `-h`, `--si` and `-B`; the ones with a comma follow #239.

## Checklist

- [x] The base branch is `dev`, and the problem still happens there
- [x] A real tool, version, locale or option prints this output
- [x] New fixtures are real output, or I say above which ones are not
- [x] I added or updated tests, and `./runtests.sh` passes
- [x] If the parser's behavior changes, its version is 0.1 higher than in the last release
- [x] I left out generated files (`README.md`, `docs/`, `man/`, `completions/`, `llms-full.txt`)

Assisted by Claude Code
