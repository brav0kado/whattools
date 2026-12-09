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

| Tool | Language | What it does |
|---|---|---|
| [`whatport`](#whatport) | Bash | Port and service lookup with pentest-oriented notes |
| [`whatnum`](#whatnum) | Python 3 | Hashcat masks for mobile phone number formats, by country |

### whatport

Curated list of common ports with notes on what to check. Falls back to `/etc/services` and nmap's `nmap-services` (with open frequency) when the curated list has no hit.

```bash
whatport 445          # exact port
whatport smb          # search name/description (case-insensitive, regex ok)
whatport 8000-8100    # port range
whatport 80 443 8080  # several ports/ranges at once
whatport -a           # list the whole curated table
whatport -s 5985      # skip the curated list, system databases only
```

Exit status: 0 found, 1 no match, 2 bad input (invalid port, backwards range, bad regex).

Needs: bash 4+. Optional: `nmap` installed, for the richer fallback data.

### whatnum

Generates hashcat masks for mobile number formats (national, bare, international with and without `+`). Useful for WPA/WPA2 passwords that are phone numbers.

```bash
whatnum                   # list every country with its primary mask
whatnum za                # by ISO code
whatnum "south africa"    # by name or alias
whatnum +27               # by dialing code
whatnum 0821234567        # identify a number, show only the masks it matches
whatnum za > za.hcmask    # piped or redirected: raw .hcmask lines only
```

Then:

```bash
hashcat -a 3 -m 22000 capture.hc22000 za.hcmask
```

Needs: Python 3, standard library only.

## Disclaimer

These are quick vibe-coded tools, written as I run into something worth automating or got tired of looking up. They work for me, but they are not polished, audited or guaranteed correct. The data (port notes, number formats) is best effort and can be out of date, so double-check anything that matters.

Only use them on systems and networks you own or have written permission to test.
