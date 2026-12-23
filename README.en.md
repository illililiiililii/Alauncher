<div align="center">
  <h1><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:BBF7D0,55:86EFAC,100:5BD68C&amp;height=205&amp;section=header&amp;text=ALauncher&amp;fontColor=0B351A&amp;fontSize=88&amp;fontAlignY=40" alt="ALauncher" width="100%"></h1>
  <p><strong>Minecraft: Java Edition, your way.</strong></p>
  <p>A Minecraft: Java Edition launcher for Windows x64 and Linux x86-64 (AppImage). Create game setups, manage content, and back up your changes.</p>
  <p><a href="https://github.com/illililiiililii/Alauncher/releases"><img src="https://img.shields.io/badge/Windows%20%7C%20Linux%20downloads-005F10?style=for-the-badge" alt="Windows and Linux downloads" height="32"></a></p>
  <p><a href="README.md">한국어</a> · English</p>
  <p><a href="https://github.com/illililiiililii/Alauncher/releases/latest">Latest stable release</a> · <a href="#screenshots">Screenshots</a> · <a href="#current-features">Current features</a> · <a href="LICENSE.md">License</a> · <a href="https://Alauncher.kro.kr">Alauncher.kro.kr</a></p>
</div>

## Downloads · 0.3.6

- **Windows x64:** [Installer](https://github.com/illililiiililii/Alauncher/releases/download/v0.3.6/ALuncher-0.3.6-windows-x64-setup.exe) · [Standalone executable](https://github.com/illililiiililii/Alauncher/releases/download/v0.3.6/ALuncher-0.3.6-windows-x64.exe)
- **Linux x86-64:** [AppImage](https://github.com/illililiiililii/Alauncher/releases/download/v0.3.6/ALauncher-0.3.6-x86_64.AppImage). Make the file executable before opening it and install a system Java runtime compatible with your game version.

[0.3.6 release notes](https://github.com/illililiiililii/Alauncher/releases/tag/v0.3.6) · [Download SHA-256 checksums](https://github.com/illililiiililii/Alauncher/releases/download/v0.3.6/SHA256SUMS.txt) · [Signed update metadata](https://github.com/illililiiililii/Alauncher/releases/download/v0.3.6/update.json) · [All releases](https://github.com/illililiiililii/Alauncher/releases)

If you use 0.3.2 through 0.3.5, see **Settings → About → Check for updates**. **If you use 0.3.1, download the new version manually from the links above.** The [0.3.2 compatibility bridge](https://github.com/illililiiililii/Alauncher/releases/tag/v0.3.2) remains available.

### What's new in 0.3.6

- **Import world ZIPs** — Review a Java world and add it to a separate folder. Existing saves stay intact. Imports into older game versions are blocked if the world was saved in a newer version.
- **Add datapacks by world** — Choose a local ZIP or a supported stable Modrinth release. Check activation in the game after installation.
- **Keep pack files separate** — Personal mod updates skip files managed by a linked Modrinth pack. Files of unknown origin are never assumed to be personal mods.
- **Prepare a Fabric server** — Review server-compatible mods and required dependencies before creating a separate local server. Worlds, settings and accounts stay separate. You decide when to accept the EULA, start the server and open ports.
- **Multiplayer address book** — Assign an instance to each server. Join through the usual launch process on supported versions or copy the address.
- **Stop empty servers** — Enable this option on supported managed servers. After the last player leaves, the launcher waits for the chosen interval and checks again before stopping just the server.
- **Copy game settings** — Select supported sensitivity, field of view, sound and GUI scale options to copy between stopped instances.
- **Instance shortcuts** — Create desktop shortcuts from instance settings on Windows and Linux. Recreate shortcuts if you move the executable.
- **Fewer launch requests** — Reuse verified game metadata while retaining official checksum checks, account authentication and game file verification.

[Full release notes](docs/CHANGES-0.3.6.en.md)

### What's new in 0.3.5

- **Play a favorite world:** Pin a single-player world for quick launch on supported Java Edition instances. The normal Play action remains available.
- **Review pack and shader updates:** Check supported Modrinth installs together, then review each replacement before applying it.
- **Clean up and reconnect:** Review official client JARs unused by registered instances, or reconnect an independent instance moved on the same disk using its previously recorded folder identity.
- **Select several items:** Apply supported actions to selected mods, packs or shaders and save multiple screenshots to a folder. Preview and copy a diagnostic summary instead of sharing raw logs.

### What's new in 0.3.4

- **PC transfer file:** Save selected independent instances and supported worlds, mods, resource packs, and basic settings in a local `.almove` file. Restore them as separate instances on a new PC. Accounts and tokens are not included.
- **Storage relocation and Prism import:** Copy and verify supported independent instances on another internal drive before registering the new path. Originals are not deleted automatically. Import standard Vanilla or Fabric Prism instances.
- **Instance groups and screenshots:** Put an instance in more than one group. Browse PNGs from your registered instances in one newest-first Screenshots tab.
- **Mod review and recovery:** Check supported Modrinth releases before changing Minecraft versions and review recorded mod changes and launches. Undo one supported recent update with its saved previous file or try narrowing down Fabric conflicts in a separate instance without copying the original world.
- **Packs, shaders, and downloads:** Before downloading from Modrinth, compare the same filename and its `.disabled` form in the selected instance using the file size and SHA-512. Identical files are not downloaded again, and disabled files stay disabled. Failed or interrupted download records can open the relevant management screen.
- **Christmas decorations:** Snow falls across launcher tabs and settles on buttons, and holly decorates both corners of the front popup. Your theme stays the same. You can change the snow amount or turn off seasonal decorations.

<details>
<summary>Previous 0.3.3 changes</summary>

- **Local AI in the messenger:** Install a model on a supported Windows x64 setup to start a separate local AI conversation. Friend chats and account data are not sent to the model.
- **Save settings while playing:** Launch settings such as RAM take effect the next time you start the game. Some approved mod changes in isolated instances can be queued until the game exits.
- **Resource packs and project descriptions:** Find Modrinth releases for the selected Minecraft version and read basic HTML lists and Markdown in mod, pack, and shader descriptions.
- **Layout and seasonal icons:** Home widget editing is improved, and details scroll within their dialogs. The running window and supported Windows tray now use the seasonal icon. Desktop and pinned shortcuts keep the base icon.

[0.3.3 release](https://github.com/illililiiililii/Alauncher/releases/tag/v0.3.3)

</details>

## Screenshots

[Switch tabs in the web preview](https://alauncher.kro.kr/#preview) · [View all screenshots](https://alauncher.kro.kr/#screenshots)

These screenshots show the Korean interface of 0.3.2 with sample data. Select an instance on Home to see the game version, mod loader, memory allocation, and a note about where you left off.

<p align="center">
  <a href="docs/images/0.3.2/home.webp"><img src="docs/images/0.3.2/home.webp" alt="Game library with a windmill landscape, a building reminder, and play history" width="100%"></a>
</p>

### Instances and direct chat

Manage each game setup separately. Once connected directly to a friend, press `Alt+M` to open a small chat window. The conversation shown here is an example.

<p align="center">
  <a href="docs/images/0.3.2/instances.webp"><img src="docs/images/0.3.2/instances.webp" alt="Five instances with different versions, loaders, and favorites" width="49%"></a>
  <a href="docs/images/0.3.2/chat.webp"><img src="docs/images/0.3.2/chat.webp" alt="A sample conversation about building a bridge in the lower-right corner of Home" width="49%"></a>
</p>

### Find a mod and transfer key bindings

Search across instances to see where a mod is installed and whether it’s enabled. Compare the default controls shared by two instances and transfer only the bindings you choose.

<p align="center">
  <a href="docs/images/0.3.2/mod-search.webp"><img src="docs/images/0.3.2/mod-search.webp" alt="Sodium search results showing versions and enabled status across two instances" width="49%"></a>
  <a href="docs/images/0.3.2/keys.webp"><img src="docs/images/0.3.2/keys.webp" alt="Comparing sprint and inventory keys with only sprint selected for transfer" width="49%"></a>
</p>

[Earlier screenshots](docs/images/0.3.0) · [Archived development preview](https://github.com/illililiiililii/Alauncher/releases/tag/v0.2.13)

## Current features

Some features and requirements vary by platform, Minecraft version, and loader.

### Instances and launching

- Create, duplicate, delete, and favorite instances for different Minecraft versions and mod loaders. Search your instances, show only favorites, or organize instances into more than one group.
- Choose Vanilla, Fabric, Forge, NeoForge, or OptiFine. Availability depends on the version and loader combination. You can also import supported custom version JSON files and find or install a compatible Java runtime.
- Use a separate game folder, explicitly opt into the official Minecraft folder, or share selected folders with another instance. You can also copy an existing official launcher installation and the worlds, settings, and content you choose into a separate instance.
- Set Java, RAM, JVM arguments, resolution, and fullscreen per instance. Create, edit, duplicate, delete, or export launch presets as shareable JSON. Use a preset once or make it the default. Choose what the launcher window does when the game starts.
- Play or jump to content management or settings after creating an instance. Track progress, cancel preparation, and review job history.

### Accounts and skins

- Sign in with Microsoft and switch the default account used by the launcher. The app checks Minecraft ownership and the Java profile and protects sign-in credentials with the operating system’s credential store (such as Windows Credential Manager). Offline profiles are available for local testing.
- Preview PNG skins on classic (Steve) and slim (Alex) 3D models. Rotate or zoom in, switch between full-body and face views, try animations, adjust capes and backgrounds, and save the preview as a PNG. Review the target account and changes before applying a skin.

### Content discovery and installation

- Browse or search Modrinth for mods, modpacks, resource packs, and shaders. Use automatic or manual search, categories, pagination, and sorting by downloads, relevance, newest uploads, recently updated, or followers.
- Read project descriptions, licenses, screenshots, changelogs, and published compatibility details. Paste a Modrinth project or version link, or pick the release and target instance from the catalog.
- Save favorites and recent views by content type on this PC. Choose shortcuts for popular or recently uploaded resource packs and shaders, or for shaders in lower-load categories. You can also turn off or clear history by content type.

### Mods and packs

- Add multiple local JARs, organize installed mods in virtual folders, and enable or disable them in batches. Review known dependencies, conflicts, and file changes before installing, removing, or updating mods.
- Pin individual mod versions. Set launcher-wide, per-instance, or per-mod update policies for stable releases, beta, alpha, holding the current version, or notifications only.
- Import or export supported `.mrpack` files, compare a pack with the current instance, and sync after a backup. Check tracked packs for updates or repair only the selected missing or damaged JARs.
- Add resource-pack and shader ZIP files from Modrinth or your PC, enable or disable them, and archive or restore them. Using shaders in Minecraft requires a compatible Iris or OptiFine setup.
- Reuse verified Modrinth JARs from the shared cache to avoid downloading the same file again.

### Worlds, screenshots, and playtime

- View world names, icons, versions, game modes, last played dates, and sizes by instance, and open their folders. The World Center is read-only.
- Browse PNGs from multiple instances in one newest-first tab, or view screenshots for an individual instance. Open screenshots or save a copy without changing the originals.
- Review total and per-instance playtime and recent launches on this PC. Playtime measures how long the game process was running.

### Backups, storage, and downloads

- Make manual snapshots or opt into automatic backups while the launcher is idle. Review and restore earlier snapshots, and set how many to keep. Supported mod, pack, and graphics changes use a protective backup before applying.
- View drive and launcher storage separately. Inspect individual files, select eligible caches or archived items for cleanup, and estimate the space you can reclaim. You can also move launcher data using a verified copy.
- Check download progress and job history. Pause, resume, or cancel supported jobs. The launcher verifies downloaded files against the hashes required for each job.

### Personalization and accessibility

- Move, resize, hide, or pin home widgets. Save layout presets or reset the layout. Put play controls, recent or favorite instances, screenshots, downloads, and worlds where you want them.
- Choose light, dark, or system appearance, design themes including Classic, and animation settings. Use collapsible navigation, keyboard navigation, `Ctrl+K` quick actions, and settings search.

### Optimization and troubleshooting

- Inspect CPU, GPU, memory, storage, Java, and game settings. Get RAM, JVM, graphics, and compatible performance-mod recommendations. Review supported RAM or graphics changes before applying them and restore earlier settings when needed.
- Opt into CPU and memory monitoring for the game process. Review relevant logs and crash reports, possible causes, suggested fixes, and supported file checks or repairs.
- The optional local AI assistant can help with mod searches, error explanations, and draft settings after you install a model on compatible hardware. Applying changes requires your review.

### Direct friends and servers

- Use a direct invite to add a temporary friend and chat while both launchers are directly connected. You can also remove or block friends. Account-based online friends and messaging are not available in this release.
- In the experimental LAN invitation feature, invite a friend to a single-player world you have opened to LAN. Both players need a directly reachable network connection and matching Minecraft and loader versions. Join through **Direct Connection** in Minecraft.
- Set up dedicated servers on your PC using Vanilla, Paper, Purpur, Fabric, Forge, NeoForge, or a supported custom JAR. Manage the console, save and stop or restart, view and manage players and operator, allow, and ban lists, diagnose local connectivity, and back up server data. Minecraft EULA acceptance is required to start a server.

### Launcher updates

- Check manually under **Settings → About → Check for updates** or turn on automatic checks. Manual checks can also include development previews.
- Checking for updates does not apply them. Updating a supported package requires your approval; the launcher then verifies the signature and file integrity. If you use 0.3.1 or a build pinned to the previous signing key, download the new version manually using the links above.

## License and contact

Official builds are free for personal use. The source code is private. Contact the rights holder and obtain a prior written agreement for source access, commercial use, or integration into another service. [License and agreement terms](LICENSE.md) · [Rights holder profile](https://github.com/illililiiililii)

<sub>ALauncher is an independent launcher and is not an official Mojang or Microsoft product.</sub>
