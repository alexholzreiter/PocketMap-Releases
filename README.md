<p align="center"><img src="screenshots/pocketmap-icon.png" width="80" alt="PocketMap"></p>

# PocketMap

**Your WoW map on a second screen.** Explore, plan routes and keep your personal Nemesis journal on your desktop, tablet or another device on the same local network.

[**Download the latest release →**](https://github.com/alexholzreiter/PocketMap-Releases/releases/latest) · [Release history](https://github.com/alexholzreiter/PocketMap-Releases/releases)

![PocketMap map view with resource markers and travel connections](screenshots/hero.jpg)

## Download and install

| Platform | Choose this installer |
| --- | --- |
| macOS · Apple Silicon | The `darwin-aarch64.dmg` download · macOS 13 or later |
| macOS · Intel | The `darwin-x86_64.dmg` download · macOS 13 or later |
| Windows · 64-bit | The `windows-x86_64.exe` download · WebView2 is installed if needed |

Open the DMG and drag **PocketMap** into Applications on macOS, or run the EXE on Windows. The installer filenames also include the version number.

Already using PocketMap? Open **Setup / Updates → Check for updates → Install update**. Your settings and saved data are preserved. No GitHub account is required to download or update.

## Highlights

<table>
<tr>
<td width="50%" valign="top">
<h3>Plan your gathering routes</h3>
<a href="screenshots/routes.jpg"><img src="screenshots/routes.jpg" alt="PocketMap gathering route editor with named waypoints"></a>
<p>Create gathering loops, draw your own routes and arrange waypoints. Routes and travel times are straight-line estimates.</p>
</td>
<td width="50%" valign="top">
<h3>Find places across saved maps</h3>
<a href="screenshots/search.jpg"><img src="screenshots/search.jpg" alt="PocketMap search showing repair services and destinations"></a>
<p>Search places, services, gathering locations and personal pins. Use map profiles and import coordinates to prepare your next trip.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Remember your Nemesis</h3>
<a href="screenshots/nemesis.jpg"><img src="screenshots/nemesis.jpg" alt="PocketMap Nemesis journal with personal notes, incidents and death-location pins"></a>
<p>Choose whom to remember after a detected PvP death. Keep notes and recorded death locations; the addon can alert you when it recognises that player again.</p>
</td>
<td width="50%" valign="top">
<h3>See where you have been</h3>
<a href="screenshots/explore.jpg"><img src="screenshots/explore.jpg" alt="PocketMap exploration view with a player trail and path heatmap"></a>
<p>Follow your recent trail, view your path heatmap and revisit saved locations. Browse previously saved map data while WoW is closed.</p>
</td>
</tr>
</table>

Additional tools include a group overview, dungeon maps and boss progress, personal pins, and optional QuestieDB and Polestar integration. Available player positions depend on the data exposed by WoW; missing positions are not estimated.

*Screenshots show preview views with sample data. Feature availability depends on the installed version.*

## Get connected

1. Open PocketMap and select your local WoW installation.
2. Install the companion addon through desktop setup, then restart WoW completely.
3. Log in to WoW and open the map on your computer. To use a tablet or another device, scan the pairing QR code while connected to the same local network. Keep the desktop app running.

QuestieDB and Polestar are optional companions that can add gathering locations, services and navigation targets. Map images are read from your own local WoW installation; they are not bundled with the desktop app.

## About these downloads

This public repository hosts official PocketMap installers and signed update manifests. The application source is maintained separately. Files such as `latest.json`, `.sig` and `app.tar.gz` are used by the integrated updater; for a first installation, choose the DMG or EXE instead.

These are test releases. macOS packages are currently ad-hoc signed and not notarised. Windows installers do not yet have a publisher certificate; Windows security settings may block installation. Update-package signatures are separate from operating-system publisher signing. See the release notes for each version.

Map artwork © Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment. PocketMap is an independent companion project and is not affiliated with or endorsed by Blizzard Entertainment.
