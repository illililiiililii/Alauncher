# What's new in 0.3.6

- **Import world ZIPs** — Review a Java world and add it to a separate folder. Existing saves stay intact. Imports into older game versions are blocked if the world was saved in a newer version.
- **Add datapacks by world** — Choose a local ZIP or a supported stable Modrinth release. Check activation in the game after installation.
- **Keep pack files separate** — Personal mod updates skip files managed by a linked Modrinth pack. Files of unknown origin are never assumed to be personal mods.
- **Prepare a Fabric server** — Review server-compatible mods and required dependencies before creating a separate local server. Worlds, settings and accounts stay separate. You decide when to accept the EULA, start the server and open ports.
- **Multiplayer address book** — Assign an instance to each server. Join through the usual launch process on supported versions or copy the address.
- **Stop empty servers** — Enable this option on supported managed servers. After the last player leaves, the launcher waits for the chosen interval and checks again before stopping just the server.
- **Copy game settings** — Select supported sensitivity, field of view, sound and GUI scale options to copy between stopped instances.
- **Instance shortcuts** — Create desktop shortcuts from instance settings on Windows and Linux. Recreate shortcuts if you move the executable.
- **Fewer launch requests** — Reuse verified game metadata while retaining official checksum checks, account authentication and game file verification.

Opening an imported copy in a newer game version can upgrade that copy. Back up important worlds first.

Shortcuts ask you to confirm the instance before the usual sign-in and launch flow. Registering a custom link handler is optional.

[ALauncher 0.3.6](https://github.com/illililiiililii/Alauncher/releases/tag/v0.3.6)
