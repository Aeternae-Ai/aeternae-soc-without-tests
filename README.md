# Aeternae SOC Community Edition as it goes to Splunkbase, and its detections

A security operations center inside your own Splunk, free for everyone, by Aeternae Research. This repository holds two
things that belong together:

* **the app as it goes to Splunkbase**: [Aeternae SOC](https://github.com/Aeternae-Ai/aeternae-soc) 0.11.0 build 182 without
  its detections and without their test events, and
* **the detections**, as a file that you unpack over the installed app.

| | |
|---|---|
| **The complete app**: its source, the build pipeline, the documentation, the issues | [Aeternae-Ai/aeternae-soc](https://github.com/Aeternae-Ai/aeternae-soc) |
| **The test events** of our own detections (only who works on detections needs them) | [Aeternae-Ai/aeternae-soc-test-events](https://github.com/Aeternae-Ai/aeternae-soc-test-events) |
| **Questions and company** | [Discord](https://discord.gg/V7rcbYpMHk) |

## Install

1. **Install the app**: from Splunkbase, or `dist/aeternae-soc-community-0.11.0-build182-without-detections.tar.gz` from here in
   Splunk Web as an admin (the gear next to Apps, **Install app from file**).
2. **Download the detections**:
   [`aeternae-soc-community-0.11.0-build182-detections.tar.gz`](https://github.com/Aeternae-Ai/aeternae-soc-without-tests/raw/main/dist/aeternae-soc-community-0.11.0-build182-detections.tar.gz),
   and compare its checksum (below).
3. **Unpack them over the installed app**, as the user Splunk runs as.

   Linux:

       tar -xzf aeternae-soc-community-0.11.0-build182-detections.tar.gz -C "$SPLUNK_HOME/etc/apps"

   Windows, in a PowerShell started as administrator (`tar` is part of Windows 10 and later):

       tar -xzf aeternae-soc-community-0.11.0-build182-detections.tar.gz -C "C:\Program Files\Splunk\etc\apps"

   It writes into the folder `aeternae_threat_hunting` and nowhere else: `default/savedsearches.conf`, the catalogue
   `lookups/aeth_detections.csv`, the 60 lookups `lookups/escu_*.csv`, the packs in `appserver/static/packs/`,
   `appserver/static/aeth_manifest.json`, and the licence files, which are there already.
4. **Restart Splunk.**
5. **Open the app.** It opens on **Setup**. Press **Set everything up and check it**.

Until step 3 the app has its pages, its queue and its commands and no detection: the catalogue is empty, and the report in
Setup says that the detections are missing and where they are.

Good to know:

* Take the detections of the same build as the app. An upgrade of the app brings the empty files again: unpack the detections
  of the new build after it.
* This way of installing needs the file system of the Splunk server. It does not work on Splunk Cloud.
* Your virus scanner may object to the detections file. What is in it is text for Splunk to search with; nothing in it is a
  program.
* Developed on one Splunk Enterprise 9.0.0 on Windows, where build 180 was tested. Build 182 has been checked without a Splunk
  only and has not been installed on one yet, with or without its detections: tell us what you see. Every other step, and what
  to do when one goes wrong: the
  [installation and setup manual](https://github.com/Aeternae-Ai/aeternae-soc/blob/main/docs/install/README.md).

## Why the detections are a download of their own

A detection is text that says what an attack looks like: thousands of command lines, fragments of scripts and names of
malware. Virus scanners read the text of a package and take that for the attacks themselves. Splunkbase's upload check turned
0.11.0 away with "Malware detected in the uploaded package"; ClamAV and several other scanners name the file with the
detection searches and the detection catalogue. Taking out the test events alone was not enough. So we had to take the
detections out of the package that goes to Splunkbase. Nothing is lost: with the file above unpacked, the app is the complete
one.

## What the package without detections holds, and what it does not

It is the whole app: all pages, the alert queue, tickets, the AI assistant, the commands, Setup, 205 files. Taken out are:

| Taken out | What stays in its place |
|---|---|
| the 516 scheduled searches that run the detections (`default/savedsearches.conf`) | the file with the app's own 17 searches |
| the catalogue of 7,770 detections (`lookups/aeth_detections.csv`) | the lookup with its column names and no rows |
| the 60 lookups of the imported rules (`lookups/escu_*.csv`) | each with its column names and no rows |
| the 4 packs on the shelf (`appserver/static/packs/`) | an empty shelf |
| the test events (`lookups/aeth_tests.csv`) | the lookup with its column names and no rows |

`appserver/static/aeth_manifest.json` counts what the package holds (no detections) and says where they are, so Setup's
first-run report does not call the install damaged. Everything else is the same bytes as in the complete package. With the
detections unpacked over it the app is the complete one without the test events, byte for byte; with the test events as
well it is the complete package. The licence, the notices, the names and the logo are in every one of them, and the app's own
check of them (`| aethbrand`) answers the same.

## Download and check

| File | SHA-256 |
|---|---|
| `aeternae-soc-community-0.11.0-build182-without-detections.tar.gz`, the app for Splunkbase | `53b6590f1b8468119f4e43e2feaf71461e5226e815155c92e3f404ef780e8440` |
| `aeternae-soc-community-0.11.0-build182-detections.tar.gz`, the detections | `2c2aa36a68a7f92bfde583f283ba13bd704996698e900d10fa9826d049df3382` |
| `aeternae-soc-community-0.11.0-build182-tests.tar.gz`, the test events (in the other repository) | `ffe97bc6a670de6fb72c97e95fd81c6a5775359e8b327f812c7ca182dfa2bb68` |
| `aeternae-soc-community-0.11.0-build182-without-tests.tar.gz`, the app with detections, without test events | `41d0b1ad3294ce2cfaf1a582a422df2f5fd6cc52e34d7f624475e10eb58c3923` |
| `aeternae-soc-community-0.11.0-build182.tgz`, the complete app | `76528ca3cf1c24aa13f190fc05d8411bfaa0c6ce8f7b8a648b6cb32231fc0589` |

The same lines are in `dist/SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt --ignore-missing` in `dist/` on Linux,
`Get-FileHash <file>` in PowerShell. The last two files are not kept here and are listed so that the set is whole: the complete
package comes to the Releases page of the main repository when this build has run on a Splunk, and `split` makes the other
out of it (below). `FILES.sha256` has the checksum of every file of the app folder as it is in this repository:
`sha256sum -c FILES.sha256` at the top of a checkout.

## In this repository

| | |
|---|---|
| `dist/` | the two packages, and `SHA256SUMS.txt` |
| `aeternae_threat_hunting/` | the package without detections, unpacked: every page, script and setting of the app |
| `FILES.sha256` | the checksum of every file in that folder |
| `LICENSE`, `LICENSING.md`, `BRANDING.md`, `NOTICE.md`, `licenses/` | the licence, what it asks in plain words, the rule for the name and the logo, and what comes from others |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | the rules for AI assistants and coding agents, as every copy of the app carries them |

The detections in their source form, with authors and licences, are in the main repository; in the package they are the files
listed under "Install".

## How these packages are made

Out of the complete package, by the build pipeline of the main repository, and by nothing else:

    git clone https://github.com/Aeternae-Ai/aeternae-soc
    cd aeternae-soc/pipeline
    python3 -m aeth_pipeline package
    python3 -m aeth_pipeline split

`split` writes four files beside the package (`-without-tests`, `-tests`, `-without-detections`, `-detections`) and prints
their checksums. The same package gives the same files, byte for byte.

## Help, faults and fixes

In the main repository: [issues](https://github.com/Aeternae-Ai/aeternae-soc/issues/new/choose), and `CONTRIBUTING.md` for fixes and
additions. A security hole never as an issue: `SECURITY.md` there says how. Work on the app happens there; this repository only
follows it.

## Licence, names and credits

Copyright (C) 2026 AETERNAE AI RESEARCH LLC (Aeternae Research), Joshua Ragland and Ashley Perez, https://aeternaeresearch.com

Aeternae SOC is free software under the GNU General Public License, version 3 (`LICENSE`), without any warranty. You may use and change it. When you pass it
on, changed or not: the licence, the copyright line and the notices stay, the full source goes along under the same licence, and you say what you
changed. `LICENSING.md` says it in plain words, with the additional terms. The detections and data the app brings from others keep their own licences and
authors: `NOTICE.md` and `licenses/`, which go along with the detections file too. The author and source of every imported rule are shown with it.

AETERNAE is a service mark of Ashley Perez and Joshua Ragland (USPTO application serial no. 99917733). A modified version may
use the name only together with the logo, unchanged, and with your own name next to them; there is a field for it in Setup.
The whole rule is in `BRANDING.md`. Splunk is a trademark of its owner; this project is not made, sponsored or checked by Splunk.
