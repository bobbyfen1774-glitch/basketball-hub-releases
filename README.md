# Basketball Hub releases

This repository only hosts signed Basketball Hub release files (Windows installer, automatic-update package and
its signed manifest). It contains no source code.

- First install: download `BasketballHub-Setup-<version>.exe` from the latest release and run it.
- Updates: the installed app checks the latest release automatically, verifies the manifest signature and the
  installer's SHA-256 before offering the update, and never installs during live games.
