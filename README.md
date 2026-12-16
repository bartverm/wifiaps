# wifiaps

A live WiFi access point monitor for the Linux terminal, like wavemon's scan view, where you can give access
points your own names. You see "Living room" and "Office" instead of having to match MAC addresses by hand.

- One row per BSSID: your name, SSID, BSSID, vendor, band and channel, security, signal in dBm with a coloured bar,
  a signal history sparkline, and how long ago it was seen. The AP you are connected to is marked `*`, and its signal
  updates every second.
- When you name a BSSID, wifiaps offers to give the same name to the other BSSIDs that look like the same device
  (one AP usually broadcasts several, one per SSID and band). The closest matches are ticked already; ones that
  might be a neighbouring AP of the same make are listed unticked.
- A grouped view shows one line per named AP, with its best signal, the SSIDs it serves and its bands.

A single Python 3 file using only the standard library (`curses`). It needs `iw`.

The vendor comes from the IEEE OUI list in `/usr/share/hwdata/oui.txt` (package `hwdata`) or
`/usr/share/ieee-data/oui.txt` (`ieee-data` on Debian/Ubuntu); without either, the column shows `—`. Most extra
BSSIDs of an AP are locally administered MACs, which have no registered vendor: for those wifiaps uses the vendor of
a universal sibling BSSID it has seen or that you have named. The column is the first to go in a narrow terminal.

## Install

```sh
install -m 755 wifiaps ~/.local/bin/wifiaps
```

A full per-BSSID scan needs root. wifiaps runs `sudo -n /usr/bin/iw dev <iface> scan`, so allow exactly that
command without a password (replace `wlan0` if your interface has another name):

```sh
echo "$USER ALL=(root) NOPASSWD: /usr/bin/iw dev wlan0 scan" | sudo tee /etc/sudoers.d/wifi-scan
sudo chmod 440 /etc/sudoers.d/wifi-scan && sudo visudo -cf /etc/sudoers.d/wifi-scan
```

Without the rule, wifiaps falls back to `iw dev <iface> scan dump`, which shows only what is still in the kernel's
scan cache. With iwd, that is often just the AP you are connected to.

Why not `nmcli` or iwd? With NetworkManager on the iwd backend, `nmcli dev wifi list` shows placeholder BSSIDs,
and iwd reports signal per network, not per BSSID.

## Use

```sh
wifiaps                 # the live view
wifiaps --interval 15   # seconds between scans (default 8; every scan briefly leaves your channel)
wifiaps --keep 120      # seconds an AP stays listed after it was last seen (default 60)
wifiaps -i wlp2s0       # another interface (default: the first one `iw dev` lists)
wifiaps --once          # scan once, print a table and exit
```

| Key | Action |
|-----|--------|
| `↑` `↓` / `j` `k`, PgUp/PgDn | select |
| `n` | name (or rename) the selected AP; on a group, rename the group |
| Tab / `→` | in the name prompt: take the suggested existing name; Tab again cycles through the matches |
| `d` | remove the name |
| `g` | toggle the grouped view |
| Enter / Space | expand or collapse a group |
| `s` | sort by signal, name or channel |
| `f` | filter on name, SSID, BSSID or vendor |
| `r` | rescan now |
| `q` | quit |

Names are stored in `~/.config/wifiaps/names.json` (or under `$XDG_CONFIG_HOME`), as a plain JSON object you can edit
by hand:

```json
{
  "aa:bb:cc:00:11:22": "Living room",
  "aa:bb:cc:00:11:23": "Living room"
}
```

## License

MIT
