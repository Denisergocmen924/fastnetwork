# AGENTS.md - fastnetwork knowledge base

Read this file once and you have the full picture of the project. It is written
for AI assistants and coding agents (any vendor). It describes what exists,
why it was built that way, and what to keep in sync when changing it.
Facts here were checked against the code. Function names are used instead of line
numbers, because line numbers drift. If this file and the code disagree, the code
wins; then fix this file.

---

## 1. Identity

- **Name:** fastnetwork. **License:** MIT. **Repo:** github.com/Denisergocmen924/fastnetwork
- **What it is:** a terminal internet tool, a single Python 3 file, standard library only.
- **Two jobs:**
  1. `fastnetwork` / `fastnetwork --mobile`: a speed test that also **explains why the
     network is bad** (bufferbloat, jitter, loss, login pages, DNS, blocked servers) and
     says what works on it (video calls, 4K, games...).
  2. `fastnetwork --ping`: answers only **"Do I have internet?"**, usually in under 1 second
     when online (up to 11 s when there is a problem), and says where it stops when the
     answer is no.
- **Target user:** a normal person on shared Wi-Fi (cafe, hotel, co-working) asking
  "Can I work here?". Not a network engineer. All user-facing text is plain English.
- **Not affiliated** with Cloudflare, Google, Apple or Ookla. Does not use fast.com.

## 2. Hard rules (do not break)

1. **One file, no dependencies.** Everything lives in `fastnetwork` (no `.py` extension,
   executable, `#!/usr/bin/env python3`). Standard library only. README "Contributing"
   states this as a rule.
2. **Python 3.7+ compatible.** No walrus operator, no `match`, no `X | Y` type syntax,
   no `str.removeprefix`. Nested f-strings must use different quote types
   (see `report`, e.g. `f"{bold(f'{x:>11}')}"`).
3. **Plain, simple English** for every message. Short sentences. Say what happened and
   what to do.
4. **Same test every time**, so results are comparable between places. Do not add
   knobs to the speed test. README: "There are no other options."
5. **Never print a stack trace** to the user. Every failure becomes a `Problem` with a
   message, a tip and a fixed exit code.
6. **Colors and the status bar turn off** when stdout is not a terminal, or `NO_COLOR` is set.
7. Exit codes are a public contract (people use them in scripts). Do not renumber.
8. Keep README.md, the `HELP` text, and `PROBLEMS` consistent (see section 12).
9. Git: the owner asked that **AI must not be added as co-author/contributor** in commits.
   Do not add `Co-Authored-By` or similar AI attribution trailers.
10. Do not run `python -m py_compile fastnetwork` and leave the result: it creates a
    `__pycache__/` folder in the repo. Delete it, never commit it.

## 3. Repository layout

```
fastnetwork        the whole program (executable Python file, ~1070 lines)
README.md          user documentation (English)
AGENTS.md          this file (AI knowledge base)
LICENSE            MIT
docs/demo.gif      terminal demo used in the README
```

There is no test suite, no build system, no package metadata, no CI. Installation is
copying the file to `/usr/local/bin/fastnetwork`.

## 4. Command line

| Invocation | Behavior |
|---|---|
| `fastnetwork` | normal speed test, about 25 s |
| `fastnetwork --mobile` or `-m` | small test, up to about 13 MB |
| `fastnetwork --ping` or `-p` | "do I have internet?" check, usually under 1 s (up to 11 s on problems) |
| `fastnetwork --help` or `-h` | help text (checked first; wins over everything) |

Parsing rules in `main()`, in this order:
1. Any arg equal to `-h`/`--help` -> print `help_text()`, return 0.
2. Any arg not in `{--mobile, -m, --ping, -p}` -> `WRONG_OPTION` (exit 10), detail lists the bad args.
3. `--ping`/`-p` mixed with anything else (even `--ping --ping`) -> `WRONG_OPTION` with
   detail "--ping cannot be used with other options".
4. Otherwise: if `args == ["--ping"]` or `["-p"]` -> `run_ping()`. Else mode is `"mobile"`
   if any args are present (the only remaining arg type is `--mobile`/`-m`), else `"normal"`.

Environment variables:
- `FASTNETWORK_SERVER` - override the speed test base URL (default
  `https://speed.cloudflare.com`). Plain `http://` works too (then `SSL_CTX` is `None`).
  Used by the speed test only. Ping mode has its own fixed probes.
- `NO_COLOR` - disable colors.

## 5. Exit codes (public contract)

| Code | Key | Title | Meaning |
|---|---|---|---|
| 0 | - | OK | finished / online |
| 1 | `NO_NETWORK` | NOT CONNECTED | no route / not connected to any network |
| 2 | `NO_INTERNET` | NO INTERNET | network exists, internet does not |
| 3 | `DNS` | DNS PROBLEM | IP works, names do not resolve |
| 4 | `LOGIN` | WI-FI LOGIN NEEDED | captive portal |
| 5 | `SECURE` | HTTPS FAILED | TLS/certificate failure (wrong clock, or traffic is rewritten) |
| 6 | `BLOCKED` | TEST SERVER BLOCKED | internet works, server/probes unreachable (HTTP 4xx, refused, filtered) |
| 7 | `BUSY` | SERVER BUSY | HTTP 429 or 5xx from the test server |
| 8 | `LOST` | CONNECTION LOST | connection broke mid-test; also the fallback for unknown errors |
| 9 | `TOO_SLOW` | TOO SLOW | almost no data moved; cannot measure |
| 10 | `WRONG_OPTION` | WRONG OPTION | bad command line |
| 130 | - | CANCELLED | Ctrl+C or SIGTERM |

All of them live in the `PROBLEMS` dict as `key: (code, title, what_happened, what_to_do)`.
`EXIT_CANCELLED = 130` is separate. `show_problem(problem)` prints the block and returns
the code. `help_text()` builds the exit-code table of `--help` from `PROBLEMS`
automatically, but `README.md` has its own hand-written copy.

Ping mode can produce: 0, 1, 2, 3, 4, 5, 6, 130 (and 10 for bad options). It never
produces 7, 8, 9.

## 6. Code map (order of sections in the file)

1. **Settings:** `SERVER`, `PORTAL_CHECK`, `HEADERS` (User-Agent `fastnetwork/1.0`),
   `CHUNK = 64 KiB`, `MODES`, `PROBLEMS`, `EXIT_CANCELLED`.
2. **Colors:** `COLOR`, `paint`, `bold/dim/green/yellow/red/cyan`.
3. **`BottomBar`:** fixed status line at the bottom of the terminal.
4. **Errors:** `Problem(key, detail)`, `HttpError(status)`, `classify(exception) -> Problem`.
5. **Network helpers:** `connect`, `close`, `has_route`, `tcp_time`/`tcp_ok`, `internet_ok`,
   `dns_ok`, `login_page`, `get`, `server_info`, `ping`, `queued`, `Counter`, `mbps`, `fmt_speed`.
6. **Workers (threads):** `download_worker`, `upload_worker`, `busy_ping_worker`.
7. **Test steps:** `check_network`, `measure_ping`, `stalled`, `measure_transfer`.
8. **Ping mode:** `IP_ANCHORS`, `DNS_NAMES`, `Probe`, `WEB_PROBES`, `PING_TIMEOUT`,
   `web_probe`, `race`, `gather_evidence`, `diagnose`, `show_checks`, `run_ping`.
9. **Words for results:** `rate`, `rate_down/up/ping/jitter`, `word_color`, `report`, `show_problem`.
10. **`HELP`** string, `help_text()`, `main()`, and the `__main__` guard.

### Naming trap

The word "ping" means two different things:
- **Speed-test ping** (`ping(conn)`, `measure_ping`, the "Ping" result line): an HTTPS
  round trip to `/__down?bytes=0`, in ms.
- **`--ping` mode** (`run_ping`, `gather_evidence`...): the connectivity check. It is not
  related to latency measurement and does not use `ping(conn)`.

## 7. Speed test flow (normal and `--mobile`)

`main()` -> `bar.start()` -> `check_network` -> print server info line -> `measure_ping` ->
`measure_transfer` (download) -> `measure_transfer` (upload) -> `bar.stop()` -> `report`.

### Settings per mode (`MODES`)

| Key | normal | mobile |
|---|---|---|
| pings | 20 | 10 |
| conns (parallel connections) | 6 | 4 |
| seconds (time limit per direction) | 10 | 5 (stops earlier when the cap is reached) |
| warmup (not counted) | 2.0 s | 1.0 s |
| down_cap / up_cap (data limit) | none | 10 MB / 3 MB |
| down_req / up_req (bytes per request) | 25 MB / 10 MB | 1 MB / 0.5 MB |
| sndbuf (socket send buffer) | 512 KiB | 128 KiB |

Mobile mode stops each direction at whichever comes first: `seconds` (5 s) or the data cap.
So it uses up to about 13 MB (10 + 3 download/upload caps). The caps are only reached above
about 16 Mbps down / 5 Mbps up (cap / 5 s); slower lines hit the 5 s limit and use less.
`seconds` is also the scale of the time bar (in capped mode the bar shows the larger of
time and data progress). Normal mode is time-based: about 12.5 MB per 10 Mbps of speed per
direction.

### `check_network(bar)` - sequential diagnosis, returns server info dict

1. `has_route()`: UDP `connect()` (sends nothing) to `1.1.1.1:53`, then IPv6 `2606:4700:4700::1111`. Fail -> `NO_NETWORK`.
2. `dns_ok(HOST)`: `getaddrinfo` in a daemon thread with timeout. Fail -> `DNS` if `internet_ok()` (TCP 443 to Cloudflare by IP) else `NO_INTERNET`.
3. `login_page()`: `GET http://connectivitycheck.gstatic.com/generate_204`; status != 204 -> `LOGIN`. Any error while checking returns False ("cannot tell; continue").
4. `server_info()`: `GET /meta` (JSON: city, country, asOrganization, colo, clientIp...) and `GET /cdn-cgi/trace` (key=value lines, stored as `trace_<key>` with `setdefault`). 429/5xx on `/meta` raises. Errors go through `classify`; if the class is `LOST`/`BLOCKED` and HTTPS is in use, it becomes `BLOCKED` if `internet_ok()` else `NO_INTERNET`.

### `measure_ping(bar, count)`

- Opens a connection, sends one **warm-up** ping (TLS handshake, not counted), then `count` timed pings, 0.05 s apart.
- `ping(conn)` = request time minus the server's own time from the `Server-Timing` header (`dur=`), floored at 0.
- A `HttpError` aborts at once (classified). Other errors count as a lost ping and the connection is reopened.
- Returns `(median ms, jitter ms, loss %)`. Jitter = mean absolute difference between consecutive pings. If no ping succeeded -> classified last error.

### `measure_transfer(bar, label, worker, cfg, cap, color)`

- Starts `conns` worker threads + 1 `busy_ping_worker`, all daemon threads, sharing a `threading.Event` (`stop`), a `Counter`, and an `errors` list.
- Main loop polls every 0.05 s (0.02 s when a data cap exists) and records `(time, bytes)` samples.
- **Warm-up skip:** measurement start = first sample at `el >= warmup` (or, in capped mode, when 25 % of the cap has arrived). Final speed = bytes after start / time after start.
- **Live speed** = last 1.5 s window. Printed once per full second as `now` and `avg`.
- **Stop conditions:** time limit `seconds`; or capped mode when all capped data was sent and has arrived; or an `HttpError` seen in workers (raised immediately, classified); or a stall (`t - last_move > 6`, or zero bytes after `min(seconds, 8)` s) -> `stalled(errors)`.
- **`stalled(errors)`** decides the reason: last error is `BUSY`/`SECURE`/`NO_NETWORK` -> that; no route -> `NO_NETWORK`; `internet_ok()` false -> `LOST`; leftover errors -> `LOST` with type name; else `TOO_SLOW`.
- Returns `(Mbps, bytes_sent, median busy ping or None)`.

### Workers

- `download_worker`: loop of `GET /__down?bytes=<down_req>`, reads 64 KiB chunks, `counter.add(n)`. On error: record, close, wait 0.5 s, reconnect. In capped mode, when the cap is hit it blocks on `stop.wait()` instead of reading more.
- `upload_worker`: `POST /__up` with `Content-Length = up_req`, sends `UPLOAD_DATA` (64 KiB of `os.urandom`) in chunks. Registers its socket in `counter.socks`.
- `busy_ping_worker`: its own connection, a ping every 0.4 s while the transfer runs; results go to a list; the median becomes "busy ping" for that direction.

### Why upload uses socket queue depth

`Counter.get()` returns bytes **really received**: `n - sum(queued(sock))`. `queued()` asks the OS how many bytes are still in the send queue: Linux `ioctl(TIOCOUTQ)`, macOS `SO_NWRITE` (`0x1024`). Without this, big socket buffers would make upload look faster than reality. On other platforms (Windows) `queued()` returns 0, so upload is likely **overstated** there. This is a known limitation. `sndbuf` (smaller in mobile mode) limits how much can sit in the queue.

### `report(results, mode, info)`

Prints the summary. Rating helpers use `rate(value, steps, words)`:

| Metric | Steps -> words |
|---|---|
| Download Mbps | <1 Very slow, <5 Slow, <25 OK, <100 Fast, else Very fast |
| Upload Mbps | <1 Very slow, <3 Slow, <10 OK, <50 Fast, else Very fast |
| Ping ms | <20 Excellent, <50 Good, <100 OK, <200 High, else Very high |
| Jitter ms | <10 Stable, <30 A little unstable, else Unstable |

`busy` = max of busy ping during download and during upload. `bloat = busy - ping`.

"What works here" checks (`checks` list in `report`):
- Web, email, music: `dl >= 1`
- HD video: `dl >= 5`
- 4K video: `dl >= 25`
- Video calls: `dl >= 3 and ul >= 1.5 and ping < 150 and jitter < 30 and loss < 5`
- Online games: `dl >= 3 and ping < 60 and jitter < 20 and loss == 0 and bloat < 100`
- Sending big files: `ul >= 10`

Status: EXCELLENT = games and 4K; GOOD = video calls and HD; BASIC = web works; else POOR.
Warning notes (`!`): lost pings > 0, jitter >= 30, bloat >= 100, ping >= 150, VPN suspected
(`trace_warp != "off"` or ASN org contains "cloudflare"), mobile mode is less exact.
If the test failed half-way, `main()` still calls `report()` with the partial results (it
returns early when download, upload or ping is missing), then prints the problem.

## 8. `--ping` mode: "Do I have internet?"

Goal: a fast, reliable yes/no with a reason. It does **not** measure speed or latency
quality. It does not use the speed test server.

### Architecture: collect evidence in parallel, then decide

`run_ping()` -> `gather_evidence()` -> `diagnose(ev)` -> `show_checks(ev)` -> verdict.

**Layers (all asked at the same time via `race()`):**

| Layer | Task | Constants |
|---|---|---|
| Network | `has_route()` (no packet). If false, nothing else runs | - |
| Internet | `tcp_time(fam, (ip, 443), 3)` for each anchor, no DNS needed | `IP_ANCHORS`: `1.1.1.1`, `8.8.8.8`, `9.9.9.9`, `2606:4700:4700::1111`, `2001:4860:4860::8888`, `2620:fe::fe` |
| DNS | `dns_ok(host, 4)` | `DNS_NAMES`: `connectivitycheck.gstatic.com`, `cp.cloudflare.com`, `captive.apple.com` |
| Web | `web_probe(probe, ctx)` | `WEB_PROBES` (below) |

`WEB_PROBES` (named tuple `Probe(name, https, host, path, status, text)`):

| Name | Scheme | URL | Pass when |
|---|---|---|---|
| Google | HTTP | `connectivitycheck.gstatic.com/generate_204` | status 204 |
| Cloudflare | HTTP | `cp.cloudflare.com/generate_204` | status 204 |
| Apple | HTTP | `captive.apple.com/hotspot-detect.html` | status 200 and body contains `Success` |
| Google | HTTPS | `www.gstatic.com/generate_204` | status 204 |
| Cloudflare | HTTPS | `cp.cloudflare.com/generate_204` | status 204 |

These are the endpoints operating systems use for captive-portal detection. They
were checked to answer as above. They are three different companies on purpose:
one blocked or broken company must not cause a false "offline". They are also not
a formal API; if one changes, update `WEB_PROBES` (see Limitations).

TCP 443 is used, not ICMP: ICMP is often blocked on public networks and may need root.

**`web_probe` returns `(state, ms, error)`:**
- `"ok"`: exact expected answer.
- `"portal"`: any other answer (redirect, 200 with other content, 4xx). This is what a login page looks like.
- `"fail"`: exception, or HTTP 429/5xx (the server's own problem is NOT treated as a login page; error is an `HttpError`).
- Redirects are not followed (`http.client` does not), which is what makes portals visible.

**`race(tasks, timeout, enough)`:** runs each `(key, fn)` task in its own daemon thread, collects
`(key, result)` from a queue in finish order, stops when `enough(results)` is true or the
deadline passes. Tasks never crash it (exceptions become results). The deadline is
`PING_TIMEOUT + 1` = 5 s. In `gather_evidence`, `enough` is true when each of 4 things
has a good answer: an IP, a DNS name, an HTTP page, an HTTPS page. So the happy path
returns immediately (about 0.15 s) and does not wait for slow or blocked probes.

**`diagnose(ev)` -> `(problem or None, notes)`, decision order matters:**
1. No route -> `NO_NETWORK`.
2. **Any web probe `ok` -> online.** It is the strongest proof; nothing else can fake it.
   - But if no HTTPS probe is ok and one of them raised an `ssl.SSLError` -> classified (-> `SECURE`, exit 5; wrong clock or traffic rewriting).
   - If no HTTPS ok but no SSL error -> still online, with the note "HTTP works but HTTPS did not answer...".
3. Any probe `portal` (and none ok) -> `LOGIN`.
4. Nothing answered: no DNS -> `DNS` if any IP anchor worked, else `NO_INTERNET`.
5. DNS ok but no IP -> `NO_INTERNET` ("Names are found, but no server answers.").
6. DNS ok and IP ok, web dead -> `BLOCKED` (detail = exception class name).

Why portal is checked before the IP/DNS layers: portals often drop IP traffic but hijack DNS and
answer HTTP with a login page. Looking at IP first would wrongly say "no internet".

**Retry:** in `run_ping`, if the first round gives a problem other than `NO_NETWORK`/`LOGIN`,
wait 1 s and gather again; the second round's result is final. Online or those two cases stop at once.

**Timing** (measured on Linux, wall time including Python start-up): online about 0.2-0.35 s;
no route instant; `LOGIN` up to about 5 s (one round: `race` waits for the other tasks or the
5 s deadline); other problems up to about 11 s (5 s round + 1 s pause + 5 s round). The
failure times were measured with the scenario method of section 13 (hanging DNS/TCP/web
tasks). `HELP` and README say "usually under 1 second when online, up to 11 seconds when
there is a problem"; keep them in sync if `PING_TIMEOUT`, the `race` deadline or the retry change.

**Output:** 5 rows (Network, Internet, DNS, Web, Secure web) with `OK`/`FAIL`/`WARN`/`--`
tags, a separator, then `Status: ONLINE - The internet works.` (plus `!` notes) or the
standard `show_problem` block. When there is no route, the other four rows show `--  not checked`.
"Internet" shows the fastest anchor and its connect time in ms.
`Checking...` is only printed when stdout is a terminal. The `BottomBar` is not used in this mode.

**Signals:** SIGTERM and Ctrl+C -> "Cancelled." and exit 130.

## 9. Terminal UI: `BottomBar`

- Uses ANSI escape codes like `apt`: sets a scroll region `1..rows-1` (`ESC[1;Nr`), leaving the last
  line fixed. Draws to the last line with save/restore cursor (`ESC 7` / `ESC 8`), `ESC[2K` to clear.
  Hides the cursor while active (`ESC[?25l`), restores on `stop()` (`ESC[?25h`) and resets the region (`ESC[r`).
- Disabled (`on = False`) when stdout is not a TTY, or the terminal is smaller than 40 columns or 5 rows.
  `print()` still works then (plain scrolling text); `draw()` is a no-op.
- `SIGWINCH` handler re-applies the scroll region and redraws.
- A lock protects drawing, because worker threads and the main loop both write.
- The bar line: colored `Label: [ NN%]`, `[####....]` when width >= 10, then bold text.
  Colors are SGR background codes passed as strings (e.g. `"42;30"` green, `"44;97"` blue, `"43;30"` yellow).
- `main()` always calls `bar.stop()` on every exit path before printing results. Module-level
  `KeyboardInterrupt` handler also resets the scroll region and cursor as a last resort.
- `BrokenPipeError` (for example `fastnetwork | head`) -> redirect stdout to `/dev/null`, exit 0.

## 10. Error classification: `classify(e)`

| Input | Result |
|---|---|
| `Problem` | itself |
| `HttpError` 429 or >= 500 | `BUSY` |
| `HttpError` other | `BLOCKED` |
| `ssl.SSLCertVerificationError` ("expired"/"not yet valid") | `SECURE` (clock is probably wrong) |
| other `SSLCertVerificationError` | `SECURE` (certificate not trusted, network may rewrite traffic) |
| other `ssl.SSLError` | `SECURE` (reason) |
| `socket.gaierror` | `DNS` |
| `ConnectionRefusedError` | `BLOCKED` |
| `OSError` with `ENETUNREACH`/`ENETDOWN` | `NO_NETWORK` |
| anything else (timeouts, resets...) | `LOST` with the exception class name |

Order matters: `SSLCertVerificationError` is a subclass of `SSLError`, which is a subclass of `OSError`.

## 11. Test server (speed test)

Cloudflare public speed test endpoints on `speed.cloudflare.com`:
- `GET /__down?bytes=N` - N bytes of data (`bytes=0` is used for ping).
- `POST /__up` - upload sink.
- `GET /meta` - JSON about the client and the edge server.
- `GET /cdn-cgi/trace` - key=value text (colo, loc, ip, warp...).

These are what Cloudflare's own web speed test uses. They are **not an official API** and may
change, be limited, or disappear. Heavy use can trigger `429`, shown as `SERVER BUSY` (exit 7).
README states this and that the project is not affiliated with Cloudflare.

## 12. Keep-in-sync checklist

When you change any of these, update all places:

| Change | Places |
|---|---|
| New or changed problem / exit code | `PROBLEMS` (code); README exit-code table; README example script if relevant. `--help` updates itself. |
| New or changed CLI option | `main()` parsing; `HELP` text; README Usage; `WRONG_OPTION` tip text in `PROBLEMS`; section 4 here |
| Changed rating thresholds | `rate_*` calls in code; `HELP` "WORDS"; README "Ratings" table |
| Changed test settings (`MODES`) | `HELP` "USAGE" and "THE TEST IS THE SAME EVERY TIME"; README intro bullet, Usage, "How the test works" table and "Data use"; section 7 here |
| Changed `--ping` layers or probes | code constants; `HELP` "PING CHECK"; README "Do I have internet?" section; section 8 here |
| New "what works" check or status | `report`; README example and status table; `HELP` "STATUS" |

`HELP` is a normal string passed through `.format(problems=...)`: any literal `{` or `}` in it
must be doubled, or `--help` will crash.

## 13. How to test

There is no automated suite. Practical checks:

```bash
./fastnetwork --ping; echo $?              # expect ONLINE and 0
./fastnetwork --mobile; echo $?            # up to ~13 MB, full flow
./fastnetwork --help                       # prints help, exit 0
./fastnetwork --ping --mobile; echo $?     # exit 10
unshare -rn ./fastnetwork --ping; echo $?  # no network namespace -> exit 1
./fastnetwork --ping | cat                 # non-TTY: no colors, no "Checking..."
```

Real failures: turn Wi-Fi off (1), cut the router's WAN (2), join a hotel Wi-Fi without
logging in (4), set a wrong system clock (5). Do not leave `iptables` rules behind.

**Scenario testing the ping logic without real failures:** the file has no `.py` extension, so
load it with `importlib.machinery.SourceFileLoader("fn", path)` and `importlib.util.spec_from_loader`.
Then monkeypatch module attributes before calling `fn.run_ping()`: `WEB_PROBES` (point probes
at local `http.server` instances; `Probe` host may be `127.0.0.1:PORT`), `IP_ANCHORS`,
`has_route`, `dns_ok`, `tcp_time`, and `time.sleep` (to skip the 1 s retry pause). Useful
fake servers: one that returns 204/200 `Success` (good), one that returns 302 (portal), one
that returns 503 (server error). An HTTPS probe pointed at a plain-HTTP port gives an
`ssl.SSLError` (the "SECURE" case). Twelve scenarios were verified this way: online,
HTTPS-closed note, SSL error, login page (with and without IP anchors), 503 only,
all closed, DNS broken, DNS+IP broken, IP broken only, no route, web OK with IP blocked.
Run such scripts with `python3 -I -B` and keep them outside the repo. The `-B` matters:
`SourceFileLoader` otherwise writes `__pycache__/` next to `fastnetwork` (see rule 10).

## 14. Design decisions (the "why")

- **Evidence first, then decide (ping mode):** sequential checks are slow when something is wrong
  (each step waits for its timeout) and give wrong reasons on portals. Parallel evidence
  plus ordered rules is faster and more accurate.
- **A real web answer outranks everything:** low layers can be blocked while the web works
  (for example IP anchors filtered). Judging by the outcome avoids false "offline".
- **Three companies per layer:** removes single points of failure.
- **HTTPS round trip as "ping" in the speed test:** ICMP is often blocked; also measures what apps
  really use. Server processing time is removed; first request per connection is skipped (TLS).
- **Busy ping on its own connection while loaded:** shows bufferbloat, the usual reason that calls
  freeze on shared Wi-Fi even when speed looks fine.
- **Parallel connections + warm-up skip:** one TCP connection often cannot fill a fast line, and TCP
  slow start would lower the average.
- **Mobile mode caps data, not just time:** protects metered connections (up to about 13 MB).
- **Distinct exit codes:** scripts can react (for example, open the login page on code 4).
- **Single file, stdlib only:** easy to install (`curl` into `/usr/local/bin`), audit and share.

## 15. Known limitations and open items

- **Platforms:** Linux tested. macOS "should work", untested. Windows untested; upload speed is probably
  overstated there (no `queued()` support), and ANSI colors/status bar depend on the terminal.
- **Cloudflare endpoints are unofficial** (speed test). Ping probes use OS captive-portal endpoints,
  which are stable in practice but also not a formal API. If one starts answering differently it is
  reported as `portal` only when no other probe is ok, so a single changed probe cannot flip the verdict.
- **Networks that only allow an HTTP proxy** (some corporate networks) are not handled:
  direct TCP/HTTP probes fail, so `--ping` would say blocked or no internet.
- **IPv6-only or IPv4-only networks** work (either family is enough), but a black-holed family can
  cost up to the TCP timeout (3 s) in failure cases. The happy path stops early and does not wait.
- **`dns_ok` threads can outlive their timeout** (`getaddrinfo` cannot be cancelled). They are daemon
  threads, so exit is not blocked.
- **`login_page()` fails open:** if the portal check itself errors, the speed test continues.
- **No automated tests or CI** yet. The scenario tests from section 13 are not stored in the repo.
- **Version string** is hard-coded in `HEADERS` as `fastnetwork/1.0` (no separate version constant, no `--version`).

## 16. Quick facts for answering user questions

- "Does it need root?" No. Nothing in either mode needs elevated rights.
- "Does `--ping` use data?" A few KB.
- "How long does `--ping` take?" Usually under 1 second when online. Up to 11 seconds when
  there is a problem, because it waits for slow answers and checks twice.
- "How long and how much data is `--mobile`?" Each direction stops after 5 s or at its cap
  (10 MB down, 3 MB up), whichever comes first: up to about 13 MB in total.
- "How much data does the normal test use?" About 12.5 MB per 10 Mbps per direction (10 s each).
- "Why is upload lower or higher than other tools?" It counts bytes the server received, not bytes handed to
  the OS (Linux/macOS).
- "Why is Busy ping much higher than Ping?" Bufferbloat: the router queues traffic under load, so calls lag
  when someone downloads.
- "Why did `--ping` say Wi-Fi login needed?" Some test page returned a different answer (a redirect or other
  content) and none returned the exact one.
- "Where do I add a new problem type?" `PROBLEMS`, `classify` and/or `stalled`/`diagnose`, README table.
