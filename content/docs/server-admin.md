---
title: "Server Administration"
weight: 20
---

This page covers how to set up and run a dedicated Quetoo server on Debian or Fedora Linux.

## Installation

Download the `quetoo-server` and `quetoo-data` packages from their respective Releases pages and install them together. Packages are built for `x86_64` and `aarch64`. `quetoo-server` conflicts with the `quetoo-client` package, so a machine has one or the other:

```sh
# Debian / Ubuntu
sudo apt install ./quetoo-server-x86_64-pc-linux.deb ./quetoo-data_*_all.deb

# Fedora / RHEL
sudo dnf install ./quetoo-server-x86_64-pc-linux.rpm ./quetoo-data-*.noarch.rpm
```

- Engine packages: [github.com/jdolan/quetoo/releases](https://github.com/jdolan/quetoo/releases)
- Data packages: [github.com/jdolan/quetoo-data/releases](https://github.com/jdolan/quetoo-data/releases)

`quetoo-server` and `quetoo-data` have independent release cycles — install the latest of each.

---

## Service Management

The `quetoo-server` package installs a systemd template unit `quetoo-dedicated@.service` and a default instance configuration at `/etc/quetoo-dedicated/default.cfg`.

Each `.cfg` file in `/etc/quetoo-dedicated/` represents one server instance. Lines are in Quake console format, and each one is passed to `quetoo-dedicated` with a `+` in front, so any console command works: `set key value`, `game ctf`, `map edge`. Blank lines are ignored, and so is everything after a `//` on a line. Do not use `#` comments.

Edit the default instance configuration to suit your server:

```
// /etc/quetoo-dedicated/default.cfg
set net_port 1998
set sv_hostname "My Quetoo Server"
set sv_public 1
set rconPassword "secret"
```

Enable and start the default instance:

```sh
sudo systemctl enable --now quetoo-dedicated@default
```

Manage the service:

```sh
sudo systemctl start   quetoo-dedicated@default
sudo systemctl stop    quetoo-dedicated@default
sudo systemctl restart quetoo-dedicated@default
sudo systemctl status  quetoo-dedicated@default
```

### Multiple Instances

To run multiple server instances, create a `.cfg` file per instance and enable each one:

```sh
# Create a CTF instance on port 1999
sudo cp /etc/quetoo-dedicated/default.cfg /etc/quetoo-dedicated/ctf.cfg
# Edit /etc/quetoo-dedicated/ctf.cfg: set net_port 1999, and add the line: game ctf
sudo systemctl enable --now quetoo-dedicated@ctf
```

The game is a command, so the line MUST be `game ctf`, not `set game ctf`. With `set game ctf`, the server crashes when it starts.

Each instance is managed independently. A typical three-server VPS might have `default.cfg` (FFA, port 1998), `ctf.cfg` (CTF, port 1999), and `instagib.cfg` (Instagib, port 2000).

### Attaching to the Console

Each dedicated server instance runs inside a named `screen` session. The `quetoo-attach` command lets any `sudo`-capable user attach to the live server console:

```sh
quetoo-attach           # attaches to the "default" instance
quetoo-attach ctf       # attaches to the "ctf" instance
```

Detach with **Ctrl-A D** without stopping the server.

### Checking Status

`quetoo-status` queries a running server over UDP and prints its status, without needing the console:

```sh
quetoo-status                  # the server on localhost:1998
quetoo-status myserver:1999
quetoo-status --num-humans     # just the number of human players
```

### Logs and Crashes

Each instance writes its log to `/var/lib/quetoo/.local/share/WickedOldGames/Quetoo/logs/<instance>.log`, for example `logs/default.log`. A server that stops is restarted by systemd after five seconds, and each start keeps the logs of the previous ten runs as `<instance>.log.1` (the newest) to `<instance>.log.10`.

If a server crashes, it writes a crash report with a backtrace to the end of its log, and also to `<instance>-crash.log` in the same directory. The crash log is never truncated or rotated, so it holds every crash of the instance. To see why a server restarted:

```sh
sudo tail -n 60 /var/lib/quetoo/.local/share/WickedOldGames/Quetoo/logs/default-crash.log
```

When you report a crash, you SHOULD include the crash report and the end of the log of the run that crashed (`<instance>.log.1` if the server has restarted since).

To give a server that you start by hand its own log, pass `-l <path>` (or `--logFile <path>`). A relative name goes in the `default` directory of the user directory, and an absolute path is used as given. The crash log takes the same name with `-crash` added.

---

## Updates

`quetoo-update` fetches the latest release versions of `quetoo-server` and `quetoo-data` from GitHub independently, installs any that are out of date, and restarts all running instances.

Run it manually to update immediately:

```sh
sudo quetoo-update
```

For automatic updates, add it to root's crontab with `--wait-for-empty`. The server will update within 15 minutes of a new release, but only once all human players have disconnected:

```sh
sudo crontab -e
```

```
*/15 * * * * /usr/bin/quetoo-update --wait-for-empty >> /var/log/quetoo-update.log 2>&1
```

---

## Running a Dedicated Server

Quetoo ships with a `quetoo-dedicated` binary for headless server operation. You can also launch it directly from the command line:

```bash
quetoo-dedicated +set sv_hostname "My Server" +map edge
```

You can pass any cvar as a `+set key value` argument at startup, and any command (like `map`) with `+command`.

### Minimal Startup Example

```bash
quetoo-dedicated \
  +set sv_hostname "Fragfest" \
  +set sv_maxClients 16 \
  +set sv_public 1 \
  +map edge
```

---

## Key Server Cvars

### Network

| Cvar | Default | Description |
|------|---------|-------------|
| `net_port` | `1998` | UDP port the server listens on |
| `sv_hostname` | `Quetoo` | Server name shown in the browser |
| `sv_public` | `0` | Set to `1` to advertise on the master server |
| `sv_statsUrl` | `https://giblets.quetoo.org` | Where a public server posts per-match stats. Requires `sv_public 1`. Set to `0` to disable |
| `sv_voice` | `1` | Relay voice chat between clients |
| `sv_voiceRate` | `4000` | Per-client voice chat budget, in bytes per second |

### Capacity

| Cvar | Default | Description |
|------|---------|-------------|
| `sv_maxClients` | `64` | Maximum simultaneous players |
| `sv_minClients` | `0` | Number of clients (human + bot) the game fills to; `default` lets each map decide; see [Bots](#bots) |
| `sv_maxEntities` | `1024` | Maximum entities; rarely needs changing |
| `sv_timeout` | `20` | Client connection timeout in seconds |

### Security

| Cvar | Default | Description |
|------|---------|-------------|
| `rconPassword` | *(empty)* | Password for remote console access (`rcon`). Set this to allow trusted admins to run server commands remotely. |
| `g_adminPassword` | *(empty)* | In-game admin password (set with `admin <password>`) |

### Game Modules

Some modes are a separate game module rather than a cvar. A module is selected with a `game`
line in the instance `.cfg`, which the wrapper passes as `+game <name>`:

```
game ctf
```

Quetoo ships `default`, `ctf`, `lithium` and `race`. A module brings its own maps, rules and
cvars, so `g_captureLimit` below only applies under `ctf`.

### Game Rules

| Cvar | Default | Description |
|------|---------|-------------|
| `g_fragLimit` | `default` | Frags needed to win the level |
| `g_timeLimit` | `default` | Minutes per level |
| `g_captureLimit` | `default` | Flag captures to win (CTF) |
| `g_gravity` | `default` | World gravity |
| `g_gameplay` | `default` | Game variant: `default`, `deathmatch`, `instagib` or `arena`. Prefix with `team_` for team play, e.g. `team_deathmatch`. `default` defers to whatever the level asks for |
| `g_numTeams` | `default` | Number of teams (auto-detected by default) |
| `g_movement` | `default` | Player movement: `quetoo`, `race`, `quake`, `quake2` or `quake3`. `default` defers to the level |
| `g_items` | `default` | Item conversion: `quetoo`, `quake` or `quake2`. `default` defers to the level. Applied on a full map reload |
| `g_autoJoin` | `1` | Automatically assign players to teams |
| `g_weaponStay` | `0` | Weapons stay after pickup instead of respawning |
| `g_spawnProtection` | `0` | Spawn protection duration in seconds; it ends when the player fires |
| `g_spawnFarthest` | `1` | Spawn players as far as possible from enemies |
| `g_ammoRespawnTime` | `20.0` | Ammo respawn interval in seconds |
| `g_weaponRespawnTime` | `5` | Weapon respawn interval in seconds |
| `g_friendlyFire` | `1` | Factor of the damage that teammates can deal to one another |
| `g_fallDamage` | `1` | Scales fall damage; `0` disables it |
| `g_respawnDelay` | `1.8` | Least time in seconds from death to respawn |
| `g_forceRespawn` | `0` | Respawn a dead player after this many seconds without a press of attack; `0` disables it |
| `g_motd` | *(empty)* | Message of the day, shown to clients when they connect |
| `g_vote` | `1` | Whether clients may call votes. See also `g_voteTime` (30), `g_voteThreshold` (0.5) and `g_voteCooldown` (60) |

### Level Settings

`sv_minClients`, `g_fragLimit`, `g_timeLimit`, `g_captureLimit`, `g_gravity`, `g_gameplay` and
`g_movement` are level settings. Each level resolves them in this order:

1. The cvar, if it is set to anything but `default`. This applies to every map.
2. The map's entry in the [map rotation](#mapslst-format).
3. The map's own worldspawn keys, which the mapper sets.
4. Quetoo's built-in value: 0 clients, 30 frags, 20 minutes, 8 captures, and the movement's
   gravity.

Leave a cvar at `default` to let each map decide. Set it only to force one value on every map.
Every level setting defaults to `default` except `sv_minClients`, which defaults to `0`. Set it to
`default` to let each map's `min_clients` decide. `items` and `num_teams` resolve the same way, from
`g_items` and `g_numTeams`.
The server log shows each value in effect and where it came from when a level starts, for example
`frag_limit: 30 (worldspawn)`.

---

## Bots

Quetoo has a built-in bot system that provides real opposition when human players aren't around. Bots are especially useful for **server seeding** — an empty server rarely attracts players, but a server with a few active bots is much more likely to draw people in.

### sv_minClients

`sv_minClients` sets the total number of clients (human + bot) the game fills to. The game adds bots to reach it, and removes them one by one as real players join, until all bots are gone.

```
// Keep 4 clients in the game at all times, on every map
set sv_minClients 4
```

`sv_minClients` defaults to `0`. Set it to `default`, and each map decides with its `min_clients` key, from the map rotation or from the map itself. A small duel map can ask for 2 clients and a large map for 8. A map that sets nothing gets no bots.

When the last human disconnects, bots fill back up within a few seconds. The count is capped by `sv_maxClients`, so you never need to worry about them conflicting.

### Choosing the Bots

A map can name the bots that join first with its `ai` key, from the map rotation or from the map itself. The names are separated by spaces. The named bots always join, even beyond `min_clients`. If `min_clients` asks for more, the rest are picked at random. When players join, unnamed bots leave before named ones.

```
{
    name aerowalk
    min_clients 2
    ai Bastard
}
```

The bots themselves are defined in `ai.lst`, in the `default/` game directory, in the same format as the map rotation. Each entry has a `name`, a `skin` and a `guid`, three traits from 0 to 1 (`skill`, `aggression` and `awareness`), and optional `color`, `helmet`, `shirt` and `pants` values. The file's header comment describes each key. To change the roster, copy `ai.lst` to the server's user data directory, as for the map rotation, and edit the copy.

Players can vote on the number of bots with `vote ai <count>`. The vote applies to the current map only.

A typical seeding configuration for a public server:

```
// /etc/quetoo-dedicated/default.cfg
set sv_hostname "My Quetoo Server"
set sv_public 1
set sv_maxClients 16
set sv_minClients 4   // always 4 players in the game
```

---

## Map Rotation

The server cycles through maps in rotation order when the frag limit or time limit is reached. The rotation is defined by a map list file — by default `maps.lst` from the game data. Set `sv_mapListShuffle 1` to pick the next map at random instead of in order.

### Copying the Default maps.lst

The installed game data includes a default `maps.lst` at:

```
/usr/lib/quetoo/share/quetoo/default/maps.lst
```

To customize the rotation, copy it to the server's user data directory and edit it there:

```sh
sudo -u quetoo mkdir -p /var/lib/quetoo/.local/share/WickedOldGames/Quetoo/default
sudo -u quetoo cp /usr/lib/quetoo/share/quetoo/default/maps.lst \
    /var/lib/quetoo/.local/share/WickedOldGames/Quetoo/default/my-rotation.lst
```

The user data directory takes precedence over the installed data, so your copy will be used without modifying the system files.

### Pointing the Server at Your Custom List

In `/etc/quetoo-dedicated/default.cfg`, add:

```
set sv_mapList my-rotation.lst
```

The filename is resolved from the `default/` game directory — no path prefix needed.

### maps.lst Format

Each map is an entry enclosed in `{ }`. Only `name` is required. The other fields are optional,
and set that [level setting](#level-settings) for that map only. The field names are the same
`snake_case` keys that mappers use in a map's worldspawn, and unlike cvars they are not camelCase:
`frag_limit`, not `fragLimit`. A cvar that is set to anything
but `default` still wins over them.

```
{
    name edge
}
{
    name aerowalk
    gameplay instagib
}
{
    name lavatomb
    min_clients 4
    frag_limit 20
}
{
    name pits
    gravity 600
    music quetoo/the_pits
}
```

**Supported fields:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Map filename (required) |
| `gameplay` | string | The gameplay mode, as for `g_gameplay`, e.g. `instagib` |
| `movement` | string | The player movement: `quetoo`, `race`, `quake`, `quake2` or `quake3` |
| `items` | string | Item conversion: `default`, `quetoo`, `quake` or `quake2` |
| `num_teams` | int | The number of teams, 2 to 4, in team gameplays |
| `min_clients` | int | The number of clients (human + bot) the game fills to |
| `ai` | string | The bots that join first, by name, separated by spaces |
| `frag_limit` | int | Frags needed to win |
| `time_limit` | float | Minutes per level |
| `capture_limit` | int | Flag captures to win (CTF) |
| `gravity` | float | World gravity |
| `music` | string | Music track to play on this map |

### Advancing the Map Manually

From the server console or via `rcon`:

```
map edge
```

---

## Remote Console (rcon)

If the server's `rconPassword` is set, admins can run commands remotely from a Quetoo client. Set the
same `rconPassword` on the client. When the client is not connected to the server, also set
`rconAddress` to the server's address:

```
set rconAddress myserver.example.com:1998
set rconPassword mypassword
rcon map edge
rcon status
```

---

## Firewall / Port Forwarding

Quetoo uses **UDP port 1998** by default. Open this port in your firewall and forward it on your router if hosting from a home network.

To list your server on the public master server, set:

```
+set sv_public 1
```

---

## Getting Help

Join the [Discord](https://discord.gg/unb9U4b) `#development` channel for help running a server.
