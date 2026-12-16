<div align="center">

<img src="https://cdn.dbimg.app/LqBsxSaw.jpg" alt="ZeroSpecter" width="150" />

## ZeroSpecter

**An asynchronous, scope-aware security assessment framework.**
1 390 catalogued probes · 28 sections · 47 checks · 10 modules · one command.

[![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Version](https://img.shields.io/badge/version-2.0.0-6f42c1)](https://github.com/AlmunharifHamoudi/)
[![Probes](https://img.shields.io/badge/probes-1%20390-ff6b6b)](zerospecter/arsenal/catalog.py)
[![Checks](https://img.shields.io/badge/checks-47-0aa1dd)](COVERAGE.md)
[![Tests](https://img.shields.io/badge/tests-314%20passing-2ea043)](tests/)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Termux-lightgrey)]()

**Authorised testing only.** You must own the target or hold written permission to test it.

[Screenshots](#-screenshots) · [Quick start](#-quick-start) · [Install per platform](#-install-per-platform) · [Command cookbook](#-command-cookbook) · [Arsenal](#-the-probe-arsenal) · [Modules](#-modules) · [Safety](#-safety-model) · [CLI](#-cli-reference)

</div>

---

## 📸 Screenshots

<p align="center">
  <a href="https://cdn.dbimg.app/ZfffjeKO.png"><img src="https://cdn.dbimg.app/ZfffjeKO.png" alt="ZeroSpecter running an assessment in a terminal" width="900"></a>
</p>

<p align="center"><em>ZeroSpecter during a scan — the live interface, updated as each module and probe reports back.</em></p>

---

## Why this exists

Most scanners give you one of two things: a flood of guesses, or a black box that reports
"critical" and tells you nothing about why. ZeroSpecter is built the other way around —
**every finding has to survive four independent checks before it is printed**, and every
probe is declarative data you can read, edit and audit.

| | |
|---|---|
| **No guessing** | A `200 OK` is never a finding. Every path has a content signature, every injection has a control request. |
| **No noise** | Eighteen working XSS payloads on one parameter is **one** finding with eighteen confirmations. |
| **No black box** | 1 390 probes live in a readable Python catalogue. Add one by adding a tuple. |
| **No accidents** | Scope is enforced on every request, every redirect hop and every resolved IP — before a socket opens. |
| **No lying** | Findings carry a confidence level and a verification level. Indicators are labelled as indicators. |
| **No lock-in** | JSON, HTML, CSV and SARIF 2.1.0 out of the box, stable finding ids for CI de-duplication. |

---

## ⚡ Quick start

```bash
# 1. clone
git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter

# 2. run it — the launcher creates a virtualenv and installs everything once
bash start
```

That opens the interactive menu. To go straight at a target:

```bash
bash start https://your-site.com
```

You get one question:

```
╭──────────────────────────── Authorisation ────────────────────────────╮
│ Target  https://your-site.com                                         │
│ Scan only systems you own or have written permission to test.         │
╰───────────────────────────────────────────────────────────────────────╯
Do you own this target or have written permission to test it? [y/N]: y
```

Answer `y` and the scan starts. **Scripts, pipes and cron still need both
`--yes` and `--i-have-authorization`**, so nothing can ever scan silently.

<details>
<summary><b>Other ways to install</b></summary>

```bash
# pip, into any environment
pip install -e .

# or use the interpreter you already have (skip the virtualenv)
bash start --system-python

# check what the launcher would do, without changing anything
bash start --check-deps
```

Requires **Python 3.11+**. Platform-specific steps are in
[Install per platform](#-install-per-platform).

</details>


---

## 🖥 Install per platform

Every platform needs the same two things: **Python 3.11 or newer** and **git**. The launcher
does the rest — it creates a virtualenv, installs the dependencies once and reuses them.

<details open>
<summary><b>🐉 Kali Linux</b> — the primary target platform</summary>

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Kali rolling ships Python 3.12+, so nothing else is needed. Run it as your normal user —
`sudo bash start` would create the virtualenv owned by root and break later runs.

</details>

<details>
<summary><b>🐧 Debian / Ubuntu / Linux Mint / Parrot OS</b></summary>

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Debian 12+ and Ubuntu 24.04+ already have Python 3.11/3.12. On **Ubuntu 22.04 or older**
the default interpreter is 3.10 — either upgrade, or install a newer one:

```bash
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt install -y python3.12 python3.12-venv

# tell the launcher which interpreter to use
ZEROSPECTER_PYTHON=/usr/bin/python3.12 bash start
```

</details>

<details>
<summary><b>🎩 Fedora / RHEL / Rocky / AlmaLinux</b></summary>

```bash
sudo dnf install -y python3 python3-pip git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

</details>

<details>
<summary><b>🏹 Arch Linux / Manjaro / BlackArch</b></summary>

```bash
sudo pacman -S --needed python python-pip git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Arch tracks the newest Python, so the interpreter requirement is always satisfied.

</details>

<details>
<summary><b>🍎 macOS</b></summary>

```bash
# Homebrew (https://brew.sh) — installs Python 3.12 next to the system one
brew install python@3.12 git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Apple's own `/usr/bin/python3` is fine when it reports 3.11 or newer
(`python3 -V`). If `brew` installed Python outside your `PATH`, point the launcher at it:
`ZEROSPECTER_PYTHON=/opt/homebrew/bin/python3.12 bash start`.

</details>

<details>
<summary><b>📱 Termux (Android)</b></summary>

```bash
pkg update && pkg upgrade -y
pkg install -y python rust clang binutils pkg-config libffi openssl git

git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Two Termux specifics worth knowing:

* **Keep the project in `$HOME`, not on `/sdcard`.** FAT/exFAT mounts reject symlinks and
  execution, so a virtualenv cannot live there. The launcher detects this and moves the
  environment to `$HOME/.zerospecter/venv` automatically — but cloning into `$HOME` avoids
  the whole problem.
* **`rust` and `clang` are required**, because Android has no prebuilt wheels for
  `pydantic-core` and `aiohttp`; pip compiles them once. Budget a few minutes for the first
  `bash start`.

If the dependencies are already installed system-wide, skip the virtualenv:
`bash start --system-python`.

</details>

<details>
<summary><b>🪟 Windows</b> — via WSL2 (recommended)</summary>

The launcher is a bash script, so on Windows it runs inside WSL2. In an **Administrator**
PowerShell:

```powershell
wsl --install -d Ubuntu-24.04
```

Restart, open **Ubuntu** from the Start menu, then use the Debian steps above:

```bash
sudo apt update && sudo apt install -y python3 python3-venv python3-pip git
git clone https://github.com/AlmunharifHamoudi/zerospecter.git
cd zerospecter
bash start
```

Keep the checkout inside the WSL filesystem (`~/zerospecter`), not under `/mnt/c/` — scans
run several times faster there.

Native Windows without WSL is not a tested configuration: `start` is bash, and the shell-pack
runner relies on POSIX process groups. If you want to try anyway, install Python 3.11+ from
[python.org](https://www.python.org/downloads/) and Git for Windows, open **Git Bash**, and
run `bash start` from the checkout.

</details>

<details>
<summary><b>🐳 Docker (any platform)</b></summary>

```bash
# build once
docker build -t zerospecter .

# scan a target — reports land in ./reports
docker run --rm -it -v "$PWD/reports:/app/reports" zerospecter \
  https://your-site.com -m arsenal --live --yes --i-have-authorization
```

The image ships the runtime dependencies only; mount a volume if you want the JSON, HTML,
CSV and SARIF reports to survive the container.

</details>

### What the launcher does

```
bash start              # create/reuse .venv, install deps, open the interactive menu
bash start <target>     # same setup, then scan (one confirmation question)
bash start --check-deps # report the environment, change nothing
bash start --update-deps# force a clean dependency reinstall
bash start --self-test  # install dev extras and run the test suite
```

The virtualenv location is chosen in this order: `$ZEROSPECTER_VENV` → `./.venv` →
`$HOME/.zerospecter/venv` → the system interpreter. That is what makes the same command work
unchanged on a desktop, a Termux phone and a container.

---

## 📋 Command cookbook

Copy, paste, replace the target. Every command below is real — no placeholders in the
flags themselves.

### Scan a target

```bash
# Full assessment: recon, files, dirs, parameters, tech, checks, arsenal
bash start https://your-site.com

# Watch every single probe as it lands (the live stream)
bash start https://your-site.com --live

# Only the probe arsenal — 1 390 probes, fastest path to findings
bash start https://your-site.com -m arsenal --live

# Only a few sections, when you care about one class of bug
bash start https://your-site.com -m arsenal --arsenal-sections files,vcs,backup,config

# Quieter payload set for a sensitive production host
bash start https://your-site.com -m arsenal --arsenal-profile stealth

# Local or internal target (loopback / RFC1918) — required, and deliberate
bash start http://127.0.0.1:8080 --lab-mode

# Full report printed in the terminal afterwards
bash start https://your-site.com --print-report

# Structured findings for a CI pipeline, plus a live JSONL stream
bash start https://your-site.com --formats sarif,json --json-stream

# Run your own bash command pack, line by line, with the output streamed
bash start https://your-site.com -m arsenal --shell-pack ./examples/operator-pack.sh --live
```

### Non-interactive (CI, cron, scripts)

```bash
# Both flags are mandatory here: there is no prompt to answer
bash start https://your-site.com -m arsenal --yes --i-have-authorization

# Resume a long scan where it stopped
bash start https://your-site.com -m all --resume --yes --i-have-authorization
```

### Inspect before you scan

```bash
bash start --list-checks     # every registered check, with CWE, severity and scan type
bash start --version         # version and developer handles
bash start --history         # previous scans against this machine
bash start --help            # full flag reference
```

### Tune the traffic

```bash
# Slower and politer: 5 requests/second, 10 concurrent, 20s timeout
bash start https://your-site.com --rate 5 --threads 10 --timeout 20

# Wider directory discovery with an external wordlist
bash start https://your-site.com -m dirs --wordlist ./raft-small.txt --depth 3

# A specific port set instead of the top-100 profile
bash start https://your-site.com -m infra --ports 80,443,8080,8443
```

---

## 🎯 The probe arsenal

`-m arsenal` replaces 700 lines of `curl | grep` with **1 390 declarative probes across
28 sections**. Every probe is a data structure: method, path, headers, payload, and the
evidence rule that would make it interesting.

```bash
bash start https://your-site.com -m arsenal --live
```

```
◆ SF-0001 200     44ms GET    https://your-site.com/.env                HIT  Credential file exposed: /.env
◆ VC-0001 200     66ms GET    https://your-site.com/.git/config         HIT  Version control metadata exposed
◆ XS-0013 200     71ms GET    https://your-site.com/search?q=<script>…  HIT  Reflected XSS via tag-script
◆ OR-0001 302     48ms GET    https://your-site.com/redirect?url=…      HIT  Open redirect via absolute-https
◆ CO-0002 200     52ms GET    https://your-site.com/                     HIT  CORS reflects the origin: null
· SF-0042 404     31ms GET    https://your-site.com/.netrc
· SQ-0011 200     39ms GET    https://your-site.com/search?q=1'-- -
```

| Section | Probes | What it covers |
|---|---:|---|
| `files` | 58 | `.env`, private keys, `.netrc`, cloud credentials, `.htpasswd` — each with its own signature |
| `vcs` | 22 | `.git/config`, reflogs, `.svn/wc.db`, `.hg`, `.bzr`, `.git-credentials` |
| `backup` | 35 | SQL dumps, site archives, CSV exports, Redis/Mongo dumps |
| `config` | 487 | Config files plus 14 generated backup-suffix variants (`.bak`, `~`, `.swp`, `.old`, `.1`, …) |
| `listing` | 215 | Directory listings, common directories, scripts, WordPress and management surfaces |
| `admin` | 45 | Login pages, dashboards, control panels |
| `api` | 84 | Versioned REST roots, admin APIs, GraphQL, Swagger, `wp-json` |
| `tech` | 20 | Tomcat manager, JBoss JMX, WebLogic console, ColdFusion, ELMAH, Actuator |
| `xss` | 20 | 18 reflected payloads + JSON contexts, with encoding verification |
| `sqli` | 33 | Error-based, boolean (true/false twins), time-based for MySQL/PostgreSQL/MSSQL/Oracle/SQLite, UNION |
| `lfi` | 30 | Traversal, encodings, PHP wrappers, `/proc`, log poisoning, Windows paths |
| `ssrf` | 26 | Loopback, decimal/hex/octal, metadata endpoints (AWS, GCP, Azure, DO, Alibaba), `gopher`, `dict` |
| `redirect` | 18 | Scheme, protocol-relative, backslash, encoding and suffix tricks |
| `cmdi` | 18 | Separators, `$()`, backticks, encoded variants, Windows |
| `host` | 29 | 26 host/forwarded headers + CRLF sequences |
| `bypass` | 104 | 14 path normalisations × 4 protected paths + 12 header bypasses |
| `idor` | 32 | Sequential object ids on eight REST shapes and four parameter shapes |
| `recon`, `banner`, `methods`, `headers`, `links`, `cors`, `jwt`, `graphql`, `smuggling`, `cache`, `misc` | 110 | Banners, risky verbs, secrets in HTML, origin reflection, JWKS/OAuth, introspection, framing, unkeyed headers, content-type confusion, SSTI, XXE, NoSQL, Shellshock |

### Why it does not drown you in false positives

Every hit clears four independent gates:

```
probe ──▶ ① matcher ──▶ ② soft-404 filter ──▶ ③ control request ──▶ ④ reflection strip ──▶ finding
```

1. **Matcher** — status, body regex, header regex, length or timing, as declared per probe.
2. **Soft-404 filter** — a host that answers `200` to everything only produces a hit when a
   body signature matches.
3. **Control request** — the same endpoint is re-run with a benign value. If the signature
   matches there too, the probe is discarded. This is what stops `<!doctype html>` from
   "proving" SSRF on every HTML page.
4. **Reflection strip** — if the only evidence is the payload echoed back, the payload is
   removed and the matchers are re-evaluated. XSS is exempt: there the unencoded echo *is*
   the finding.

Time-based probes must beat a measured control by the full delay; boolean probes must
differ from their true/false twin. Then findings collapse to **one per endpoint +
parameter**, and purely informational hits (a directory that merely exists) become
observations, not findings.

> These four gates were not theoretical: the first demo run produced 49 findings, 32 of
> them false-positive SSRF. The control-request gate took that to zero without losing a
> single true positive.

### The shell pack

Your existing bash command pack still runs — deliberately:

```bash
bash start https://your-site.com -m arsenal --shell-pack ./examples/operator-pack.sh --live
```

It is never part of a default scan. Every line must start with an allowlisted binary, a
deny list blocks destructive patterns (`rm -rf`, `dd`, `mkfs`, `| bash`, `sudo`, …), each
line runs in its own process group with a hard timeout, and every URL in the line is
checked against the scan scope first. Lines that print `POSSIBLE XSS` or `root:x:0:0:`
become findings.

---

## 🧩 Modules

| Module | Flag | What it does |
|---|---|---|
| **Infrastructure Recon** | `-m infra` | TCP ports with banners, DNS (A/AAAA/CNAME/MX/TXT/NS/SOA/CAA), CDN/WAF indicators, TLS, technology fingerprinting |
| **Origin IP Discovery** | `-m origin` | Finds the address behind a CDN from certificate SANs, MX/SPF records and common origin hostnames |
| **Sensitive Files** | `-m files` | 181 curated paths, each confirmed by a content signature, catch-all pages filtered |
| **Directory Discovery** | `-m dirs` | Breadth-first, depth-bounded enumeration with bundled wordlists (108 / 391 / 1388 entries), recursion, soft-404 filtering |
| **Parameter Discovery** | `-m params` | Appends 178 candidate parameter names and keeps the ones the app accepts, feeding the injection checks |
| **Technology Probes** | `-m tech` | Probe sets that run **only** for technologies actually fingerprinted |
| **Web Checks** | `-m vuln` | The 47 registered checks, including the 1 028-template probe catalogue |
| **Probe Arsenal** | `-m arsenal` | 1 390 probes, 28 sections, live stream — see above |
| **Source Analysis** | `-m code --source PATH` | 34 SAST rules across Python, JS/TS, PHP, Java, Ruby, C# and config files, reported by file and line |
| **Dependencies** | `-m deps --source PATH` | Parses manifests and lockfiles, matches versions against the bundled advisory map |

### 47 checks, auto-registered

<details>
<summary><b>Injection</b></summary>

`sql-error-disclosure` · `sql-boolean-blind` · `sql-time-blind` · `sql-union-candidate` ·
`nosql-injection` · `command-injection` · `template-evaluation` · `xpath-injection` ·
`ldap-injection` · `xxe` · `ssrf` · `path-traversal` · `reflected-input` ·
`stored-reflection` · `dom-xss-sinks` · `insecure-deserialization` · `crlf-injection` ·
`prototype-pollution`

</details>

<details>
<summary><b>Configuration and transport</b></summary>

`security-headers` · `cookie-attributes` · `tls-configuration` · `cors-policy` ·
`http-methods` · `mixed-content` · `web-cache-misconfiguration` · `source-disclosure` ·
`parameter-pollution` · `http-request-smuggling`

</details>

<details>
<summary><b>Session and authorisation</b></summary>

`session-configuration` · `csrf-protection` · `jwt-configuration` · `oauth-configuration` ·
`access-control-indicators` · `access-control-bypass` · `mass-assignment` · `jwt-alg-none`

</details>

<details>
<summary><b>Exposure and API surface</b></summary>

`information-disclosure` · `secret-in-response` · `template-probes` (1 028 templates) ·
`api-exposure` · `api-inventory` · `graphql-security` · `websocket-endpoints` ·
`upload-form` · `open-redirect` · `host-header-injection` · `subdomain-takeover`

</details>

Every check carries a CWE, a CVSS estimate, a scan type (passive/active) and an operational
impact level. The full table lives in **[COVERAGE.md](COVERAGE.md)**, including the 34
static-analysis rules and an explicit list of what is *not* implemented and why.

Adding a check is a class plus a decorator — drop it in the matching category file
(`injection.py`, `configuration.py`, `auth.py`, `exposure.py`) or in a new file, the
registry discovers it either way. No central list to edit:

```python
# zerospecter/checks/injection.py
from ..core.models import Severity
from .base import BaseCheck, CheckMeta
from .registry import register

@register
class MyCheck(BaseCheck):
    meta = CheckMeta(
        name="my-check",
        title="Something worth reporting",
        severity=Severity.LOW,
        remediation="How to fix it.",
    )

    async def run(self):
        result = await self.get(self.ctx.base_url)
        if "bad-signature" in result.body:
            return [self.make_finding(title="Confirmed", endpoint=result.url)]
        return []
```

---

## 📊 Reports

```bash
bash start https://your-site.com --formats json,html,csv,sarif
```

| Format | Contents |
|---|---|
| **JSON** | Full structured report: metadata, per-module timings and request counts, findings, observations, coverage, completion status |
| **HTML** | Single self-contained file (no external assets): severity donut, searchable findings, evidence/impact/remediation, observation tables |
| **CSV** | Structured observations — directories, files, ports, DNS records, technology |
| **SARIF 2.1.0** | Standard findings for GitHub code scanning and other CI tools, with rules, levels and stable fingerprints |

Reports are never overwritten (a `-2`, `-3`, … suffix is added unless `--force`), and every
report passes through automatic secret redaction. A generated example ships in
[`examples/`](examples/).

### The scan ends at its report

When a scan finishes, the terminal summary lists the four files with their sizes, and the
HTML report **opens in your browser automatically**:

```
Reports
┏━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┓
┃format  ┃ file                                      ┃     size ┃
┡━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━┩
│HTML    │ zerospecter_127.0.0.1_cc8092fb18ba.html   │ 27.9 KiB │
│JSON    │ zerospecter_127.0.0.1_cc8092fb18ba.json   │ 40.9 KiB │
│CSV     │ zerospecter_127.0.0.1_cc8092fb18ba.csv    │  2.9 KiB │
│SARIF   │ zerospecter_127.0.0.1_cc8092fb18ba.sarif  │ 15.5 KiB │
└────────┴───────────────────────────────────────────┴──────────┘
  open in a browser   file:///home/you/.zerospecter/reports/zerospecter_….html
```

File names are clickable links in terminals that support them. The browser is only launched
for an interactive run — in a pipe, in CI, or with `--no-open`, nothing is opened:

```bash
bash start https://your-site.com --no-open          # keep the terminal quiet
ZEROSPECTER_NO_BROWSER=1 bash start https://your-site.com   # same, via the environment
```

---

## 🔄 How a full scan runs

`-m all` is a plan, not a fixed script:

1. **Scope and options are validated** before any socket is opened.
2. **Infrastructure runs first** — ports, DNS, CDN/WAF, technology, TLS — because
   everything after it depends on what was actually detected.
3. **Modules are planned** from the request plus the option set. A module whose requirement
   is missing is not silently dropped: it is recorded as *skipped*, with the reason.
4. **Modules run in canonical order** (infra → origin → files → dirs → params → tech → vuln
   → arsenal → code → deps), each isolated — a module that raises is marked `failed` and
   the scan continues.
5. **Checks run from least to most intrusive**; the two that write to the target are
   opt-in via `--active-forms`.
6. **Budget, rate limit, timeouts, response-size cap and concurrency** apply globally.
7. **Findings are de-duplicated** by a stable id derived from check + endpoint + parameter,
   so re-running produces identical ids and CI can diff two runs.
8. **Coverage is reported**: what ran, what was skipped, why, and how many requests each
   module spent.
9. **A scan is only called complete when nothing requested was skipped** — the summary says
   so explicitly.

`Ctrl+C` raises a cooperative cancellation token: in-flight requests finish or abort,
connections close, and a **partial report is still written**.

---

## 🛡 Safety model

This part is enforced in code, not in documentation.

* **Authorisation gate.** Interactive use asks one explicit question. Non-interactive runs
  require *both* `--yes` and `--i-have-authorization`, otherwise the process exits with
  status `3` and never opens a socket.
* **Scope on every hop.** Each request, each redirect target and every address a hostname
  resolves to is validated against an allow-list plus a network policy.
* **Private and reserved networks blocked by default.** Loopback, RFC1918, link-local,
  multicast and reserved ranges require `--lab-mode`. Cloud metadata endpoints
  (`169.254.169.254` and friends) stay blocked even then.
* **Conservative limits.** Token-bucket rate limit with adaptive backoff on `429`/`503`,
  per-request timeouts, request budget, response-size cap, bounded retries and concurrency.
* **No exploitation.** No command execution, no file or database extraction, no auth
  bypass, no credential guessing, no destructive or denial-of-service tests. Injection
  checks send a single quote, an arithmetic template expression or a canary token, and look
  only for error text, an evaluated result or a reflection.
* **No secret storage.** Evidence is redacted (API keys, tokens, JWTs, private keys,
  passwords, URL credentials) and truncated. File contents are never reproduced.

Read **[DISCLAIMER.md](DISCLAIMER.md)** before pointing this at anything.

---

## 🏗 Architecture

```
zerospecter/
├── catalog.py      central registry: per-check CWE/CVSS/scan-type + module specs
├── config.py       settings, first-run setup, logging, scan history
├── arsenal/
│   ├── catalog.py  probe model, matchers and all 1 390 probes
│   ├── executor.py concurrent executor, differential judging, shell pack
│   ├── payloads.py XSS, SQLi, LFI, SSRF, redirect, command and XML payload sets
│   └── wordlists.py file, directory, API and technology path corpus
├── core/
│   ├── net.py      async HTTP client, rate limiter, soft-404, cancellation
│   ├── runtime.py  scan engine + dependency-injection context
│   ├── models.py   findings, observations, reports
│   ├── scope.py    allow-list and network policy
│   ├── state.py    live counters
│   ├── events.py   event bus
│   └── redaction.py secret redaction
├── modules/        infra · origin · discovery · params · tech · vuln · arsenal · source
├── analysis/       SAST rules and dependency parsing (offline)
├── checks/         auth · configuration · exposure · injection · template_probes
├── recon/          dns+ports · crawl+params · tech+tls
├── ui/             theme+banner · dashboard+stream · summary+menu
├── report/         formats.py (JSON · CSV · SARIF · HTML) + Jinja template
├── data/           wordlists, sensitive-path catalogue, fingerprints, CVE map
├── cli.py          Typer entry point
├── interactive.py  interactive session
└── runner.py       shared scan execution (CLI + UI)
```

The tree is deliberately compact — **94 files** — because the whole framework is
consolidated by layer: one file per concern, not one file per class.`;


Design rules:

* **Dependency injection** — modules never construct a client, limiter or detector; they
  receive a `ScanContext`.
* **Isolation** — a failing module is marked `failed`; the rest of the scan continues.
* **Typed boundaries** — Pydantic models for findings, observations, results and reports;
  `HttpResult` is the only shape modules ever see.
* **Deterministic ids** — `Finding.id` derives from check + endpoint + parameter + title.
* **Honest confidence** — `confidence` and `verification` are first-class fields; version
  matches are `low` confidence and titled *"Potential exposure"*.

---

## ⌨ CLI reference

```
zerospecter [TARGET] [OPTIONS]
```

| Option | Default | Meaning |
|---|---|---|
| `-m, --module LIST` | `all` | `all` · `infra` · `origin` · `files` · `dirs` · `params` · `tech` · `vuln` · `arsenal` · `code` · `deps` |
| `--live` | off | Stream every probe instead of the summary dashboard |
| `--arsenal-profile P` | `normal` | `stealth` · `normal` |
| `--arsenal-sections L` | all 28 | Comma-separated arsenal sections |
| `--shell-pack FILE` | — | Run an operator command pack (allowlisted, opt-in) |
| `--checks LIST` | all | Subset of web check names |
| `--source PATH` | — | Local tree for `code` (SAST) and `deps` (SCA) |
| `-o, --output DIR` | `reports` | Report directory |
| `--formats LIST` | `json,html,csv,sarif` | Report formats |
| `--threads N` | 20 | Concurrency |
| `--rate RPS` | 25 | Global requests per second |
| `--timeout SECONDS` | 10 | Per-request timeout |
| `--depth N` | 2 | Directory recursion depth |
| `--ports SPEC` | `top100` | `top100` · `web` · `db` · `22,80,443` · `1-1024` |
| `--wordlist FILE` / `--wordlist-tier TIER` | — / `small` | Directory wordlist |
| `--extensions LIST` | — | e.g. `php,html,bak` |
| `--blind-delay S` / `--max-blind-params N` | 2 / 2 | Time-based probe tuning |
| `--active-forms` | off | Enable the checks that write to the target |
| `--osint` | off | Let origin discovery request candidate addresses |
| `--print-report` | off | Print every finding after the scan |
| `--resume` | off | Skip modules already completed for this target |
| `--json-stream` | off | Append findings as JSON lines during the scan |
| `--no-open` | off | Do not open the HTML report in a browser when the scan ends |
| `--no-ui` / `--no-color` / `--ascii` | off | Presentation |
| `--include-subdomains` | off | Widen scope to subdomains of the target |
| `--lab-mode` | off | Permit loopback / private targets |
| `--force` | off | Overwrite existing reports |
| `--yes --i-have-authorization` | — | Required for non-interactive runs (both) |
| `-v, --verbose` | off | Verbose logging |
| `--version` / `--list-checks` / `--history` | — | Informational |

**Exit codes:** `0` success · `1` scan error · `2` usage error · `3` missing authorisation ·
`130` interrupted.

### Data locations

| Path | Purpose |
|---|---|
| `~/.zerospecter/config.yaml` | persisted settings |
| `~/.zerospecter/reports/` | default report output |
| `~/.zerospecter/resume/` | resume checkpoints |
| `~/.zerospecter/history.db` | scan history |
| `~/.zerospecter/logs/` | logs |

---

## 🧪 Development

```bash
bash start --self-test        # install dev extras and run the whole suite
pytest -q                     # tests only
ruff check .                  # lint
mypy zerospecter              # types
```

The suite runs **entirely offline** against local `aiohttp` mock servers — no internet, no
external target:

```
314 passed in 161s
```

Coverage includes every module, scope enforcement (including DNS-resolution blocking),
soft-404 calibration, HTTP failures/timeouts/retries/budget/redirects, rate limiting,
cancellation, plugin registration, all four report formats, secret redaction, first-run
installation, catalogue completeness, the arsenal executor and its four judging gates, and
**positive *and* negative** tests for every injection and surface check.

### Verified example run

`tools/generate_examples.py` starts the deliberately misconfigured demo target in-process
and scans it end to end:

```
target      http://127.0.0.1:8899/
completed   True
requests    3140
findings    52  {'critical': 5, 'high': 13, 'medium': 16, 'low': 17, 'info': 1}
coverage    8 run, 2 skipped
  infra    completed   2 findings
  origin   skipped     target is an IP address, there is no hostname to resolve
  files    completed   4 findings
  dirs     completed   0 findings
  params   completed   0 findings
  tech     skipped     detected technologies (PHP, nginx) have no probe set
  vuln     completed  20 findings
  arsenal  completed  15 findings
  code     completed   5 findings
  deps     completed   6 findings
```

`tools/demo.py` runs the demo target on its own, and `--arsenal` streams only the arsenal
against it:

```bash
python3 tools/demo.py                 # serve http://127.0.0.1:8899
python3 tools/demo.py --arsenal       # live arsenal stream against it
```

---

## ⚠ Known limitations

* `low` confidence findings (DOM sinks, access-control indicators, version matches) are
  **indicators**, not proof — they need manual confirmation.
* JavaScript is downloaded and pattern-matched statically, never executed, so dynamically
  generated DOM sinks can be missed.
* No JavaScript rendering means single-page applications are only partially crawled.
* TLS inspection reports the certificate a host presents; it does not enumerate weak
  ciphers or probe protocol downgrade.
* The bundled CVE map is a small offline sample for demonstration, not a vulnerability
  database.
* Subdomain discovery is scope-limited: `--include-subdomains` widens the allow-list, but
  there is no subdomain brute forcing.
* No scanner finds "zero-days". ZeroSpecter detects **behaviour** — evaluation, delay,
  reflection, authorisation gaps — which is what makes it useful against code paths nobody
  has published a signature for.

---

## 🗺 Roadmap

- [ ] HTTP/2 and single-packet race conditions (needs raw sockets and a controlled lab)
- [ ] OAST/collaborator support for blind SSRF, XXE and RCE confirmation
- [ ] OpenAPI-driven endpoint enumeration and per-operation authz testing
- [ ] Diff mode: compare two SARIF runs and report only new findings
- [ ] Plugin marketplace: drop a file in `checks/`, done

---

## 📄 Legal

ZeroSpecter is for **authorised security testing, education and research only**. Read
[DISCLAIMER.md](DISCLAIMER.md) first. You are responsible for every target you point it at.

Released under the **MIT Licence** — see [LICENSE](LICENSE).

---

<div align="center">

Developed by **[@VlP_12](https://t.me/VlP_12)** · GitHub **[AlmunharifHamoudi](https://github.com/AlmunharifHamoudi/)**

Bugs, false positives and pull requests are welcome.

</div>
