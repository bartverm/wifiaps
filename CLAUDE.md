# wifiaps

A live WiFi AP monitor TUI (like wavemon's scan view) where the user gives BSSIDs their own names.
User-facing docs are in README.md; open work is in TODO.md.

## Layout
- One executable Python 3 file, `wifiaps`, standard library only (curses). Keep it that way: no extra files or dependencies.
- Sections in the file, in order: names file, iw parsing, `Monitor` (background scan thread), helpers
  (`is_sibling`, formatting), `UI` (curses), once mode, `main()`.
- `~/.local/bin/wifiaps` is a symlink to this file, so a change is live as soon as the running instance is restarted.
- Names: `~/.config/wifiaps/names.json`, a JSON object BSSID → name. It holds the user's real data: don't write to it in tests.

## Decisions (don't undo without asking)
- Scans run `sudo -n /usr/bin/iw dev <iface> scan` via a narrow sudoers rule. Don't run the program as root
  and don't propose `setcap`: least privilege.
- No nmcli/iwd: on the iwd backend they give fake BSSIDs and per-network signal only.
- `is_sibling`: the first MAC byte may differ freely when either MAC is locally administered; at most one of the
  other five bytes may differ. Matches the user's APs (e.g. 74/7a/7e/82:.. with a per-band byte).
- No automatic naming of BSSIDs that appear later (it was added and removed on purpose). The "Same device?"
  picker leaves out siblings that already have the new name.

## Testing
- `python3 -I -m py_compile wifiaps`, then `./wifiaps --once` (real scan, prints a table).
- `./wifiaps --from-file FILE` parses saved `iw ... scan` output instead of scanning.
- UI code: load the file with `importlib.machinery.SourceFileLoader` and call `UI` methods on a stand-in object
  with a fake `scr` that feeds keys (this is how the name prompt was tested). Remove `__pycache__` afterwards.
- Say what was tested this way and what wasn't tried in the live view.

## Workflow
- Show the change and wait for the user to say "commit and push" before committing; then push to origin/main.
- Commit messages: a short subject, then the why. Update README.md when keys, options or behaviour change.
