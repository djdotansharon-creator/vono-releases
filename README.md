# VONO Releases

Published builds of the **VONO** player, for installation and for the player's
automatic update check.

This repository contains distribution files only. It holds no source code.

## Downloads

Always download VONO from the application itself or from the VONO website.
Those links point at the current build and carry the matching checksum.

| What | Where |
| --- | --- |
| Windows player | the Download button in the VONO web app |
| Android TV streamer (APK) | the Streamer download page in the VONO web app |
| Older builds | the Releases tab of this repository |

## Verifying a download

Every release lists the SHA-256 of each file, and each release also carries a
`SHA256SUMS.txt`. On Windows:

```
certutil -hashfile VONO-Player-Setup-<version>-x64.exe SHA256
```

The value must match the one published for that file. The player's own updater
performs this check automatically and refuses an installer that does not match.

## Code signing

Current Windows builds are not yet code-signed, so Windows may show an
"unknown publisher" warning on a manual download. Choose **More info** and then
**Run anyway**. Updates performed by the player itself are verified by checksum.

## Support

Contact VONO support through the application.
