# enum_subdomains.sh

A Bash script for **passive subdomain enumeration** that also checks which subdomains respond over HTTP/HTTPS. It combines several sources, removes duplicates, and produces two clean lists ready to feed into other tools.

## Features

- Passive enumeration from three sources:
  - [`assetfinder`](https://github.com/tomnomnom/assetfinder)
  - [`subfinder`](https://github.com/projectdiscovery/subfinder) (or `subdomainfinder` if present in `PATH`)
  - [crt.sh](https://crt.sh) (Certificate Transparency logs, via `curl`)
- Output normalization: lowercase, wildcard prefixes (`*.`) stripped, whitespace trimmed, and results strictly filtered to the target domain.
- Duplicate removal.
- Live host detection with [`httpx`](https://github.com/projectdiscovery/httpx), falling back to `curl` (40 parallel jobs) if `httpx` is not installed.
- Tolerant of missing tools: continues with whichever sources are available.
- Automatic cleanup of temporary files and graceful `Ctrl+C` handling.

## Requirements

| Tool | Required | Notes |
|---|---|---|
| `bash` | Yes | Uses `set -euo pipefail` |
| `curl` | Yes | Needed for crt.sh and for the live-check fallback |
| GNU `grep` (with `-P` support) | Yes | Used to parse crt.sh output. On macOS, install GNU grep (`ggrep`) |
| `assetfinder` | No | Optional source |
| `subfinder` / `subdomainfinder` | No | Optional source |
| `httpx` | No | If missing, `curl` is used instead |

> crt.sh is always queried, so the script works even without any of the optional tools.

### Installing the optional tools

```bash
go install github.com/tomnomnom/assetfinder@latest
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
```

Make sure `$(go env GOPATH)/bin` is in your `PATH`.

## Installation

```bash
git clone <REPOSITORY_URL>
cd <folder>
chmod +x enum_subdomains.sh
```

## Usage

```bash
./enum_subdomains.sh <domain>
```

Example:

```bash
./enum_subdomains.sh example.com
```

## Output

Files are written to the directory you run the script from:

| File | Contents |
|---|---|
| `subdomains.txt` | All unique subdomains found |
| `alive_subdomains.txt` | Subdomains responding over HTTP/HTTPS |

Sample console output:

```
[*] Running assetfinder for: example.com
[*] Running subfinder for: example.com
[*] Querying crt.sh for: example.com
[*] Combining results and removing duplicates...
[+] Results written to: subdomains.txt
[+] Total unique subdomains: 42
[*] Checking live hosts with httpx...
[+] Live hosts saved to: alive_subdomains.txt
✅ Enumeration complete.
```

## How it works

1. Validates that exactly one argument (the domain) was provided.
2. Detects which tools are available.
3. Runs each source and stores its output in a temporary directory.
4. Merges the results, normalizes them, and keeps only entries ending in `.<domain>`.
5. Saves the final list to `subdomains.txt`.
6. Checks which hosts are alive (`httpx` or `curl`) and saves them to `alive_subdomains.txt`.
7. Removes temporary files.

## Limitations and notes

- crt.sh parsing relies on the page's HTML format; if it changes, extraction may stop working.
- crt.sh can be slow or rate-limited; in that case the script continues with the other sources.
- The `curl` fallback only checks that the host answers a `HEAD` request, so it is less thorough than `httpx`.
- The root domain itself (`example.com`) is not included, only its subdomains.
- The live-host check sends traffic directly to the targets, so that stage is not fully passive.

## Legal disclaimer

Use this tool only on domains you own or have **explicit authorization** to test (e.g., bug bounty programs or contracted audits). The author is not responsible for misuse.

## License

Add the license of your choice here (e.g., MIT).
