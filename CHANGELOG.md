# Changelog

## 0.3.0 (2026-12-20)

- Fixes Copilot Free on OpenCode 2.6: `github-copilot/auto` gave "Model unavailable", and an agent set to it quietly answered with the default model instead. OpenCode now builds its own Auto model only for plans with an Auto discount. The plugin adds "Auto (Copilot picks the model)" while it is active and routes it through Auto; on plans where OpenCode offers Auto itself, it leaves OpenCode's alone.
- `OPENCODE_COPILOT_AUTO_DEBUG=<file>` now also says why a Copilot login couldn't be read, and which model each request asked for.
- Tested with OpenCode 2.6.4 and 2.6.6.

## 0.2.0 (2026-11-28)

- Keeps Copilot requests small on every Copilot account. OpenCode re-sends the whole chat with every message, photos included, and on a slow upload Copilot fails with "Timed out reading request body". Photos and files from earlier messages are now swapped for a short note while a request is over 400 KB (`OPENCODE_COPILOT_SLIM_KB`); the latest message keeps its own.
- After a body timeout, retries once without any earlier attachments, then stops retrying; with no earlier attachments to remove it doesn't retry at all. OpenCode used to send the same upload 7 times or more. That chat then leaves out every earlier attachment until OpenCode restarts.
- `OPENCODE_COPILOT_SLIM=off` turns both off. `OPENCODE_COPILOT_AUTO_DEBUG=<file>` logs what the plugin does.
- Tested with OpenCode 2.4.1.

## 0.1.2 (2026-11-22)

- README: the install example used `"plugin"`; OpenCode 2.x reads `"plugins"`.

## 0.1.1 (2026-11-22)

- Fixes 0.1.0 hiding the models Auto routes to. OpenCode refuses a hidden model, so a request failed whenever Auto picked a model other than the picker's one entry. All allowed models stay on again, each labelled "· via Auto".

## 0.1.0 (2026-11-22)

- Makes GitHub Copilot Free work in OpenCode 2.x by routing requests through Copilot's Auto mode.
- Turns on only for accounts OpenCode can't serve by itself, and follows login changes within 30 seconds.
- Shows one picker entry, "Auto (Copilot picks the model)", since Auto decides which model answers. (This broke routing; fixed in 0.1.1.)
