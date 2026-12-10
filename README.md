# fastnetwork

**An internet speed test for the terminal that also tells you *why* the network does not work.**

Made for cafés, hotels, co-working spaces and other shared Wi-Fi.
One file. No dependencies. Just Python 3.

![fastnetwork demo](docs/demo.gif)

```
$ fastnetwork
fastnetwork  (speed test)
  Example ISP  |  Istanbul, TR  |  server IST  |  IP 203.0.113.42

  Connect  DNS 1.2 ms   TCP 17 ms   TLS 24 ms   first byte 42 ms   over IPv4
  TCP RTT  IPv4 18 ms   IPv6 no answer
  Ping     18 ms   jitter 3 ms   lost 0 %

  Download
  Download   1s   now   41.2 Mbps   avg measuring...
  Download   2s   now   47.9 Mbps   avg measuring...
  Download   3s   now   48.3 Mbps   avg   48.1 Mbps
  ...
Download: [ 58%] [##############################.....................] 48.3 Mbps  (avg 48.1 Mbps)
```

While the test runs, a status bar stays fixed at the bottom of the terminal
(like the progress bar of `apt upgrade`), and live readings scroll above it.
When the test ends, you get a summary:

```
----------------------------------------------------
  Download       48.1 Mbps
  Upload         12.4 Mbps
  Ping               18 ms
  Jitter              3 ms
  Lost pings          0 %
  Busy ping          95 ms   download, +77 ms
                    210 ms   upload, +192 ms
  Data used          78 MB
----------------------------------------------------
  Connect      DNS 1.2 ms, TCP 17 ms, TLS 24 ms, first byte 42 ms, over IPv4
  TCP RTT      IPv4 18 ms, IPv6 no answer
  MTU          1500 bytes (MSS 1388)
  Retransmits  0.41 % of upload packets
  Link         wlo1, Wi-Fi, signal -58 dBm
----------------------------------------------------
```

The first block is the speed test. The second block shows the connection
under it: how long each step of a new connection takes, whether IPv4 and IPv6
work, the packet size, how many upload packets had to be sent again, and what
kind of link you are on.

## Features

- **It finds the reason when the network does not work.** "No network",
  "no internet", "DNS is broken", "the Wi-Fi wants you to log in",
  "the connection dropped during the test" and more. Each one has a
  plain-English message, a tip and its own [exit code](#problems-and-exit-codes).
- **It measures *busy ping*.** This is the ping while the download runs and
  while the upload runs, shown for each one. The difference from the normal
  ping is the extra delay the network adds when it is busy (bufferbloat).
- **It shows the connection details** that speed test web pages hide: the
  time of each connection step (DNS, TCP, TLS, first byte, like `curl -w`),
  IPv4 and IPv6 reachability, MTU and MSS, upload retransmissions and the link
  type (Ethernet speed or Wi-Fi signal).
- **It runs the same test every time,** so you can compare places.
- **It needs nothing to install.** One Python file, standard library only.

## Install

You need Python 3.7 or newer. It is already installed on most Linux systems.

```bash
sudo curl -fsSL https://raw.githubusercontent.com/Denisergocmen924/fastnetwork/main/fastnetwork \
     -o /usr/local/bin/fastnetwork
sudo chmod +x /usr/local/bin/fastnetwork
```

Or clone the repo and copy the file:

```bash
git clone https://github.com/Denisergocmen924/fastnetwork.git
sudo install -m 755 fastnetwork/fastnetwork /usr/local/bin/fastnetwork
```

Now you can run `fastnetwork` from any folder.

To uninstall:

```bash
sudo rm /usr/local/bin/fastnetwork
```

## Usage

```bash
fastnetwork            # speed test, about 25 seconds
fastnetwork --ping     # only answers "do I have internet?", usually under 1 second
fastnetwork --help     # explains every result in simple English
```

## Do I have internet? (`--ping`)

The normal test answers *"how fast is it?"*. `fastnetwork --ping` answers a
simpler question: *"am I online at all?"* When you are online, it usually
answers in under 1 second. When there is a problem, it can take up to 11 seconds,
because it waits for slow answers and checks twice. It uses almost no data.

```
$ fastnetwork --ping
fastnetwork  (ping: do I have internet?)

  Network     OK    connected
  Internet    OK    1.1.1.1 answered in 15 ms
  DNS         OK    names are found
  Web         OK    web pages answer (HTTP)
  Secure web  OK    secure pages answer (HTTPS)
----------------------------------------------------
  Status: ONLINE - The internet works.
```

It asks four independent layers at the same time, then decides from the evidence:

| Layer | Question | How |
|---|---|---|
| Network | Is there a connection at all? | Route lookup (no packet is sent) |
| Internet | Can we reach public servers? | TCP to `1.1.1.1`, `8.8.8.8`, `9.9.9.9` and their IPv6 versions, port 443. No DNS needed. |
| DNS | Can website names be found? | Resolves 3 names |
| Web | Do real pages answer correctly? | Google, Cloudflare and Apple test pages over HTTP, and Google and Cloudflare over HTTPS |

How it decides:

- **One exact web answer = online.** Nothing else can fake it, so a single
  blocked server never gives a wrong "offline".
- **A wrong page = Wi-Fi login needed.** A login page answers with a redirect or
  other content instead of the expected answer.
- **If nothing answers, the lower layers show where it stops:** no DNS but IP works
  is a DNS problem, no DNS and no IP is no internet, and so on.
- **A problem is checked twice** (1 second apart) before it is reported, so a short
  glitch does not give a false alarm. A missing network or a login page is
  reported after the first check.
- TCP port 443 is used instead of ICMP, because many public networks block ICMP.

The exit codes are the same as in the [table below](#problems-and-exit-codes):
`0` online, `1` not connected, `2` no internet, `3` DNS problem, `4` Wi-Fi login
needed, `5` HTTPS failed, `6` blocked.

```bash
fastnetwork --ping >/dev/null && echo "online" || echo "offline"
```

## What the results mean

| Result | Meaning | Better |
|---|---|---|
| **Download** | How fast you get data: websites, videos, files. | Bigger |
| **Upload** | How fast you send data: video calls, sending files. | Bigger |
| **Ping** | Time for a small message to go to the server and come back, without the server's own work time. | Smaller |
| **Jitter** | How much the ping changes from one try to the next. | Smaller |
| **Lost pings** | Pings that never came back. | 0 % |
| **Busy ping** | Ping measured *while* the download runs and *while* the upload runs, and how much higher it is than Ping. | Close to Ping |
| **Data used** | How much data the test used. | — |
| **Connect** | Time of each step of a new connection to the test server: DNS, TCP, TLS and the first byte of the answer. | Smaller |
| **TCP RTT** | Time to open a TCP connection to the server's IPv4 and its IPv6 address. "no answer" means that way does not work on your network. | Smaller |
| **MTU** | The largest packet on the way to the server, and the MSS (the data in one full packet). | — |
| **Retransmits** | Upload packets that were lost and sent again. | 0 % |
| **Link** | Your connection: Ethernet and its speed, or Wi-Fi and its signal strength in dBm. | — |

`fastnetwork` shows only the measured numbers. It does not rate them.

## Problems and exit codes

If something goes wrong, `fastnetwork` tells you what happened and what to do.
The exit code is different for each problem, so you can use it in scripts.

| Code | Problem | What it means |
|---|---|---|
| 0 | OK | The test finished. |
| 1 | NOT CONNECTED | Your computer is not connected to any network. |
| 2 | NO INTERNET | You are connected to a network, but it has no internet. |
| 3 | DNS PROBLEM | The internet works, but website names cannot be found. |
| 4 | WI-FI LOGIN NEEDED | The Wi-Fi wants you to log in or accept rules first (captive portal). |
| 5 | HTTPS FAILED | A secure connection could not be made. The computer's clock may be wrong, or the network is changing your traffic. |
| 6 | TEST SERVER BLOCKED | The internet works, but this network blocks the test server. |
| 7 | SERVER BUSY | The test server said "too many requests" or had an error. |
| 8 | CONNECTION LOST | The connection stopped in the middle of the test. |
| 9 | TOO SLOW | Almost no data came. The connection is too slow to measure. |
| 10 | WRONG OPTION | You typed an option that does not exist. |
| 130 | CANCELLED | You pressed Ctrl+C. |

Example:

```bash
fastnetwork --ping
case $? in
  0) echo "Network is OK" ;;
  4) xdg-open http://neverssl.com ;;   # open the Wi-Fi login page
  *) echo "Network problem" ;;
esac
```

## How the test works

The test is the same every time:

| Step | What it does |
|---|---|
| 1. Check the network | the same checks as `--ping`, then a timed connection to the test server |
| 2. Ping | 20 times |
| 3. Download | 10 seconds, 6 connections |
| 4. Upload | 10 seconds, 6 connections |

Some details about accuracy:

- **Parallel connections.** One connection often cannot use the full speed of a fast line, so the test uses several at once.
- **Warm-up is not counted.** TCP connections start slowly. The first 2 seconds
  of the download and of the upload are left out of the result.
- **Upload is counted when the server receives it,** not when it leaves the program.
  On Linux and macOS, `fastnetwork` asks the operating system how many bytes are
  still waiting to be sent and subtracts them. Without this, upload speeds
  would look too high.
- **Ping is an HTTPS round trip,** not an ICMP ping. Many public networks block
  ICMP. The server's own processing time is subtracted. It is read from the
  `Server-Timing` header the same way as in Cloudflare's own speed test
  (`cfReqDur`, or else the sum of the `cfSpeed...` values). The first request
  on each connection is not counted because it includes the TLS handshake.
  The result is usually a few ms higher than an ICMP ping, because a web
  request carries more data and goes through more software.
- **Busy ping** is measured on a separate connection every 0.4 seconds
  while the download and upload tests are running. The first 2 seconds of each
  direction are not counted, so only pings on a full line are used.
- **Connect** times one new connection step by step, like `curl -w`. The DNS
  time can be close to 0 when your computer already knows the address.
- **TCP RTT** is the median of 5 TCP handshakes to the first IPv4 and the
  first IPv6 address of the test server. No data is sent.
- **MTU and MSS** come from the operating system's TCP connection to the test
  server. The MSS can be smaller than the MTU allows, because the server can
  ask for smaller packets (Cloudflare does).
- **Retransmits** are read from the operating system's TCP counters of the
  upload connections (`TCP_INFO`). Only upload is shown: during the download
  the server sends the packets, so only the server knows how many it sent again.
- **Link** comes from the default route and the files in `/proc` and
  `/sys/class/net`: the Ethernet speed the network card agreed on, or the
  Wi-Fi signal level.
- **Wi-Fi login pages** are found the same way as in `--ping`: the Google,
  Cloudflare and Apple test pages must give their exact answer (for example
  `204 No Content`). A login page answers with something else.

**Data use:** every 10 Mbps of speed uses about 12.5 MB (10 seconds of data).
So a 100 Mbps download and a 100 Mbps upload use about 250 MB together.

## Test server

`fastnetwork` does **not** use fast.com, Netflix or Ookla. It uses
Cloudflare's public speed test endpoints at
[speed.cloudflare.com](https://speed.cloudflare.com), so you are tested against
the Cloudflare data center closest to you.

> **Note:** These endpoints (`/__down`, `/__up`, `/meta`) are what Cloudflare's
> own speed test web page uses. They are public, but they are **not an official,
> documented API.** Cloudflare can change them, limit them or turn them off at any
> time, and this tool could stop working. If you run many tests in a short time,
> Cloudflare may limit you; `fastnetwork` shows this as **SERVER BUSY (exit code 7)**.
> Please use it for normal, personal testing, not for automated tests every few
> seconds. This project is not affiliated with or endorsed by Cloudflare.

## Platform support

| System | Status |
|---|---|
| Linux | Tested |
| macOS | Should work, **not tested yet**. Reports are welcome. |
| Windows | Not tested. |

Retransmits, MTU and Link are read from Linux system files, so they are shown
on Linux only. On other systems those rows are left out (the MSS is still shown).

It works in any terminal that supports ANSI escape codes. If the output is not
a terminal (for example `fastnetwork > result.txt`), the status bar and colors
are turned off automatically. Colors are also turned off when `NO_COLOR` is set.

## Contributing

Issues and pull requests are welcome, especially:

- test results from macOS and Windows
- networks where `fastnetwork` gives the wrong problem message

Please keep it one file with no dependencies.

## License

[MIT](LICENSE)
