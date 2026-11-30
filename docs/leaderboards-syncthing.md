# Leaderboards via Syncthing

RaceDay Scoring (RDS) on the race laptop writes leaderboard HTML files to a Syncthing folder shared
Send Only. The `syncthing` service in this stack receives them Receive Only into `leaderboards/`, which
WordPress serves read-only at `/wp-content/leaderboards/`. See
[louking/wordpress-docker#4](https://github.com/louking/wordpress-docker/issues/4) and
[louking/tm-csv-connector#174](https://github.com/louking/tm-csv-connector/issues/174).

## What protects the site

- Only the sync port (22000 TCP, and UDP for QUIC) is published. Local discovery (21027) is not.
- The GUI is published on the server's 127.0.0.1 only, and has a user and password.
- Syncthing runs as a dedicated non-root user that owns `leaderboards/` and nothing else.
- The folder's `.stignore` accepts only `*.html` files:

  ```
  *.html/**
  !*.html
  *
  ```

  Syncthing uses the first pattern that matches, and expands `!*.html` to include everything under a
  directory named `*.html` (e.g. `x.html/evil.php`), so the first line ignores those contents. Empty
  `*.html` directories and symlinks named `*.html` still sync.

  After changing the patterns in `docker-compose.yml` and deploying, run
  `docker compose up -d --force-recreate syncthing`. Compose doesn't recreate the container when only a
  config's content changes, so the old `.stignore` would stay. It is defined in `docker-compose.yml` (`configs:`),
  because deploy copies only that file to the server. Compose copies it into `leaderboards/.stignore`,
  owned by root and read-only, each time the container is created. Ignore patterns are local, so the
  sender can't change them. Edits made in the GUI are lost at the next container recreation.
- Apache doesn't run PHP, read `.htaccess` or follow symlinks in `wp-content/leaderboards`
  ([wordpress/zz-leaderboards-apache.conf](../wordpress/zz-leaderboards-apache.conf)). Syncthing syncs
  symlinks, and a symlink named `*.html` passes the `.stignore`.

Docker-published ports bypass firewalld, since Docker's firewalld integration puts them in its own
`docker` zone. A source-address restriction on 22000 would need a rule in the `DOCKER-USER` chain, not a
firewalld zone rule. The race hotspot's public address changes with the carrier, so a restriction may not
be practical.

## Before deploy

Syncthing runs only on prod. The service is in the `syncthing` Compose profile, which prod's `.env` turns
on with `COMPOSE_PROFILES=syncthing`. Sandbox's `.env` doesn't set it, so `docker compose pull` and
`up -d` skip the service there, and sandbox needs none of the steps below.

1. On the server, create a system user for Syncthing with no login and no home directory, e.g.
   `sudo useradd --system --no-create-home --shell /usr/sbin/nologin syncthing-lb`.
2. In the deploy directory, give it `leaderboards/`:
   `sudo chown -R syncthing-lb:syncthing-lb leaderboards && sudo chmod 755 leaderboards`.
   WordPress (`www-data`) only needs to read it.
3. Add to the server's prod `.env`, and to the repo's GitHub Actions prod environment:

   ```
   SYNCTHING_VER=2.1.7
   SYNCTHING_PUID=<id -u syncthing-lb>
   SYNCTHING_PGID=<id -g syncthing-lb>
   SYNCTHING_GUI_PORT=8384
   COMPOSE_PROFILES=syncthing
   ```

   Change `SYNCTHING_GUI_PORT` if 8384 is already in use on the server. If `SYNCTHING_PUID`/`PGID` are
   missing, Syncthing runs as `nobody` (65534) and can't write `leaderboards/`.
4. Bump `APP_VER`, then build and push the images, since the WordPress image changed.

Then deploy as usual (`fab -H <target-host> deploy prod`).

## Server Syncthing setup

Open an SSH tunnel to the GUI and browse to `http://localhost:18384`:

```
ssh -i <key-file> -N -L 18384:127.0.0.1:8384 <user>@<target-host>
```

The local port is 18384 because a PC running its own Syncthing already uses 8384. `-N` opens the
tunnel without a shell; Ctrl+C closes it. The key must be in OpenSSH format, not PuTTY's `.ppk`.

With PuTTY, use the `.ppk` key:

- **Session:** Host Name `<user>@<target-host>`.
- **Connection > SSH > Auth > Credentials:** set the private key file.
- **Connection > SSH > Tunnels:** Source port `18384`, Destination `127.0.0.1:8384`, Local, then
  **Add**. Leave "Local ports accept connections from other hosts" off.
- Optionally, **Connection > SSH:** check "Don't start a shell or command at all", the same as `-N`.

Save the session to reuse it. The tunnel stays open while the PuTTY window does. From a command prompt,
`plink -i <key-file>.ppk -N -L 18384:127.0.0.1:8384 <user>@<target-host>` does the same. Use
`127.0.0.1` as the destination, not `localhost`, which the server may resolve to `::1`. The GUI is
published on IPv4 only.

1. Decline anonymous usage reporting.
2. **Settings > GUI:** set the GUI user and password. Do this first.
3. **Settings > Connections:** turn off Global Discovery, Local Discovery, Enable Relaying and Enable NAT
   traversal. Set Sync Protocol Listen Addresses to `tcp://:22000, quic://:22000`. On first start
   Syncthing uses its defaults, so it contacts the public discovery servers and joins a relay until this
   is saved. Then run `docker compose restart syncthing`: on save, the new QUIC listener can fail with
   "address already in use" while the old one still holds UDP 22000. After the restart,
   `docker compose logs --since 1m syncthing` should show TCP and QUIC listeners on 22000 and no relay
   or discovery lines.
4. **Actions > Show ID:** note the server's device ID for the laptop.
5. **Add Remote Device:** paste the RDS laptop's device ID by hand. Leave addresses as `dynamic`, since
   the laptop connects to the server, not the other way. On the Sharing tab, keep **Introducer** and
   **Auto Accept** off.
6. Add the folder. Either accept the laptop's share offer when it appears, or use **Add Folder** with the
   same Folder ID as on the laptop. Set:
   - Folder Path: `/var/syncthing/leaderboards`
   - Sharing: the RDS laptop only
   - Advanced > Folder Type: **Receive Only**

   The Ignore Patterns tab, active only when editing a folder that already exists, should show the
   three patterns above. Don't edit them there.

   The Folder Path is the path inside the container, not the host path to `leaderboards/`. Syncthing
   can't change a folder's path afterwards, so a wrong path means removing the folder and adding it
   again. On the Sharing tab, leave the laptop's Encryption Password empty: a browser can autofill the
   GUI password there, and then the folder fails with "remote expects to exchange plain data, but
   local data is encrypted".

Deletes propagate from the laptop: if RDS clears its folder, the leaderboards on the site go away too. To
keep files the laptop deletes, turn on the folder's `ignoreDelete` option (**Actions > Advanced**, under
the folder).

Files already in `leaderboards/` before the first sync stay where they are and show as Locally Changed
Items. **Revert Local Changes** would delete them.

## Laptop Syncthing setup

1. **Add Remote Device:** paste the server's device ID. Under Advanced, set Addresses to
   `tcp://<host>:22000`. Keep Introducer and Auto Accept off.

   The static address is all the laptop needs to reach the server, so its own Global Discovery and
   Relaying settings don't matter here. Leave them on if the laptop needs them for other devices. The
   server has both off, so it accepts only direct connections on 22000.
2. Share the folder RDS writes leaderboards to with the server, Folder Type **Send Only**.

## Race-day access from the laptop

To troubleshoot the connection at a race, open the server's GUI from the RDS laptop over a tunnel. Give
the laptop its own SSH key, limited to that tunnel. The laptop leaves home and other people use it, so
don't put the deploy account's normal key on it: that account can run Docker, which is equivalent to
root on the server. The GUI covers most race-day checks: device and folder status, **Actions > Logs** and
**Actions > Restart**.

1. On the laptop, in PuTTYgen, generate an EdDSA (Ed25519) key with a comment like `rds-laptop` and a
   passphrase. Save the private key as a `.ppk`.
2. On the server, add the text from PuTTYgen's "Public key for pasting into OpenSSH authorized_keys file"
   box to the deploy account's `~/.ssh/authorized_keys`, with these options in front of it:

   ```
   restrict,port-forwarding,permitopen="127.0.0.1:8384",command="/bin/false" ssh-ed25519 AAAA... rds-laptop
   ```

   The key can then forward only to the GUI port. It gets no shell, no commands and no other forwarding.
3. Set up a PuTTY session on the laptop as in [Server Syncthing setup](#server-syncthing-setup), using
   this key. "Don't start a shell or command at all" must be checked. Without it, the forced
   `/bin/false` runs and the session closes at once.
4. Before the race, connect through the race hotspot and open `http://localhost:18384`. This confirms
   the carrier lets SSH through, not just 22000.

Whoever uses the GUI on race day also needs the GUI user and password. To revoke the laptop's access,
delete its line from `authorized_keys`.

After the laptop switches to the race hotspot, its Syncthing can show every device as disconnected for a
few minutes before it reconnects on its own. A file in the laptop's folder that the server ignores, such
as a `.txt`, keeps the server's completion on the laptop below 100%, even at 0%, while the `.html`
files still sync. Remove the file, or check that the `.html` files on the site are current.

## Check

Write or update a leaderboard in RDS. Within a few seconds it should appear at
`https://<site>/wp-content/leaderboards/<file>.html`. On the server, `docker compose logs syncthing`
shows a `Synced file` line for it.
