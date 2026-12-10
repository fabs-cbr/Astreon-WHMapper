# Astreon Wormhole Mapper

A private, zero-setup wormhole mapper for solo players and small groups. It follows your characters through ESI, draws each system and connection you jump through, keeps your signatures, and counts down to the latest time each wormhole can collapse.

Free to use. No account, no sign-up, no setup beyond logging in with EVE.

<img width="1440" height="810" alt="AstreonMapper" src="https://github.com/user-attachments/assets/8ef405cc-b5db-437b-a0fc-700788397ab7" />



**Install**

- Install Python 3.9 or newer, from the Microsoft Store or python.org. No extra packages are needed.
- Download the zip. Before extracting it, right-click it, choose Properties, tick Unblock and click OK. Otherwise Windows may block the start file.
- Extract the zip anywhere you like.
- Double-click Create shortcut.bat once. It puts an "Astreon Wormhole Mapper" shortcut, with a wormhole icon, on your desktop. Run it again if you move the folder.
- Start the mapper from that shortcut, or with start.bat. A console window opens and your browser shows the map at http://localhost:8765.
- Click + Character and log in with EVE. Do this once for each character you want to track.

Keep the console window open while you play. Close it to stop the mapper.
On Linux or ChromeOS, run python3 mapper.py.

**Usage**

Tracking: Jump through a wormhole and both systems and the connection appear. Gate jumps, clone jumps and pod deaths are ignored.

Lifetime: The line colour is the lifetime, in the game's own colours: amber under 1 day, orange under 4 hours, red under 1 hour, and bright red and dashed once expired. Behind it runs a countdown to the latest time the hole can collapse, so the colour moves on by itself. Open the wormhole's info window in game and click the matching lifetime on the connection, either by right-clicking it or in the side panel. The countdown then restarts from the top of that band. The hourglass on the connection is hollow while the lifetime is only an estimate, and filled once you have confirmed it. Hover over a connection, or select it, to see the time left.

Mass: Set by hand from the info window: blue above 50%, orange below 50% and red below 10%, matching the game. It is the small square on each connection, with a note of when you last set it. It never changes the line colour.

Signatures: Select a system, press Ctrl+A then Ctrl+C in the probe scanner, and press Ctrl+V in the mapper. New signatures are added and known ones are updated. Signatures missing from the paste are struck through until you remove them.

Signature labels: Wormhole rows are highlighted in the signature list. Set a wormhole's "Leads to", and its three letters appear on the map at that end of the connection. You can then read the route without opening each system.

Wormhole type: Set a signature's type and where it leads. The connection then knows its exact lifetime and which ships fit.
Exits: With nothing selected, the side panel lists every known-space system on the map. Each one shows its jumps through the chain from your home system and its jumps to the nearest trade hub.
Editing: Drag systems to arrange them. Shift-drag from one system to another to connect them. Ctrl+Z undoes the last change.


What ESI cannot tell you:
ESI does not expose a wormhole's remaining lifetime or mass, or which signature you jumped through. The countdown is always "no later than", and mass is always what you last set.

Logging in, and what the mapper can see:
The mapper logs in through its own EVE application, "Astreon Wormhole Mapper". When you click + Character, the EVE login page asks you to allow three permissions:

esi-location.read_location.v1: which system you are in
esi-location.read_online.v1: whether you are online
esi-location.read_ship_type.v1: which ship you are flying

That is all it can read. It cannot see your wallet, assets, mail or anything else, and it cannot act in game. The login is sent back only to http://localhost:8765 on your own PC. Your login tokens are stored only in the userdata folder.

To revoke access at any time, remove the character in the mapper, or use FC's page at https://community.eveonline.com/support/third-party-applications/.

**Your data**

Everything you create lives in the userdata folder next to the app:

map.json is the map. It is saved after every change and stays until you clear it. Closing the app loses nothing.
backups/ holds the last 20 copies, taken at start, every six hours and each time you press Save.
account.json holds your login tokens. Never share this file or upload it anywhere.

To move the mapper to another PC, copy the whole folder. To update the mapper, replace everything except the userdata folder.

Files
mapper.py is the whole server: storage, map rules, EVE login, tracking and the local web server.
static/ is the page: index.html, app.js, style.css (layout) and theme.css (colours, fonts, shapes). Fonts and the icon are bundled, so the mapper works offline apart from talking to EVE.
data/universe.json is the static universe data. tools/build_data.py rebuilds it when FC changes the map.
tests/ checks the map rules. Run python -m unittest discover tests.


**Credits and licence**

The Astreon Wormhole Mapper is released under the MIT License. See LICENSE.

Wormhole type and system data come from the Wanderer project (MIT License). See data/NOTICE.txt and data/LICENSE-Wanderer.txt.
The Space Grotesk and JetBrains Mono fonts are used under the SIL Open Font License 1.1. See the licence files in static/fonts.
Universe data comes from FC's static data export.

EVE Online and the EVE logo are the registered trademarks of FC hf. All rights are reserved worldwide. All other trademarks are the property of their respective owners. EVE Online, the EVE logo, EVE and all associated logos and designs are the intellectual property of FC hf. This project is not affiliated with, endorsed by or connected to FC hf.
