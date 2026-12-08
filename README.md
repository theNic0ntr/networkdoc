# Networkdoc

Plan and document network cabling in the browser: racks, rooms, switches, firewalls, patch panels, servers, UPS, access points and hosts. Ports are connected by drag & drop.

![Overview of the example project: two rooms with a rack each, switches, patch panel, server, UPS and hosts](docs/screenshots/plan.png)

## Features

**Planning**
- Ports: RJ45, SFP, SFP+, SFP28, QSFP+, QSFP28; patch and fibre panels with front and rear
- Cables: copper by category, fibre (OM1–OM5, OS2), DAC/AOC, transceivers
- Vendor-style device looks (colours and layout only, no logos), e.g. Cisco, UniFi, HPE, Aruba, Lancom, Sophos, Fortinet, Dell, APC, Eaton
- Configurable port numbering for two-row devices
- Server drives (2.5″/3.5″, size, HDD/SSD) and RAID groups with usable capacity
- Multi-select, align, duplicate; device templates
- Several plans; the built-in example stays as a tutorial

**Network**
- Trace a link across patch panels with one click
- VLANs (access/trunk), subnets, gateways, duplicate IPs, next free IP
- Logical topology: generated automatically, with a network-only view (switches, routers, firewalls)
- Connection test (ping/trace): simulated packet along the documented path, shows where and why it fails; works without IPs as a route trace
- Spanning tree (RSTP): root bridge, port roles, blocked ports, path costs, hop and timer budgets
- Failure analysis: simulate a failing device, cable, rack or room (power included); list of single points of failure

**Power and inventory**
- PDUs, UPS load and runtime, A/B power supplies, redundancy checks
- PoE budget per switch with load warnings
- Inventory: serial and inventory number, firmware, warranty date, web interface link
- Lifecycle: purchase year, outdated and EOL marking

**Checks**
- Speed, transceiver range, fibre and connector type, 100 m copper limit, PoE, LAG/STP, VLAN path, warranty expiry

**Lists and export**
- Patch list, patch layout per switch, devices, VLANs & IPs, power, materials, inventory, failure analysis – all as CSV
- PDF documentation with cover page, table of contents, plan, racks, topology and all lists
- Labels for cables, ports and devices (A4, label printer, cable flags), optional QR code
- Plan as SVG/PNG, project as JSON
- Device import from CSV (e.g. Excel) or an Nmap XML scan

**Collaboration**
- Live editing with field-level merge, presence, cursors and selections of others
- Chat and device comments
- Version history with named versions, auto backups, detailed comparison and restore
- Shows who created and last edited each device, cable, rack and room
- German and English UI (DE/EN button); translations in `scripts/i18n_en.py`

## Screenshots

All images show the example project.

![Connection test: ping from a PC to a phone across patch panel, switches and firewall](docs/screenshots/ping.png)

<table>
<tr>
<td width="50%"><img src="docs/screenshots/strecke.png" alt="Selected switch port with the traced link to the PC"><br><b>Trace a link</b> across the patch panel</td>
<td width="50%"><img src="docs/screenshots/server-raid.png" alt="Server with eight SSDs in two RAID groups"><br><b>Server drives and RAID</b></td>
</tr>
<tr>
<td><img src="docs/screenshots/patchlegung.png" alt="Patch layout grouped by room, rack and switch"><br><b>Patch layout</b> per room, rack and switch</td>
<td><img src="docs/screenshots/topologie.png" alt="Generated logical topology"><br><b>Logical topology</b></td>
</tr>
<tr>
<td><img src="docs/screenshots/plaene.png" alt="Plan menu with several plans"><br><b>Several plans</b></td>
<td><img src="docs/screenshots/angelegt-bearbeitet.png" alt="Created by / last edited by footer"><br><b>Created and edited by</b></td>
</tr>
<tr>
<td><img src="docs/screenshots/rstp.png" alt="Three switches in a ring with RSTP roles and a blocked port"><br><b>Spanning tree (RSTP)</b></td>
<td><img src="docs/screenshots/vlans-ips.png" alt="VLAN and IP address list"><br><b>VLANs and IP addresses</b></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="docs/screenshots/handy.png" alt="Phone view" width="260"><br><b>On the phone</b></td>
</tr>
</table>

![PDF documentation: cover page, table of contents and patch layout](docs/screenshots/pdf.png)

## Run on a server (Docker)

```bash
git clone https://github.com/theNic0ntr/Networkdoc.git
cd Networkdoc
docker compose up -d --build
```

- App on `http://<server>:8080`
- Plans are stored in the `daten` volume (`/data/plans/<id>.json`)
- Live updates via Server-Sent Events (`/api/live`), polling every 30 s as fallback

### Sign-in

Without accounts, anyone who can reach the server can edit. Add accounts in `docker-compose.yml`:

```yaml
    environment:
      AUTH_USERS: "theNic0ntr:a-long-password,anna:another-password"
```

- HTTP Basic Auth – put a reverse proxy with HTTPS in front if the server is reachable from outside
- Without accounts, everyone picks their own name (click your circle top right)

Caddy example (automatic certificate):

```
net.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

nginx: don't buffer `/api/live` (`proxy_buffering off;`, long `proxy_read_timeout`).

### Settings

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | Port inside the container |
| `AUTH_USERS` | – | Accounts: `name:password,name2:password2` (no comma in passwords) |
| `AUTH_USER` / `AUTH_PASSWORD` | – | Single account, both required |
| `DATA_DIR` | `/data` | Plans (`plans/`), chat and comments (`talk/`), backups (`backups/<id>/`), deleted plans (`papierkorb/`) |
| `BACKUPS` | `50` | Number of backups kept (`0` = none) |
| `BACKUP_MINUTES` | `10` | At most one backup per period |
| `MAX_PLAN_MB` | `20` | Maximum plan size |

### Backups

- Automatic copy per plan before overwriting (`/data/backups/<id>/`), named versions as `named-*.json`
- Deleted plans go to `/data/papierkorb/`; to restore, move the file back to `/data/plans/<id>.json` and restart
- Manual backup: **File → Save project** (JSON), restore with **File → Load project**
- Copy the volume: `docker compose cp networkdoc:/data ./backup`

### Update

```bash
git pull
docker compose up -d --build
```

Prebuilt images (amd64, arm64 incl. Raspberry Pi): `ghcr.io/thenic0ntr/networkdoc:latest`. For a fixed version, use the release's Git tag as image tag.

Coming from the old name (`switch-verkabelung`):
- Run `docker compose up -d --build --remove-orphans` once – the container was renamed
- Keep the existing folder name, otherwise Docker Compose creates a new, empty data volume
- The old image name `ghcr.io/thenic0ntr/switch-verkabelung` is still published for now; switch to `networkdoc` when convenient

### Without Docker

Node.js 20 or newer, no other packages:

```bash
node scripts/build.mjs
DATA_DIR=./data node server/server.js
```

## Structure

```
src/          App sources: head.html, base.css, extra.css, body.html, app.js, i18n, fonts
src/vendor/   jsPDF, jsPDF-AutoTable, qrcode-generator (MIT, loaded on demand)
scripts/      build.mjs bundles everything into one HTML file; i18n_en.py builds the English dictionary
server/       server.js – serves the app and stores plans (Node built-ins only)
dist/         Build output (not in the repository)
```

`node scripts/build.mjs` creates:
- `dist/public/` – server version with local fonts, saves via the API
- `dist/artifact.html` – single file that also runs without a server (localStorage); published as a Claude artifact it shares one live plan with everyone it's shared with

## License

Code: all rights reserved. Font: Hanken Grotesk, SIL Open Font License 1.1 (`src/fonts/OFL.txt`). Bundled libraries: MIT, see `src/vendor/LICENSES.txt`.
