# Aeternae SOC Community Edition as it goes to Splunkbase, and its detections

A security operations center inside your own Splunk, free for everyone, by Aeternae Research. This repository holds two
things that belong together:

* **the app as it goes to Splunkbase**: [Aeternae SOC](https://github.com/Aeternae-Ai/aeternae-soc) 0.11.0 build 193 without
  its detections and without their test events, and
* **the detections**, as the file that the app's Setup fetches from here and installs.

| | |
|---|---|
| **The complete app**: its source, the build pipeline, the documentation, the issues | [Aeternae-Ai/aeternae-soc](https://github.com/Aeternae-Ai/aeternae-soc) |
| **The test events** of our own detections (only who works on detections needs them) | [Aeternae-Ai/aeternae-soc-test-events](https://github.com/Aeternae-Ai/aeternae-soc-test-events) |
| **Questions and company** | [Discord](https://discord.gg/V7rcbYpMHk) |

## Install

1. **Install the app**: from Splunkbase, or `dist/aeternae-soc-community-0.11.0-build193-without-detections.tar.gz` from here in
   Splunk Web as an admin (the gear next to Apps, **Install app from file**).
2. **Restart Splunk once**, also when it does not ask (Settings > Server controls).
3. **Open the app.** It opens on **Setup**. Press **Set everything up and check it**.
4. **Say who works the queue** under **Setup > Access**: press **Save access** and wait until the line under it says "Saved". Then press
   **Finish setup and open the Command center** under **Setup > Data**, beside **Scan again**. Nothing else marks the app as set up.

That is all. The app fetches its detections from this repository, checks that they are the file this build was made with (size
and SHA-256, which the app carries in `default/aeth_detections_source.json`), installs them and goes on with the rest of the
setup. That needs no command line and no second restart. **Download and install the detections** under Setup > Detection packs does that step
alone. You have to be an admin, and Splunk needs write access to the app's own folder. A Splunk that reaches the internet through a
proxy needs it in the environment it is started with (`HTTPS_PROXY`).

**A Splunk that cannot reach GitHub.** Fetch
[`aeternae-soc-community-0.11.0-build193-detections.tar.gz`](https://github.com/Aeternae-Ai/aeternae-soc-without-tests/raw/main/dist/aeternae-soc-community-0.11.0-build193-detections.tar.gz)
on another computer, compare its checksum (below), put it under its own name into
`$SPLUNK_HOME/etc/apps/aeternae_threat_hunting/local/` on the Splunk server, and press the same button. The app installs that
file, and only if it is the one this build was made with.

**Without the button.** Unpack the file over the installed app, as the user Splunk runs as, and restart Splunk.

   Linux:

       tar -xzf aeternae-soc-community-0.11.0-build193-detections.tar.gz -C "$SPLUNK_HOME/etc/apps"

   Windows, in a PowerShell started as administrator (`tar` is part of Windows 10 and later):

       tar -xzf aeternae-soc-community-0.11.0-build193-detections.tar.gz -C "C:\Program Files\Splunk\etc\apps"

   It writes into the folder `aeternae_threat_hunting` and nowhere else: `default/savedsearches.conf`, the catalogue
   `lookups/aeth_detections.csv`, the 60 lookups `lookups/escu_*.csv`, the packs in `appserver/static/packs/`,
   `appserver/static/aeth_manifest.json`, and the licence files, which are there already.

Until the detections are in place the app has its pages, its queue and its commands and no detection: the catalogue is empty, and
Setup says that the detections are missing and offers the button.

Good to know:

* The app takes the detections of its own build and no others. An upgrade of the app brings the empty files again: press the
  button again after it (the first run does it by itself).
* What the app does when it fetches: it asks GitHub's own hosts over HTTPS for the one file named above, and for nothing else.
  Nothing about your Splunk is sent. Every name in the file is checked before anything is written, and when a write fails the
  files already replaced are put back. An install leaves an event in the app's audit trail.
* Installing the detections needs the file system of the Splunk server. It does not work on Splunk Cloud.
* Your virus scanner may object to the detections file. What is in it is text for Splunk to search with; nothing in it is a
  program.
* Where it ran: builds 183 to 190 were installed on a Splunk Enterprise 10.9.0.3 on Linux (a test copy): first run, packs, pages.
  Build 191 was installed over build 190 on the same Splunk, which has held public practice data since build 190: first run, all 15
  pages, every Setup control and every search command. Build 192 was unpacked over build 191 there: first run, all 15 pages, and what
  it changes in Setup. Build 193, the security repairs, went over that: all 15 pages, the four packs, a hostile pack, a client's login and the
  AI's search tool. Then it was installed afresh from the file here, and fetched its detections from here. What was tested on it and what was not, in one list:
  [release notes](https://github.com/Aeternae-Ai/aeternae-soc/blob/main/docs/RELEASE-NOTES.md). The app was developed on one Splunk Enterprise 9.0.0 on Windows, where build 180 was tested;
  builds 181 to 193 have not been run on 9.0.0, and never on Windows by us. Tell us what you see. Every other step, and what to
  do when one goes wrong: the
  [installation and setup manual](https://github.com/Aeternae-Ai/aeternae-soc/blob/main/docs/install/README.md).

## Why the detections are a download of their own

A detection is text that says what an attack looks like: thousands of command lines, fragments of scripts and names of
malware. Virus scanners read the text of a package and take that for the attacks themselves. Splunkbase's upload check turned
0.11.0 away with "Malware detected in the uploaded package"; ClamAV and several other scanners name the file with the
detection searches and the detection catalogue. Taking out the test events alone was not enough. So we had to take the
detections out of the package that goes to Splunkbase. Nothing is lost: with the file above installed, the app is the complete
one.

## What the package without detections holds, and what it does not

It is the whole app: all pages, the alert queue, tickets, the AI assistant, the commands, Setup, 208 files. Taken out are:

| Taken out | What stays in its place |
|---|---|
| the 516 scheduled searches that run the detections (`default/savedsearches.conf`) | the file with the app's own 17 searches |
| the catalogue of 7,770 detections (`lookups/aeth_detections.csv`) | the lookup with its column names and no rows |
| the 60 lookups of the imported rules (`lookups/escu_*.csv`) | each with its column names and no rows |
| the 4 packs on the shelf (`appserver/static/packs/`) | an empty shelf |
| the test events (`lookups/aeth_tests.csv`) | the lookup with its column names and no rows |

`appserver/static/aeth_manifest.json` counts what the package holds (no detections) and says where they are, so Setup can fetch them and its
first-run report does not call the install damaged. Everything else is the same bytes as in the complete package. With the
detections installed the app is the complete one without the test events, byte for byte; with the test events as
well it is the complete package. The licence, the notices, the names and the logo are in every one of them, and the app's own
check of them (`| aethbrand`) answers the same.

## Download and check

| File | SHA-256 |
|---|---|
| `aeternae-soc-community-0.11.0-build193-without-detections.tar.gz`, the app for Splunkbase | `3cde6783c59cd63987d92512936cb7299c74a3cd4724ea5155ff1c801c03b561` |
| `aeternae-soc-community-0.11.0-build193-detections.tar.gz`, the detections | `b50e2ce69a61d25760f28685722db4caabfcd8cc3e7111f953d6a5e970df4c9d` |
| `aeternae-soc-community-0.11.0-build193-tests.tar.gz`, the test events (in the other repository) | `92191e606e520285adf17ed8bd411371247a0b24b5bf6f7637705e5e6750eb2f` |
| `aeternae-soc-community-0.11.0-build193-without-tests.tar.gz`, the app with detections, without test events | `35422814bcd24076ffaf34c220e3303a1966cb8ad7eb1b9fd85659f11330de4d` |
| `aeternae-soc-community-0.11.0-build193.tgz`, the complete app | `c253e010b3a63e8dba7bb6ba3061c56d4c3d48cb036902cc82bb3600b928f029` |
| `aeternae-soc-community-0.11.0-build192-detections.tar.gz`, `aeternae-soc-community-0.11.0-build191-detections.tar.gz`, `aeternae-soc-community-0.11.0-build190-detections.tar.gz`, `aeternae-soc-community-0.11.0-build189-detections.tar.gz`, `aeternae-soc-community-0.11.0-build188-detections.tar.gz`, `aeternae-soc-community-0.11.0-build187-detections.tar.gz`, `aeternae-soc-community-0.11.0-build186-detections.tar.gz`, `aeternae-soc-community-0.11.0-build185-detections.tar.gz`, `aeternae-soc-community-0.11.0-build184-detections.tar.gz` and `aeternae-soc-community-0.11.0-build183-detections.tar.gz`, the detections of builds 192, 191, 190, 189, 188, 187, 186, 185, 184 and 183: kept in `dist/`, because an installed build fetches the file of its own number | `1c6e464d71f0470bb45abb7cd8262f7598a3b80475367ac8858087e1bb571301`, `f0227e34186dcba296f294af08bd97185d6fdc779f03677984566d3f394ea28b`, `f2416698dcf4c66aff5e1ee212de5de198588c9845de4958cf90a84e33002c7a`, `e80ea2a6569dd4212945d7dbf59e75d69b6bfcb86f1d37bcfe9efe3cb2c83eab`, `b35272c32090b4287782563de2eadfe2ba7c146cc2a1ef6dd8bb15a54ebabf62`, `e2e0e8f7d6f3a5e9381cb8af1e6cfd9d43c5aef37743a8de4b5d37088229b0ba`, `7533784ff81871aa0d428674723e4fc94d311b30a9515e8a81fea32cc2bb1dcf`, `e068438bc7825ffef23d26b4262c5ed0ce493ab5b5ace06e6eae4644e2bf4e88`, `08ba86a7f89e9b6f67586441db9eae159b2903e6492423dc81e95fd16ed39846`, `7aee986cdf050efc2d08ddefff47e0df846a63a2e71485928ab3b6fb7d284548` |
| `aeternae-soc-community-0.11.0-build192-without-detections.tar.gz`, the app of the build before: kept in `dist/`, because links to it are still in use. It has the holes that build 193 closes: take 193 | `7a011929b749d33f56346b40eb9f63ff4a8cefb7c34c1144dace9e0616b106ed` |

The same lines are in `dist/SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt --ignore-missing` in `dist/` on Linux,
`Get-FileHash <file>` in PowerShell. `...-without-tests.tar.gz` and the `.tgz` are not kept here and are listed so that the set is whole:
the complete package belongs on the Releases page of the main repository, and the pipeline makes the other out of it (below). `FILES.sha256` has the checksum of every file of the app folder as it is in this repository:
`sha256sum -c FILES.sha256` at the top of a checkout.

## In this repository

| | |
|---|---|
| `dist/` | the app without its detections (this build and the one before), the detections of every build since 183, and `SHA256SUMS.txt` |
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
    python3 -m aeth_pipeline release

`release` builds the complete package and writes the five files under these names, with `SHA256SUMS.txt`. The same source
gives the same files, byte for byte, and the app names the checksum of its detections file: Setup installs no other.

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
