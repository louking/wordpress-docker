# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Docker Compose deployment config for a WordPress site (steeplechasers.org, run by FSRC). There is no
application source code here — this repo defines container images, orchestration, cron-based backups,
and a Fabric-based deploy pipeline. Changes are almost always to Dockerfiles, `docker-compose.yml`,
`.ini` overrides, or the crond job list.

## Architecture

Three services defined in [docker-compose.yml](docker-compose.yml), all built from local Dockerfiles and
published to Docker Hub as `louking/${APP_NAME}-*`:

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
- **db** — stock `mysql:${MYSQL_VER}`, `mysql_native_password` auth, binlogs capped at 3 days
  (`--binlog_expire_logs_seconds=259200`) to prevent unbounded binlog growth.
- **crond** — [crond/Dockerfile](crond/Dockerfile), Alpine + `mysql-client` + busybox crond, running
  [crond/cronjobs](crond/cronjobs) as root. Currently does scheduled `mariadb-dump` backups
  (`--default-character-set=latin1`, gzipped) to a host-mounted backup folder.

All three share DB credentials via Docker **secrets** (`config/db/root-password.txt`,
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
  `MYSQL_VER`, `ALPINE_VER`), `APP_PORT`, `APP_VER` (the semver tag pushed for the app images — see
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
