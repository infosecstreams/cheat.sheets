# cheat.sheets

A directory of cheat sheets to use with TLDR, cheat.sh, or Navi.

## Installing

1. Install `fd-find fzf` if you don't have them:

    `$ sudo apt install fd-find fzf`

1. Install `cargo` if you don't have it (example the bash before piping it to `sh`):

    `$ curl https://sh.rustup.rs -sSf | sh`

1. **Install [Navi](https://github.com/denisidoro/navi) (and FeroxBuster and Rustscan if you don't have them) with**:

    `$ cargo install navi feroxbuster rustscan`

1. Add the pentest cheat sheets by adding the repo to navi:

    `$ navi repo add infosecstreams/cheat.sheets`

### Installing the shell widget

If you want to the shell widget (hint: you do), add this line to your `.bashrc`_**-like**_ file:

```shell
# bash
eval "$(navi widget bash)"

# zsh
eval "$(navi widget zsh)"

# fish
navi widget fish | source
```

You should restart your shell session. Now when you press `ctrl+g` and you should get a list of all the shortcuts!

## Running

1. Run `navi` :

    `$ navi` or ... press `ctrl+g` if you installed the widget...!!!

## Layout

Sheets are grouped by phase. `_vars.cheat` holds variables shared across them
(imported with `@ vars-common`).

| Folder | Sheets |
| --- | --- |
| `oscp/` | `methodology` (phase checklist mapping each step to a sheet) |
| `recon/` | `scanners` (rustscan, nmap), `services` (per-port enumeration) |
| `web/` | `web` (whatweb, nikto, wpscan, sqlmap, nuclei), `fuzzers` (feroxbuster, gobuster, ffuf), `exploitation` (LFI/SSTI/cmd-injection/upload/SSRF/XXE/JWT/deser), `api` (REST/GraphQL/NoSQL/IDOR) |
| `passwords/` | `bruteforce` (hydra, kerbrute, spraying), `cracking` (hashcat, john), `wordlists` (seclists, cewl, crunch, rules) |
| `payloads/` | `msfvenom` (reverse-shell payloads in every format) |
| `shells/` | `reverse-shells` (listeners, payloads, TTY upgrade, pwncat) |
| `network/` | `file-transfer`, `pivoting` (ssh, chisel, ligolo, proxychains, netsh) |
| `privesc/` | `linux` (GTFOBins, SUID, caps, cron, kernel CVEs), `windows` (tokens, services, LOLBAS, UAC) |
| `tools/` | `netexec`, `impacket`, `evil-winrm`, `mssqlclient`, `smb-ldap-clients`, `bloodhound`, `metasploit`, `sliver`, `mimikatz`, `rubeus`, `powerview` |
| `ad/` | `ad-tools-setup` (install the kit), `ad-enum` (start here), `ad-coercion-relay`, `ad-kerberos`, `ad-adcs`, `ad-acl-abuse`, `ad-credentials`, `ad-lateral`, `ad-trusts-tickets`, `ad-privesc-cve`, `ad-mssql` |
| `cloud/` | `aws` (CLI enum, IMDS, S3/IAM/secrets), `azure-entra` (tenant recon, az/ROADtools, hybrid), `kubernetes` |
| `forensics/` | `stego` (binwalk, foremost, exiftool, *2john) |
| `rev/` | `binary` (checksec, r2, ROPgadget, gdb+pwndbg, pwntools), `bof-windows` (OSCP stack BOF) |
| `misc/` | `bash`, `lolbas-gtfobins` (living-off-the-land binaries) |

The `ad/` sheets follow the
[Orange Cyberdefense AD mindmap](https://orange-cyberdefense.github.io/ocd-mindmaps/).
Start from `ad-enum` (or `oscp/methodology` for the whole-engagement flow);
each AD sheet ends with pointers to the next step. `ad-tools-setup` installs the
toolkit; Windows-side tools (mimikatz/rubeus/powerview) list their source and the
Linux equivalents already in the repo.

Coverage is technique-first: the important tools for each stage are documented
whether or not they're installed here. Commands prefer what's already present
(netexec, impacket, certipy, msfvenom, sliver, aws, gdb+pwndbg, pwntools, …), and
anything not installed (responder, mitm6, steghide, linpeas, ROADtools, roadrecon,
az, pacu, searchsploit, …) is marked inline with a one-line install/transfer hint
so nothing important is left out just because it isn't on this box.

### Pre-filling variables

Any `$ name:` variable is filled from an environment variable of the same name if
it is set, otherwise navi prompts. Export the common ones once per engagement and
every sheet picks them up:

```shell
export domain=corp.local dc_ip=10.10.10.10 ip=10.10.10.5 \
       user=jdoe password='Summer2025!' attacker_ip=10.10.14.7 interface=tun0
```

> These sheets are for authorized security testing, CTFs, and lab use only.
