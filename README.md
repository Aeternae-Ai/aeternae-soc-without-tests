# Aeternae SOC Community Edition, without the test events

A security operations center inside your own Splunk, free for everyone, by Aeternae Research. This repository holds
**0.11.0 build 180 as it goes to Splunkbase**: the same app as in [aeternae-soc](https://github.com/Aeternae-Ai/aeternae-soc),
without the test events of its own detections.

| | |
|---|---|
| **The complete app**: its source, the build pipeline, the documentation, the issues | [Aeternae-Ai/aeternae-soc](https://github.com/Aeternae-Ai/aeternae-soc) |
| **The test events** that were taken out | [Aeternae-Ai/aeternae-soc-test-events](https://github.com/Aeternae-Ai/aeternae-soc-test-events) |
| **Questions and company** | [Discord](https://discord.gg/V7rcbYpMHk) |

## Why there is a package without them

Every detection of our own comes with test events: command lines of real attacks, written out as text, that the detection has to
find. In the app they are the lookup `aeth_tests`. Virus scanners take attack command lines for the attack itself, also when they
are only text, and Splunkbase's upload check turned 0.11.0 away with "Malware detected in the uploaded package". So we had to take
the test events out of the package that goes to Splunkbase. Nothing else was changed, and the test events are not gone: they are a
download of their own, in [aeternae-soc-test-events](https://github.com/Aeternae-Ai/aeternae-soc-test-events).

## What differs from the complete app

One file. `aeternae_threat_hunting/lookups/aeth_tests.csv` keeps its first line, the names of its four columns, and loses its
446 rows: 1,009,552 bytes become 30. The other 199 of the 200 files are the same bytes as in `aeternae-soc-community-0.11.0.tgz`,
with the same names, permissions and times. The licence, the notices, the names and the logo are among them, and the app's own
check of them (`| aethbrand`) answers the same for both.

The app works the same. No page, no search and no detection of the installed app reads that lookup: it is there for whoever
works on detections, to run every detection's tests in a Splunk. If that is you, take the complete app, or put the test events back
(below).

## Download and check

[`dist/aeternae-soc-community-0.11.0-without-tests.tar.gz`](https://github.com/Aeternae-Ai/aeternae-soc-without-tests/raw/main/dist/aeternae-soc-community-0.11.0-without-tests.tar.gz)

| File | SHA-256 |
|---|---|
| `aeternae-soc-community-0.11.0-without-tests.tar.gz`, this one | `ed128793cf94abaf3538a372762533b040dfb98fc134b07c5f935f6d23e70dbd` |
| `aeternae-soc-community-0.11.0-tests.tar.gz`, the test events | `6137fec1b379b392aa0d5d3e6466994b734bb948f74fb9728ba9b90d0cd5d04b` |
| `aeternae-soc-community-0.11.0.tgz`, the complete app | `c2884112a8ac93eded45d2d643269ff9233a04f343d0c98410cdb4860e08b3f4` |

The same three lines are in `dist/SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt --ignore-missing` in `dist/` on Linux,
`Get-FileHash aeternae-soc-community-0.11.0-without-tests.tar.gz` in PowerShell. `FILES.sha256` has the checksum of every file of
the app folder: `sha256sum -c FILES.sha256` at the top of a checkout of this repository.

## Install

Like the complete app. In Splunk Web as an admin: the gear next to Apps, **Install app from file**, choose the file, **Upload**.
Restart Splunk once, also when it does not ask. Open the app; it opens on **Setup**. Press **Set everything up and check it**.
Every step, and what to do when one goes wrong: the
[installation and setup manual](https://github.com/Aeternae-Ai/aeternae-soc/blob/main/docs/install/README.md).

Developed and tested on one Splunk Enterprise 9.0.0 on Windows. No other Splunk version has been tried yet.

## Putting the test events back

Unpack `aeternae-soc-community-0.11.0-tests.tar.gz` from
[aeternae-soc-test-events](https://github.com/Aeternae-Ai/aeternae-soc-test-events) over the installed app, as the user Splunk runs as:

    tar -xzf aeternae-soc-community-0.11.0-tests.tar.gz -C "$SPLUNK_HOME/etc/apps"

It writes three files into `aeternae_threat_hunting`: the lookup, and the licence and its terms, which are there already. After that
the app is the complete one, byte for byte. An upgrade from this package brings the empty lookup again; unpack the test events again
after it.

## In this repository

| | |
|---|---|
| `dist/` | the package, and `SHA256SUMS.txt` with the checksums of all three files |
| `aeternae_threat_hunting/` | the same package, unpacked: every page, script, search and lookup of the app. This is the whole source of the package |
| `FILES.sha256` | the checksum of every file in that folder |
| `LICENSE`, `LICENSING.md`, `BRANDING.md`, `NOTICE.md`, `licenses/` | the licence, what it asks in plain words, the rule for the name and the logo, and what comes from others |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | the rules for AI assistants and coding agents, as every copy of the app carries them |

## How this package is made

Out of the complete package, by the build pipeline of the main repository, and by nothing else:

    git clone https://github.com/Aeternae-Ai/aeternae-soc
    cd aeternae-soc/pipeline
    python3 -m aeth_pipeline split /path/to/aeternae-soc-community-0.11.0.tgz

It writes `aeternae-soc-community-0.11.0-without-tests.tar.gz` and `aeternae-soc-community-0.11.0-tests.tar.gz` beside the package
and prints the three checksums. The same package gives the same two files, byte for byte, so you can check ours.

## Help, faults and fixes

In the main repository: [issues](https://github.com/Aeternae-Ai/aeternae-soc/issues/new/choose), and `CONTRIBUTING.md` for fixes and
additions. A security hole never as an issue: `SECURITY.md` there says how. Work on the app happens there; this repository only
follows it.

## Licence, names and credits

Copyright (C) 2026 AETERNAE AI RESEARCH LLC (Aeternae Research), Joshua Ragland and Ashley Perez, https://aeternaeresearch.com

Aeternae SOC is free software under the GNU General Public License, version 3 (`LICENSE`), without any warranty. You may use and change it. When you pass it
on, changed or not: the licence, the copyright line and the notices stay, the full source goes along under the same licence, and you say what you
changed. `LICENSING.md` says it in plain words, with the additional terms. The detections and data the app brings from others keep their own licences and
authors: `NOTICE.md` and `licenses/`. The author and source of every imported rule are shown with it.

AETERNAE is a service mark of Ashley Perez and Joshua Ragland (USPTO application serial no. 99917733). A modified version may
use the name only together with the logo, unchanged, and with your own name next to them; there is a field for it in Setup.
The whole rule is in `BRANDING.md`. Splunk is a trademark of its owner; this project is not made, sponsored or checked by Splunk.
