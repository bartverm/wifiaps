# TODO

Open work for wifiaps. Start a session with "do the next item from TODO.md".
Move an item to Done when it is committed; its commit hash is added in the following commit.

## Next

## Ideas
- Sibling picker: don't pre-tick a candidate on the same band but another channel (one radio can't be on two).
  Would help with Cisco/Aruba neighbours that the MAC can't separate. Limits: no help across bands or for
  same-channel neighbours (common on 2.4 GHz); wrong for two radios in one band (tri-band), after a DFS or auto
  channel change, or for stale rows kept up to --keep seconds.

## Done
- [x] Offer all sibling BSSIDs when naming, not just 4 (27f9f05)
- [x] `--keep SECONDS`, default 60, for how long unseen APs stay listed (a46b66c)
- [x] Remove automatic naming of late-appearing BSSIDs (2c07aa4)
- [x] Don't offer siblings that already have the new name (d13b070)
- [x] Suggest existing names when naming an AP (5e0aa4d)
- [x] README: name suggestions in the keys table (7597a99)
- [x] Vendor column from the IEEE OUI list, via a universal sibling for local MACs (521d57e)
- [x] Sibling picker: pre-tick only close siblings; also match SSID-byte + band-step pairs (b66a43f)
