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

| Tool | Language | Dependencies | What it does |
|---|---|---|---|
| [`whatport`](#whatport) | Bash | Bash 4+, optional `nmap` | Port and service lookup with pentest-oriented notes |
| [`whatnum`](#whatnum) | Python 3 | Python 3.6+, nothing else | Hashcat masks for mobile phone number formats, by country |
| [`whathash`](#whathash) | Python 3 | Python 3.7+, optional `hashcat` | Identify a hash, get the hashcat mode, john format and a ready command |
| [`whatnet`](#whatnet) | Python 3 | Python 3.7+, nothing else | Subnet calculator, range to CIDR, merges, host lists and scope checks |
| [`whatenc`](#whatenc) | Python 3 | Python 3.7+, nothing else (zstd needs 3.14) | Peel encoding layers (base64, hex, URL, rot13, gzip ...) and decode JWTs and Flask cookies |

No pip installs: the Python tools use the standard library only.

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

Needs: bash 4+ (macOS ships 3.2, so `brew install bash` there). Optional: `nmap` installed, for the richer fallback data.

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

Needs: Python 3.6+, standard library only.

### whathash

Identifies a hash and tells you the hashcat mode and john format to crack it, with a ready-to-paste hashcat command. Covers Unix crypt (yescrypt, sha512crypt, bcrypt...), Windows/AD (NTLM, NetNTLMv1/v2, Kerberoast, AS-REP, DCC2, DPAPI), web apps, databases, network gear, WPA and the `*2john` file formats (KeePass, ZIP, RAR, 7z, PDF, Office, SSH keys...). Raw hex is ranked by how likely each algorithm is.

```bash
whathash '$2y$10$...'            # one hash (single quotes: $ and * are shell syntax)
whathash h1 h2 h3                # several
whathash ntds.txt                # a file: secretsdump/pwdump, /etc/shadow and user:hash lines all work
cat dump.txt | whathash          # stdin
whathash -m 7900                 # mode info, including the hashcat 7 to 8 renumbering
hashcat -m $(whathash -1 "$h") hash.txt wordlist.txt   # -1 prints just the best mode
```

Extras it does on the side:

- Pulls the NT hash out of secretsdump lines and the hash field out of shadow lines (locked and passwordless accounts are skipped).
- Flags hashes of an empty password (NTLM, LM, MD5, SHA1, SHA256, SHA512), since there is nothing to crack.
- Decodes Cisco type 7 strings, which are reversible obfuscation, not hashes.
- Reads a JWT's `alg` and tells you whether it is crackable at all (only HS256/384/512 are).
- Reshapes input hashcat is picky about (MySQL `*hash`, Oracle `S:`, PostgreSQL `md5`, bare CRC32).

Hashcat 8 renumbered about 70 modes (Drupal7 went from 7900 to 40020, Django PBKDF2 from 10000 to 40022, and so on), and Ubuntu's apt still ships 7.x. whathash checks `hashcat --version` and gives the number for the version you have. Without hashcat installed it shows the 7.x number with the 8.x one next to it where they differ. Force one with `--hc 7` or `--hc 8`.

Piped output is TSV (hash, mode, name, john format), one row per candidate. `whathash --selftest` checks every pattern against hashcat's own example hashes.

Exit status: 0 identified, 1 nothing matched, 2 bad input.

Needs: Python 3.7+, standard library only. Optional: `hashcat`, for version-matched mode numbers.

### whatnet

Subnet calculator for IPv4 and IPv6, with the extras that come up on engagements: turning ranges into CIDRs, listing hosts for tools, and checking targets against a scope list.

```bash
whatnet 10.10.14.5/23              # network, netmask, wildcard, host range, broadcast, type
whatnet 10.0.0.0 255.255.254.0     # netmask or wildcard as a second word
whatnet 10.0.0.5                   # one address: type, PTR name, integer/hex/octal/IPv6 forms
whatnet 0x7f.1                     # odd forms decoded the way curl and browsers read them
whatnet 10.0.0.0/24 /26            # split into /26s
whatnet 10.0.0.1-10.0.0.50         # range to the smallest CIDR list (10.0.0.1-50 works too)
whatnet -m a/25 b/25 c/24          # merge overlapping and adjacent networks
whatnet -l 10.0.0.0/28 > hosts.txt # every usable host, one per line
whatnet 10.0.0.5 in scope.txt      # is it in scope?
cat httpx.txt | whatnet in scope.txt > inscope.txt   # keep only in-scope lines
```

Scope checks:

- Scope entries are CIDRs, ranges or IPs, given as arguments or in a file, one per line or comma separated, with `#` comments. Prefix an entry with `!` to exclude it (`!10.0.0.9`).
- Targets can be bare IPs, CIDRs, URLs, `host:port`, `[v6]:port` or whole lines of tool output: the first IP on the line is checked and the original line is printed if it is in scope.
- A target network that is only partly inside scope, or contains an excluded address, is reported as partial and not printed.
- Hostnames are never resolved, so a line with no IP is skipped and counted.
- Zero-padded addresses like `010.0.0.1` are refused in scope files, because tools disagree on whether that is decimal 10 or octal 8.

Address types flag the ones that matter for testing: RFC 1918, CGNAT and Tailscale, Docker's bridge, link-local, the cloud metadata address `169.254.169.254`, documentation ranges, and IPv4 addresses hidden inside IPv6 (mapped, 6to4, NAT64).

Piped output is TSV for lookups (input, network, netmask, first, last, broadcast, usable, type; addresses get input, address, integer, hex, PTR, type) and a plain list for everything else. `-l` and splits stop at about a million lines, so a typo can't fill the disk. `whatnet --selftest` runs the built-in checks.

Exit status: 0 ok (scope check: at least one target in scope), 1 nothing in scope, 2 bad input.

Needs: Python 3.7+, standard library only.

### whatenc

"What encoding is this?" Give it a string, a file or a pipe and it peels layers until something readable is left: an offline, scriptable version of CyberChef's Magic, for puzzle files and for the tokens and cookies that turn up during web testing.

```bash
whatenc VGhlIHBhc3N3b3JkIGlz...          # base64, then whatever is under it
whatenc data.txt                         # one argument naming a file reads that file
whatenc data.hex -o out                  # xxd dump > gzip > bzip2 > tar ... and save the result
whatenc eyJhbGciOiJIUzI1NiJ9...          # JWT: header, claims, times and findings
whatenc 'Authorization: Basic YWRt...'   # pasted headers, Bearer tokens, data: URIs, powershell -enc
whatenc '.eJyrVkrLz1...'                 # Flask session cookie
cat cookies.txt | whatenc -l             # one input per line, TSV out
```

Layers it knows:

- Text encodings: base64 (standard or URL-safe, padding optional, spaces that used to be `+`), base32, base58, base85, hex (with separators, `0x` or `\x`), xxd, hexdump and od dumps in their usual formats, binary, decimal byte lists, URL percent encoding, HTML entities, backslash escapes, quoted-printable, Morse and UTF-16.
- Compression and archives: gzip, zlib, raw deflate, bzip2, xz/lzma, zstd (Python 3.14+), and tar or zip archives that hold a single file.
- Ciphers: rot13 and other Caesar shifts, rot47, reversed text and single-byte XOR. These are tried only when nothing else decodes, and they count only if the result reads as English or decodes further.

A layer counts only if it decodes cleanly and leaves text or a known file type. That keeps passwords, hashes, UUIDs and MAC addresses from being "decoded" into noise. When nothing decodes, it says which characters the input uses, which is the first thing to check by hand. A hex string that is a hash digest size gets a pointer to `whathash`.

Tokens:

- JWTs show the header, the claims and `iat`/`nbf`/`exp` as dates.
- Warnings cover `alg: none`, an empty signature, expired, missing or not-yet-valid times, and `jku`/`x5u`/`jwk`/`kid` headers worth testing.
- HS256 tokens get the hashcat mode for cracking the secret (16500). RS/ES/PS tokens get a note about algorithm confusion.
- Encrypted JWTs (JWE) only have a readable header.
- Flask cookies show the session data and when they were signed, with the `flask-unsign` command for testing the secret key.

The results also flag things worth a second look: CTF-style flags, PEM blocks, PHP serialized data, SAML/XML, Java and .NET serialized objects, and Python pickles.

Piped, it writes the decoded bytes themselves, so it fits in a pipeline, with the layer chain on stderr (`-q` hides it). JWTs and Flask cookies come out as one JSON object per token. `-l` gives TSV: input, layers, result, with tabs, newlines and control characters escaped. `-o FILE` writes the result and refuses to overwrite an existing file. Decompression stops at 64 MiB of output, so a zip bomb is reported rather than unpacked. `whatenc --selftest` runs the built-in checks.

Exit status: 0 decoded, 1 nothing to decode, 2 bad input.

Needs: Python 3.7+, standard library only. zstd decoding needs Python 3.14+.

## Disclaimer

These are quick vibe-coded tools, written as I run into something worth automating or got tired of looking up. They work for me, but they are not polished, audited or guaranteed correct. The data (port notes, number formats, hash patterns) is best effort and can be out of date, so double-check anything that matters.

Only use them on systems and networks you own or have written permission to test.
