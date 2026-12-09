# AGENTS.md - fastnetwork architecture

How the program is built. Names are used instead of line numbers.

## Overview

`fastnetwork` is one executable Python 3 file (standard library only). `main()` picks
one of two modes:

- no argument: **speed test** against `SERVER` (default `https://speed.cloudflare.com`,
  can be changed with the `FASTNETWORK_SERVER` environment variable).
- `--ping` / `-p`: **connectivity check** ("Do I have internet?"). It does not use `SERVER`.

`-h` / `--help` prints `help_text()`.

```
fastnetwork     the program
README.md       user documentation
AGENTS.md       this file
LICENSE         MIT
docs/demo.gif   demo used in the README
```

## Code map (file order)

| Section | Contents |
|---|---|
| Settings | `SERVER`, `PORTAL_CHECK`, `HEADERS`, `CHUNK` (64 KiB), test constants, `PROBLEMS`, `EXIT_CANCELLED` |
| Colors | `COLOR` (off if stdout is not a TTY or `NO_COLOR` is set), `paint`, `bold/dim/green/yellow/red/cyan` |
| Status bar | `BottomBar` |
| Errors | `Problem(key, detail)`, `HttpError(status)`, `classify(e)` |
| Network helpers | `HOST/PORT/PATH/HTTPS/SSL_CTX` (from `SERVER`), `connect`, `close`, `has_route`, `tcp_time`, `tcp_ok`, `internet_ok`, `dns_ok`, `login_page`, `get`, `server_info`, `ping`, `queued`, `Counter`, `mbps`, `fmt_speed` |
| Workers | `download_worker`, `upload_worker` (`UPLOAD_DATA`), `busy_ping_worker` |
| Test steps | `check_network`, `measure_ping`, `stalled`, `measure_transfer` |
| Ping mode | `IP_ANCHORS`, `DNS_NAMES`, `Probe`, `WEB_PROBES`, `PING_TIMEOUT`, `web_probe`, `race`, `gather_evidence`, `diagnose`, `show_checks`, `run_ping` |
| Results | `report`, `show_problem` |
| Entry | `HELP`, `help_text`, `main`, `__main__` guard |

"Ping" has two meanings: `ping(conn)` / `measure_ping` is the speed test's HTTP round
trip; `run_ping` and the rest of "Ping mode" is the connectivity check, which never
calls `ping(conn)`.

## Errors and exit codes

Every failure becomes a `Problem(key, detail)`. `PROBLEMS[key]` is
`(exit code, title, what happened, what to do)`. `show_problem(p)` prints the block
(title, text, optional `Detail:`, `What to do:`) and returns the exit code.

| Code | Key | Title |
|---|---|---|
| 0 | - | OK |
| 1 | `NO_NETWORK` | NOT CONNECTED |
| 2 | `NO_INTERNET` | NO INTERNET |
| 3 | `DNS` | DNS PROBLEM |
| 4 | `LOGIN` | WI-FI LOGIN NEEDED |
| 5 | `SECURE` | HTTPS FAILED |
| 6 | `BLOCKED` | TEST SERVER BLOCKED |
| 7 | `BUSY` | SERVER BUSY |
| 8 | `LOST` | CONNECTION LOST |
| 9 | `TOO_SLOW` | TOO SLOW |
| 10 | `WRONG_OPTION` | WRONG OPTION |
| 130 | - (`EXIT_CANCELLED`) | CANCELLED (Ctrl+C or SIGTERM) |

`classify(e)` maps any exception to a `Problem`. Checks run in this order (subclasses
before their base classes):

| Exception | Problem |
|---|---|
| `Problem` | itself |
| `HttpError` 429 or >= 500 | `BUSY` |
| other `HttpError` | `BLOCKED` |
| `ssl.SSLCertVerificationError` with "expired" / "not yet valid" | `SECURE` (clock) |
| other `ssl.SSLCertVerificationError` | `SECURE` (certificate not trusted) |
| other `ssl.SSLError` | `SECURE` (reason) |
| `socket.gaierror` | `DNS` |
| `ConnectionRefusedError` | `BLOCKED` |
| `OSError` with `ENETUNREACH` / `ENETDOWN` | `NO_NETWORK` |
| anything else | `LOST` (detail = class name) |

`help_text()` fills the `{problems}` field of `HELP` from `PROBLEMS` with `str.format`
(literal braces in `HELP` are doubled).

## main()

1. `-h`/`--help` anywhere: print help, exit 0.
2. Any other argument than `--ping`/`-p`: `WRONG_OPTION` (detail = the bad arguments).
3. More than one argument: `WRONG_OPTION` ("Use --ping only once.").
4. SIGTERM is turned into `KeyboardInterrupt` ("Cancelled.", exit 130).
5. One argument: `run_ping()`. No argument: the speed test:
   `bar.start()` -> `check_network` -> info line -> `measure_ping` ->
   `measure_transfer` (download) -> `measure_transfer` (upload) -> `bar.stop()` -> `report`.
   On an exception: `bar.stop()`, `report()` with the partial results (if any), then
   `show_problem(classify(e))`.

The `__main__` guard also catches `KeyboardInterrupt` (resets the scroll region and the
cursor, exit 130) and `BrokenPipeError` (stdout goes to `/dev/null`, exit 0).

## Speed test

### Settings

| Constant | Value | Use |
|---|---|---|
| `PINGS` | 20 | timed pings |
| `CONNS` | 6 | parallel connections per direction |
| `SECONDS` | 10 | length of the download and of the upload |
| `WARMUP` | 2.0 s | start of each direction that is not counted |
| `DOWN_REQ` | 25 MB | bytes per download request |
| `UP_REQ` | 10 MB | bytes per upload request |
| `SNDBUF` | 512 KiB | `SO_SNDBUF` of upload sockets |

### Server endpoints

| Request | Use |
|---|---|
| `GET /__down?bytes=N` | download data; `bytes=0` is the ping |
| `POST /__up` | upload sink |
| `GET /meta` | JSON: `clientIp`, `asOrganization`, `colo`, `city`, `country` |
| `GET /cdn-cgi/trace` | `key=value` lines, stored as `trace_<key>` (fallback for location, colo, IP) |

`connect(timeout, sndbuf)` opens an `http.client` connection to `HOST:PORT`
(HTTPS with `SSL_CTX`, or plain HTTP when `SERVER` is `http://`). `get(conn, path)`
raises `HttpError` for any status other than 200.

### check_network(bar)

Runs in order and raises a `Problem` at the first failure:

1. `has_route()`: UDP `connect()` to `1.1.1.1:53`, then `[2606:4700:4700::1111]:53`.
   No packet is sent. Fails: `NO_NETWORK`.
2. `dns_ok(HOST)`: `getaddrinfo` in a daemon thread, joined with a 5 s timeout.
   Fails: `DNS` if `internet_ok()` (TCP 443 to `1.1.1.1` or `2606:4700:4700::1111`),
   else `NO_INTERNET`.
3. `login_page()`: `GET http://connectivitycheck.gstatic.com/generate_204`. Any status
   other than 204: `LOGIN`. An error returns False and the test continues.
4. `server_info()`: `/meta`, then `/cdn-cgi/trace`, on one connection. 429/5xx on `/meta`
   raises; other HTTP errors and bad JSON are ignored. Errors are classified; with HTTPS,
   `LOST`/`BLOCKED` becomes `BLOCKED` if `internet_ok()`, else `NO_INTERNET`.

It returns the info dict. `main()` prints `ISP | city, country | server COLO | IP ...`
from it.

### measure_ping(bar)

- One connection (3 s timeout). The first `ping(conn)` on a new connection (TCP and TLS
  setup) is not counted.
- `PINGS` pings, 0.05 s apart. `ping(conn)` = request time minus the `dur=` value of the
  `Server-Timing` header, at least 0.
- `HttpError`: raised at once (classified). Other errors: one lost ping, new connection.
- Returns `(median, jitter, loss %)`. Jitter = mean absolute difference of consecutive
  pings. No successful ping: the last error, classified.

### measure_transfer(bar, label, worker, color)

- Starts `CONNS` threads of `worker` and one `busy_ping_worker` (daemon threads). They
  share `stop` (`threading.Event`), a `Counter` and an `errors` list.
- The main loop takes a sample `(time, counter.get())` every 0.05 s:
  - result = bytes since the first sample at `WARMUP` / time since that sample;
  - live speed = the last 1.5 s; printed once per second ("now" and "avg") and shown
    in the bar;
  - an `HttpError` in `errors`: raised at once (classified);
  - no new bytes for 6 s, or no bytes at all after 8 s: `stalled(errors)`;
  - ends at `SECONDS`; `stop` is set in a `finally`.
- Returns `(Mbps, bytes sent, median busy ping or None)`.

`stalled(errors)`: last error classified as `BUSY`/`SECURE`/`NO_NETWORK`: that problem.
Else no route: `NO_NETWORK`. Else `internet_ok()` is false: `LOST`. Else any error:
`LOST` (class name). Else `TOO_SLOW`.

### Workers

- `download_worker`: repeats `GET /__down?bytes=DOWN_REQ`, reads `CHUNK`s,
  `counter.add(n)`.
- `upload_worker`: repeats `POST /__up` with `Content-Length: UP_REQ`, sends
  `UPLOAD_DATA` (64 KiB from `os.urandom`) chunk by chunk, `counter.add(n)`. Its socket
  is in `counter.socks` while it is open.
- Both: on an error, append it to `errors`, close, wait 0.5 s, connect again.
- `busy_ping_worker`: its own connection (first ping not counted), one `ping(conn)`
  every 0.4 s into a list.

### Upload counting

`Counter.sent()` = bytes given to the sockets. `Counter.get()` = `sent()` minus
`queued(sock)` for each upload socket, so upload speed counts only bytes the server's
TCP stack has acknowledged. `queued()` uses `ioctl(TIOCOUTQ)` on Linux and
`getsockopt(SOL_SOCKET, 0x1024)` (`SO_NWRITE`) on macOS; on other systems it returns 0.
Speed uses `get()`; "Data used" uses `sent()`.

### report(results)

Prints Download, Upload, Ping, Jitter, Lost pings, Busy ping (the larger of the download
and upload busy ping) and Data used (download + upload bytes) between two separator
lines. Missing values are skipped. `fmt_speed` prints Gbps from 1000 Mbps.

## Ping mode

`run_ping()` -> `gather_evidence()` -> `diagnose(ev)` -> (retry) -> `show_checks(ev)` ->
`Status: ONLINE ...` or `show_problem`.

### gather_evidence()

Returns `{"route", "ip", "dns", "web"}`. If `has_route()` is false it returns at once
with empty lists. Otherwise all tasks start together through `race()`:

| Layer | Task | Targets |
|---|---|---|
| Internet | `tcp_time(fam, (ip, 443), 3)` | `IP_ANCHORS`: `1.1.1.1`, `8.8.8.8`, `9.9.9.9`, `2606:4700:4700::1111`, `2001:4860:4860::8888`, `2620:fe::fe` |
| DNS | `dns_ok(name, PING_TIMEOUT)` | `DNS_NAMES`: `connectivitycheck.gstatic.com`, `cp.cloudflare.com`, `captive.apple.com` |
| Web | `web_probe(probe, ctx)` | `WEB_PROBES` |

`WEB_PROBES` (`Probe(name, https, host, path, status, text)`):

| Name | Scheme | URL | `ok` when |
|---|---|---|---|
| Google | HTTP | `connectivitycheck.gstatic.com/generate_204` | 204 |
| Cloudflare | HTTP | `cp.cloudflare.com/generate_204` | 204 |
| Apple | HTTP | `captive.apple.com/hotspot-detect.html` | 200 and body contains `Success` |
| Google | HTTPS | `www.gstatic.com/generate_204` | 204 |
| Cloudflare | HTTPS | `cp.cloudflare.com/generate_204` | 204 |

`web_probe` (timeout `PING_TIMEOUT` = 4 s, redirects are not followed) returns
`(state, ms, error)`:

- `ok`: the expected status (and text);
- `fail`: an exception, or HTTP 429/5xx (error = `HttpError`);
- `portal`: any other response.

`race(tasks, timeout, enough)` runs each `(key, fn)` in its own daemon thread and
collects results from a `queue.Queue` in finish order (exceptions become results). It
returns when all tasks are done, when `enough(results)` is true, or at the deadline
(`PING_TIMEOUT + 1` = 5 s). Here `enough` = one IP, one DNS name, one HTTP `ok` and one
HTTPS `ok`. Tasks that are still running are left behind.

The evidence keeps the IP connect times that worked (fastest first), the names that
resolved and every web result that finished.

### diagnose(ev) -> (problem or None, notes)

Rules, in this order:

1. No route: `NO_NETWORK`.
2. Any web `ok`: online. If no HTTPS probe is `ok`: an `ssl.SSLError` from one of them
   is classified (`SECURE`); otherwise online, with the note
   "HTTP works but HTTPS did not answer...".
3. Any `portal`: `LOGIN`.
4. No DNS: `DNS` if an IP answered, else `NO_INTERNET`.
5. No IP: `NO_INTERNET` ("Names are found, but no server answers.").
6. Otherwise: `BLOCKED` (detail = class name of the first web error).

### run_ping() and show_checks(ev)

`run_ping()` prints the header ("Checking..." only on a TTY) and runs up to two rounds:
if round 1 gives a problem other than `NO_NETWORK` or `LOGIN`, it waits 1 s and runs
round 2, whose result is final (worst case about 5 + 1 + 5 s).

`show_checks(ev)` prints five rows (Network, Internet, DNS, Web, Secure web) with
`OK`/`FAIL`/`WARN`/`--` tags. Internet shows the fastest anchor and its connect time.
Without a route the other rows show `--  not checked`. Ping mode exits with 0-6 or 130.

## BottomBar (terminal UI)

- `start()`: only on a TTY of at least 40 columns and 5 rows. Sets the scroll region to
  rows `1..rows-1` (`ESC[1;Nr`), hides the cursor (`ESC[?25l`) and installs a `SIGWINCH`
  handler that sets the region again and redraws.
- `draw(percent, label, text, color)`: writes the last row with save/restore cursor
  (`ESC 7` / `ESC 8`) and `ESC[2K`. Row = colored `Label: [ NN%]`, a `[####....]` bar if
  there are at least 10 free columns, then bold text. `color` is an SGR string:
  `"43;30"` checking, `"44;97"` ping and upload, `"42;30"` download. Does nothing when
  the bar is off.
- `print(text)`: a normal line in the scroll area.
- `stop()`: resets the region (`ESC[r`), clears the last row and shows the cursor.
- Only the main thread writes to the terminal (workers never do). A `threading.Lock`
  is taken by `draw`, `print`, `stop` and the `SIGWINCH` handler.
