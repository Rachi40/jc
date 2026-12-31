syslog-bsd: read the ISO dates that rsyslog writes on Debian and Ubuntu

## What does this change?

On Debian 12 and Ubuntu 24.04, `rsyslog` writes dates like `2026-12-30T23:43:32.988688+00:00` to `/var/log/syslog`, `auth.log` and so on. The `syslog-bsd` and `syslog-bsd-s` parsers only know `Dec 30 23:43:32`, so every line of these files is unparsable:

```
$ tail -1 /var/log/syslog | jc --syslog-bsd
jc:  Warning - Unparsable line found: 2026-12-30T23:43:32.988688+00:00 vm myapp: hello world
[{"unparsable":"2026-12-30T23:43:32.988688+00:00 vm myapp: hello world"}]
```

Now:

```json
[{"priority":null,"date":"2026-12-30T23:43:32.988688+00:00","hostname":"vm","tag":"myapp","content":"hello world"}]
```

The rest of the line has the same layout as before, so only the date is new. Offsets can be `+01:00`, `+0100` (`journalctl -o short-iso`) or `Z`. A date without an offset stays unparsable. The result for lines that were parsed before doesn't change.

## Real command output

- Command: `cat /var/log/syslog`
- Tool version: rsyslogd 8.2312.0
- OS and version: Ubuntu 24.04.5 LTS

```
2026-12-30T23:43:31.984670+00:00 vm rsyslogd: [origin software="rsyslogd" swVersion="8.2312.0" x-pid="25032" x-info="https://www.rsyslog.com"] start
2026-12-30T23:43:32.988688+00:00 vm myapp: hello world
2026-12-30T23:43:32.993910+00:00 vm kernel[77]: [ 12.3] eth0: up
```

The full file and two lines of `auth.log` are a new fixture. `rsyslogd` wrote the files with its default configuration; I sent the messages with `logger`, except for its own three.

## Checklist

- [x] The base branch is `dev`, and the problem still happens there
- [x] A real tool, version, locale or option prints this output
- [x] New fixtures are real output, or I say above which ones are not
- [x] I added or updated tests, and `./runtests.sh` passes
- [x] If the parser's behavior changes, its version is 0.1 higher than in the last release
- [x] I left out generated files (`README.md`, `docs/`, `man/`, `completions/`, `llms-full.txt`)

Assisted by Claude Code
