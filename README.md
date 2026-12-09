# WHATTOOLS

Small single-file command line tools for the stuff I keep looking up. Each tool is one self-contained script, so install only the ones you want.

## Install

Pick a tool and copy it onto your PATH:

```bash
git clone https://github.com/brav0kado/whattools.git
cd whattools
install -m 755 whatport ~/.local/bin/
```

On Ubuntu, `~/.local/bin` is added to PATH by `~/.profile`, but only if the folder exists when you log in. If you just created it and get `command not found`, log out and back in (or run `source ~/.profile`).

To remove a tool, delete it from `~/.local/bin`.

## Tools

`whatwhat` lists the tools you have and what each one does. Run it from the clone to also see the ones you have not installed yet, and any installed copy that is out of date:

```bash
python3 whatwhat        # in the clone: every tool, installed or not
whatwhat                # once installed: the tools on your PATH
whatwhat hash           # only tools matching a word
whatport --help         # usage and examples for one tool
```

| Tool | Needs | What it does |
|---|---|---|
| `whatport` | Bash 4+ (macOS: `brew install bash`), optional `nmap` | Port and service lookup with pentest-oriented notes |
| `whatnum` | Python 3.6+ | Hashcat masks for mobile phone number formats, by country |
| `whathash` | Python 3.7+, optional `hashcat` | Identify a hash, get the hashcat mode, john format and a ready command |
| `whatnet` | Python 3.7+ | Subnet calculator, range to CIDR, merges, host lists and scope checks |
| `whatenc` | Python 3.7+ (zstd needs 3.14) | Peel encoding layers (base64, hex, URL, rot13, gzip ...) and decode JWTs and Flask cookies |
| `whatwin` | Python 3.7+ | Windows event IDs, NTSTATUS and Kerberos codes, SIDs, RIDs and userAccountControl flags, with attack and detection notes |
| `whatcode` | Python 3.7+, optional `curl` | HTTP status codes with testing notes, vendor codes (nginx, Cloudflare, AWS, IIS), header hints from curl output and 403 bypass requests to try |
| `whatchmod` | Python 3.6+ | Octal and symbolic permissions both ways, chmod modes applied exactly as GNU chmod does, umask, find commands and what each mode lets people do |
| `whatsuid` | Python 3.6+ | Triage find, ls, sudo -l, getcap and id output: what is stock, what escalates, and the lab-checked command for it, in our own words |
| `whatkit` | Python 3.6+ | Security tools by category (recon, web, AD, privesc ...): names and what each one is for |
| `whatwhat` | Python 3.6+ | List the installed tools and what they do |

No pip installs: the Python tools use the standard library only. Every tool prints its usage with `--help` and checks itself with `--selftest`.

## Disclaimer

These are quick vibe-coded tools, written as I run into something worth automating or got tired of looking up. They work for me, but they are not polished, audited or guaranteed correct. The data (port notes, number formats, hash patterns) is best effort and can be out of date, so double-check anything that matters.

Only use them on systems and networks you own or have written permission to test.
