clf: read lines that start with the virtual host (other_vhosts_access.log)

## What does this change?

Apache on Debian and Ubuntu writes requests to `/var/log/apache2/other_vhosts_access.log` if a site has no log of its own. That file has the `vhost_combined` format, which is the combined format with the virtual host and its port in front. Every line of it is unparsable with `clf` and `clf-s`.

The lines are now parsed, with two new fields:

```json
{"virtual_host":"blog.example.org","port":80,"host":"127.0.0.1","ident":null, ... "status":200, ...}
```

The fields only exist if the line starts with them, so the output for other logs doesn't change. A client address with a colon (`2001:db8::1`, or `203.0.113.9:5678`) is still the `host`.

One line in the existing `authuser_space` tests has this format and was expected to be unparsable. I changed that expectation. The other lines with extra columns in front stay unparsable.

## Real command output

- Command: `cat /var/log/apache2/other_vhosts_access.log`
- Tool version: Apache/2.4.58
- OS and version: Ubuntu 24.04.5 LTS

```
blog.example.org:80 127.0.0.1 - - [30/Dec/2026:23:43:35 +0000] "GET /?q=1 HTTP/1.1" 200 10926 "-" "curl/8.5.0"
blog.example.org:80 127.0.0.1 - - [30/Dec/2026:23:43:35 +0000] "GET /none HTTP/1.1" 404 439 "http://example.com/a" "My \"agent\""
shop.example.com:80 127.0.0.1 - - [30/Dec/2026:23:43:35 +0000] "GET /x HTTP/1.1" 404 434 "-" "curl/8.5.0"
```

This is the new fixture, from a local server with two test sites.

## Checklist

- [x] The base branch is `dev`, and the problem still happens there
- [x] A real tool, version, locale or option prints this output
- [x] New fixtures are real output, or I say above which ones are not
- [x] I added or updated tests, and `./runtests.sh` passes
- [x] If the parser's behavior changes, its version is 0.1 higher than in the last release
- [x] I left out generated files (`README.md`, `docs/`, `man/`, `completions/`, `llms-full.txt`)

Assisted by Claude Code
