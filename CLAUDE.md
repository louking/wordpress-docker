# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Docker Compose deployment config for a WordPress site (steeplechasers.org, run by FSRC). There is no
application source code here — this repo defines container images, orchestration, cron-based backups,
and a Fabric-based deploy pipeline. Changes are almost always to Dockerfiles, `docker-compose.yml`,
`.ini` overrides, or the crond job list.

## Architecture

Four services defined in [docker-compose.yml](docker-compose.yml). `wordpress` and `crond` are built from
local Dockerfiles and published to Docker Hub as `louking/${APP_NAME}-*`; `db` and `syncthing` use stock
images:

- **wordpress** — [wordpress/Dockerfile](wordpress/Dockerfile) extends the official
  `wordpress:${WORDPRESS_VER}-php${PHP_VER}-apache` image, adds vim/bash, and copies in PHP config
  overrides (`/usr/local/etc/php/conf.d/`). Ini files are prefixed `zz-` so they sort/load after
  WordPress's own defaults. `leaderboards/` (gitignored, externally updated/downloaded content) is
  bind-mounted read-only into `wp-content/leaderboards`.

  **Gotcha:** the Dockerfile's `COPY` glob is `*php.ini`, not `*.ini` — it only matches filenames
  literally *ending* in `php.ini` (e.g. `zz-all-in-one-wp-migration-php.ini`). A new override file like
  `zz-upload-max-filesize.ini` does **not** match and is silently excluded from the image — no build
  error, the setting just never takes effect. New `.ini` files must be named to end in `php.ini`, or the
  glob in the Dockerfile must be widened (e.g. to `zz-*.ini`).

  [wordpress/zz-leaderboards-apache.conf](wordpress/zz-leaderboards-apache.conf) turns off PHP,
  `.htaccess` and symlink following for `wp-content/leaderboards`, because Syncthing fills that folder
  from an outside device. Its `Options -FollowSymLinks` also needs `RewriteEngine Off` there: mod_rewrite
  returns 403 for every request in a directory without FollowSymLinks, so WordPress's root `.htaccess`
  rules would block the leaderboards.
- **db** — stock `mysql:${MYSQL_VER}`, `mysql_native_password` auth, binlogs capped at 3 days
  (`--binlog_expire_logs_seconds=259200`) to prevent unbounded binlog growth.
- **crond** — [crond/Dockerfile](crond/Dockerfile), Alpine + `mysql-client` + busybox crond, running
  [crond/cronjobs](crond/cronjobs) as root. Currently does scheduled `mariadb-dump` backups
  (`--default-character-set=latin1`, gzipped) to a host-mounted backup folder.

- **syncthing** — stock `syncthing/syncthing:${SYNCTHING_VER}`, receives RaceDay Scoring leaderboard
  files into `leaderboards/` as a Receive Only folder (louking/wordpress-docker#4). Publishes only 22000
  (tcp/udp); GUI on host `127.0.0.1:${SYNCTHING_GUI_PORT}` only. Runs as `SYNCTHING_PUID`/`PGID`, a
  dedicated host user that owns `leaderboards/`. Own network, no DB access. Prod only: it's in the
  `syncthing` profile, which prod's `.env` turns on with `COMPOSE_PROFILES=syncthing`. Setup and pairing steps are
  in [docs/leaderboards-syncthing.md](docs/leaderboards-syncthing.md).

  **Gotcha:** the folder's `.stignore` (`*.html/**`, `!*.html`, `*`) is a top-level `configs:` entry with inline
  `content:`, not a file in the repo, because deploy copies only `docker-compose.yml` to the server.
  Compose copies it into the container (not a bind mount) at `leaderboards/.stignore`, root-owned 0444,
  on each container creation, so GUI edits to ignore patterns don't survive a recreate. A change to
  the `content:` alone doesn't make `docker compose up -d` (or `fab deploy`) recreate the container, so
  the old `.stignore` stays until `docker compose up -d --force-recreate syncthing`. Syncthing
  expands `!*.html` to also include `*.html/**`, i.e. everything under a directory named `x.html`, so
  `*.html/**` must come first (first match wins). Check what Syncthing loaded with
  `/rest/db/ignores?folder=<id>` (its `expanded` list), and which files a pattern set admits with
  `/rest/db/browse` after a scan.

  **Gotcha:** Compose interpolates the whole file before applying profiles, so a `${VAR:?}` in the
  `syncthing` service fails `docker compose` on sandbox, where the profile is off and the variables
  aren't set. Its variables use `:-` defaults instead, chosen to fail safe on prod: PUID/PGID default to
  65534 (`nobody`), which can't write `leaderboards/`.

  **Gotcha:** the image sets `STGUIADDRESS`, so `syncthing cli` inside the container fails with "Both
  --gui-address and --gui-apikey should be specified". Run it as
  `docker compose exec -u <PUID> syncthing env -u STGUIADDRESS syncthing cli ...`.

The `wordpress`, `db` and `crond` services share DB credentials via Docker **secrets** (`config/db/root-password.txt`,
`config/db/appdb-password.txt` — gitignored, must exist locally before `docker compose up`) rather than
plaintext env vars.

### Environment-gated cron jobs, not environment-specific images

The same crond image runs in every environment. Which jobs actually fire is controlled by the `PROD` /
`SANDBOX` / `DEV` env vars (blank vs. set), checked inline in each crontab line via
`test "$PROD" && ...`. When editing `crond/cronjobs`, follow this pattern rather than branching at the
image/compose level.

### Two different "app name" concepts

`.env`'s `APP_NAME=wordpress-docker` feeds Docker image tags (`louking/${APP_NAME}-wordpress`). Fabric's
own `APP_NAME = 'steeplechasers.org'` in [fabfile.py](fabfile.py) is unrelated — it's the *remote deploy
directory* name (`~/steeplechasers.org-{qualifier}`). Don't assume these two identifiers are meant to
match.

## Configuration

- **.env** (gitignored, must be created locally) pins image versions (`WORDPRESS_VER`, `PHP_VER`,
  `MYSQL_VER`, `ALPINE_VER`, `SYNCTHING_VER`), `SYNCTHING_PUID`/`SYNCTHING_PGID`/`SYNCTHING_GUI_PORT`/`COMPOSE_PROFILES` (prod only),
  `APP_PORT`, `APP_VER` (the semver tag pushed for the app images — see
  packaging.python.org semver guidance linked inline), host paths for log/backup volumes
  (`VAR_LOG_HOST`, `BACKUP_FOLDER_HOST`), and the `PROD`/`SANDBOX`/`DEV` flags described above. Keep it in
  sync with the equivalent values under the repo's GitHub Actions environments settings (see comment at
  top of `.env`).
- **config/** (gitignored) holds the DB secret files and `config/msmtprc` (mail relay config mounted into
  crond for backup-job notifications).
- **fabric.json** (gitignored) supplies Fabric's SSH connection info (`key_filename`, `user`) — not
  present in a fresh checkout, must be created per [fabfile.py](fabfile.py)'s docstring.

## Common commands

Local build/run (also available as VS Code tasks in [.vscode/tasks.json](.vscode/tasks.json)):

```
docker compose -f docker-compose.yml build
docker compose -f docker-compose.yml push
docker compose -f docker-compose.yml up -d
docker compose -f docker-compose.yml down
```

Local dev site is expected at `http://dev.localhost:8010` (see
[.vscode/launch.json](.vscode/launch.json) Chrome debug config); port comes from `APP_PORT` in `.env`.

Deploy (via [fabfile.py](fabfile.py), requires `fabric.json` and SSH access to the target host):

```
fab -H <target-host> deploy prod
fab -H <target-host> deploy sandbox
fab -H <target-host> deploy prod --branchname=<branch>
```

This does **not** push local changes — it curls `docker-compose.yml` for the given branch straight from
`raw.githubusercontent.com/louking/wordpress-docker`, then runs `docker compose pull && docker compose up
-d` in `~/{steeplechasers.org}-{qualifier}` on the remote host. So a deploy always requires the target
branch to be pushed to GitHub first, and only picks up changes to `docker-compose.yml` itself — image
changes (Dockerfiles, ini files) require the images to already be built and pushed to Docker Hub under
the version tags referenced by that branch's `.env`.

There is no test suite or linter in this repo.
