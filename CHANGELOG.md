# Changelog

## 1.1.3 — 2026-11-27

- Settings: the length of the meeting title in the bar is typed freely (or set with the arrows), from 4 to 120 characters (was 8–80).

## 1.1.2 — 2026-11-20

- Clearer errors: a missing calendar link and a helper called the old way now have their own messages, the latter suggesting `omarchy restart shell` after an update.

## 1.1.1 — 2026-11-16

- Security: the ICS link is a secret and now reaches the helper on standard input, never as a command-line argument other local accounts could read.
- Security: the cache folder must be ours and private (0700); the cache file is written through a random temporary file and an atomic rename, and never followed through a symbolic link.

## 1.1.0 — 2026-11-15

- Settings screen: the ICS link (masked) and the number of days shown.
- Manifest: default section set to `center`, the central value the marketplace accepts.

## 1.0.0 — 2026-11-12

First version: the next meeting next to the clock and the coming days' agenda in a popup, with join buttons for Teams, Zoom, Meet and Webex. Reads a published ICS feed (Outlook / Microsoft 365, Google, iCloud) with a standard-library parser that handles Windows time zones, recurrences, exceptions and moved occurrences.
