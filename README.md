# Daily Two Journal

**A guided journal for intentional mornings and reflective evenings.**

[Product website](https://dailytwojournal.com) | [Creator: Lia Golledge](https://liagolledge.com)

## About the project

Daily Two Journal connects personal goals with everyday intentions, inspired action and reflection. I developed the digital prototype, printed journal, branding, product website and launch materials using AI as a creative and development partner.

**Created:** December 2026  
**Status:** Digital prototype; paperback preparing for launch.

## Features

- Morning intentions and inspired action
- Evening reflections and observations
- Goal tracking and progress check-ins
- Calendar and searchable journal history
- Photo attachments
- Browser-local persistence using IndexedDB
- Optional Obsidian integration with Markdown files and yearly indexes

## Technology

HTML, CSS, vanilla JavaScript, IndexedDB and the File System Access API. Built with ChatGPT and Codex. No framework, package installation, account or server is required for the local prototype.

## Run locally

1. Download [index.html](index.html) from this repository (use GitHub's download raw file option), or clone the repository:
   ```sh
   git clone https://github.com/Liagolledge/daily-two-journal.git
   ```
2. Open `index.html` in a recent version of Google Chrome with browser storage enabled.
3. Set a goal and start journaling.
4. Optionally, select **Connect Obsidian** and choose a dedicated Daily Two folder in your own vault. The app will request permission to read and write journal files.

Browser storage is local to your browser profile and can be cleared by browser settings. Back up important journal entries. The optional folder integration requires a browser that supports directory picking.

## How it works

The single-page app manages daily records and goals using IndexedDB. A date-based journal model connects entries, photos and goal check-ins. The optional folder integration writes Markdown notes and yearly indexes, and handles potential sync conflicts.

## My contribution

I directed the concept, product experience, iterative AI-assisted implementation, brand design, paperback publishing preparation and launch strategy. This project demonstrates how a non-engineering product creator can use AI to prototype a practical product and prepare it for market.

The wider project went from concept to pre-launch in a single morning, including the Amazon KDP setup and proof order.

## Portfolio and privacy

This repository contains the original functional prototype with the personal folder reference removed and the embedded logo sprite replaced with a text wordmark. It does not contain private journal entries, the commercial print interior or personal integration settings. It is a prototype, not a production-readiness or security-audit claim.

Copyright © 2026 Lia Golledge. All rights reserved. Published for portfolio review; no open-source license is granted.
