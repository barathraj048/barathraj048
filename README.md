# `barath@github:~$ whoami`

```console
Barath M
I fix bugs in Node.js, ship olum.ai to production, and build a storage engine in Go.

$ ls ~/work
production/    olum.ai   learn.olum.ai
open-source/   Node.js   OmniVoice (k2-fsa)   Cal.com
building/      kvgo, a key-value storage engine
```

[LinkedIn](https://linkedin.com/in/bharath-raj-7992a7248/) · [LeetCode](https://leetcode.com/u/barathraj048/) · barathraj048@gmail.com

## `~/work/production`

### [olum.ai](https://olum.ai): AI search and SEO platform

```console
$ cat shipped.txt

SPEED       Main content shows up to 6.8 seconds sooner on a slow phone.
            nginx was sending every file uncompressed. Found out why, fixed it.

AI SEARCH   Made 31 public pages readable to AI crawlers such as GPTBot.
            They don't run JavaScript, so they used to see an empty page.

ACCURACY    Rebuilt the AI competitor ranking. It now counts the businesses
            an AI recommends, not every website it links to.

DATA        Gave each website its own settings and keywords, so one account
            can run several sites. A Postgres lock keeps saves in order.

BILLING     Grew pricing from two plans to four, with usage limits for each
            plan enforced across five backend services.

PAYMENTS    A paid analysis now starts only after the payment is saved, so
            it can't read the customer's old plan.
```

```console
$ cat load-times.txt      # seconds until the main content shows

home, slow phone     before  ░░░░░░░░░░░░░░░░░░░░░░░░░░ 9.82 s
                     after   ███████████ 4.12 s

pricing, slow phone  before  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 12.65 s
                     after   ████████████████ 5.83 s

home, desktop        before  ░░░░░░░ 2.76 s
                     after   ███████ 2.46 s

pricing, desktop     before  ░░░░░░░ 2.77 s
                     after   ██████ 2.23 s

blog, desktop        before  ░░░░░ 1.85 s
                     after   ████ 1.41 s

home page download: 2,043 KB -> 539 KB (74% smaller)
```

<sub>Measured on the live site in December 2026, first visit. The slow phone is simulated. Desktop runs varied, so those savings are approximate.</sub>

### [learn.olum.ai](https://learn.olum.ai): a course platform I built as its only developer

```console
$ cat about.txt

CONTENT     5 free courses, 22 video lessons, quizzes and certificates
STACK       Go, PostgreSQL, Redis, React, Docker, AWS
SIGN-IN     Its own OAuth 2.1 server. Refresh tokens change on every use,
            so a stolen one is caught when it is used again.
VIDEO       Signed links. If one expires mid-lesson, the player gets a new
            one and carries on from the same second.
RELEASES    Each merge that passes 200+ tests goes live by itself. If the new
            version isn't healthy, the server returns to the last one.
```

## `~/work/open-source`

### Node.js

| Change | What was going wrong | Status |
|---|---|---|
| [**http** #65952](https://github.com/nodejs/node/pull/65952) | Aborting a request that had already finished could crash the whole process on a keep-alive connection. | Released in 26.10 and 24.22 |
| [**http2** #66672](https://github.com/nodejs/node/pull/66672) | The server could reset a stream before sending its end signal, so clients treated complete responses as incomplete. | Released in 26.14 |
| [**V8** #66729](https://github.com/nodejs/node/pull/66729) | A rare crash during garbage collection. I backported V8's own fix to the 26.x line. | Released in 26.14 |
| [**tls** #67676](https://github.com/nodejs/node/pull/67676) | HTTPS connections dropped when a second request arrived while a large response was still being sent. Fixed in C++. | In review |

<details>
<summary><b>The TLS bug: my first fix passed the test case and was still wrong</b></summary>

<br>

When the server pauses a connection, Node's TLS layer stopped reading from the network but kept handing over data it had already received. That data reached a paused HTTP parser, which failed with `HPE_PAUSED`, and the server dropped the connection.

My first fix held the data back while paused. It passed the original test case, but small requests hung: all their data had already arrived, so nothing came later to restart delivery. The final fix delivers the held data as soon as reading resumes. The regression test covers both sizes and fails without the fix.

</details>

### OmniVoice (k2-fsa)

An open text-to-speech model with 18k+ stars, built with Python and PyTorch.

```console
$ cat gpu-memory.txt      # fine-tuning on a 4 GB laptop GPU

peak GPU memory      before  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 5.10 GB
                     after   ██████████ 1.49 GB

71% less memory, and the final loss stayed within 0.001
```

| Change | What it does | Status |
|---|---|---|
| [**memory** #314](https://github.com/k2-fsa/OmniVoice/issues/314) | Two optional settings that let fine-tuning fit on a 4 GB GPU. The numbers above are from my own tests. | Proposed |
| [**training** #313](https://github.com/k2-fsa/OmniVoice/pull/313) | Fixes a data loading crash that stopped fine-tuning from running on Windows. | In review |

### Cal.com

| Change | What it does | Status |
|---|---|---|
| [**ui** #27251](https://github.com/calcom/cal.com/pull/27251) | A small spacing fix in the vertical tabs. | Merged |

## `~/work/building`

### [kvgo](https://github.com/barathraj048/storageEngine): a key-value storage engine in Go

Every write goes to the end of a log, and an in-memory index finds it again (the Bitcask design).

```console
$ cat crash-test.txt

kill -9 while writing      50 times
acknowledged writes        7,305
lost after restart         0

[x] append-only log with checksums
[x] crash recovery: a half-written last record is cut off on open
[x] race detector, fuzzing and 20 kill rounds on every push
[ ] compaction
[ ] ordered scans
[ ] power-cut testing
```

### [Trading exchange](https://github.com/barathraj048/exchange-market-place-)

An in-memory order matching engine behind a Redis queue, with live order books over WebSockets. Built with Node.js and TypeScript.

```console
$ cat load-test.txt

requests    50,020
rate        1,000 per second
failed      0
```
