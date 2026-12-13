# Self-hosting Hearth

This page gets one Hearth running on one Linux server with Docker
Compose. The [administration guide](docs/manual/admin/index.md) has every
detail; the [configuration reference](docs/manual/admin/configuration.md)
has every setting. Self-hosters: full documentation at
https://docs.hearthsuite.cloud

## Requirements

- A Linux server with 2 processor cores and 6 GB of memory (4 GB for
  Hearth, 2 GB for Postgres), and disk for your files plus about 20%.
- Docker Engine 24 or later with the Compose plugin.
- A domain name pointing at the server, for example `hearth.example.org`,
  and ports 80 and 443 open.
- Mail for invitations and sign-in codes: any SMTP server (optional to
  start).

Hearth Office, the virus scan, search by meaning, calls and Passwords are
optional services beside it; each adds memory
([Installing and updating](docs/manual/admin/install.md#checking-the-requirements)).

## 1. The image

Hearth is published as a ready image, `ghcr.io/ifedan-ed/hearth`, one tag
per release (`HEARTH_TAG` in `.env`); nothing needs building. The
compose file below pulls it. The image holds everything, the PDF engine
included.

## 2. Prepare the folder

```sh
mkdir -p /srv/hearth/{postgres,secrets,data/files,data/sync-lineage}
cp deploy/postgres/postgresql.conf /srv/hearth/postgres/   # from the repository
cd /srv/hearth
openssl rand -hex 32 > secrets/master.key
chmod 600 secrets/master.key
sudo chown -R 65532:65532 data/files data/sync-lineage secrets/master.key
sudo chmod 700 data/sync-lineage
```

Keep a copy of `secrets/master.key` away from the server. Without it,
the secrets Hearth sealed (two-factor secrets, storage passwords,
encryption keys) cannot be read again.

## 3. Write `.env` and `docker-compose.yml`

```sh
cp <the repository>/deploy/compose/docker-compose.yml /srv/hearth/
cp <the repository>/deploy/compose/.env.example /srv/hearth/.env
cp <the repository>/deploy/compose/livekit.yaml /srv/hearth/
```

In `.env`, set `POSTGRES_PASSWORD` (`openssl rand -hex 24`) and
`VALKEY_PASSWORD` (`openssl rand -hex 32`). In `docker-compose.yml`,
replace `hearth.example.org` with your address. The file runs Hearth with
a read-only image, no Linux capabilities, its own Postgres and Valkey,
backups through restic, and optional outgoing mail (uncomment the
`MAIL_SMTP_*` lines and add `secrets/smtp-password` as a volume).
Calls (LiveKit) and phone dial-in to meetings are in the same file, off
until named in `COMPOSE_PROFILES` in `.env` (`calls`, or
`calls,dialin`); see [Talk and calls](docs/manual/admin/calls.md).

Pin Postgres and Valkey to exact versions once chosen. A wrong setting
stops Hearth at start with every mistake listed at once.

## 4. Start it

```sh
docker compose up -d
curl -fsS http://127.0.0.1:8080/readyz
```

Migrations run before Hearth serves. `/readyz` answers once Postgres,
Valkey, the file store and the event stream work.

## 5. Make the first administrator

Put the password in a file, then:

```sh
docker compose exec -T hearth /hearth user create \
  --username admin --email admin@example.org --admin < admin-password.txt
rm admin-password.txt
```

The password is read from standard input, so it is never in the process
list or your shell history.

## 6. HTTPS

Hearth speaks plain HTTP on 127.0.0.1:8080; put a proxy in front. With
Caddy, which gets the certificate by itself:

```
hearth.example.org {
	encode zstd gzip
	reverse_proxy 127.0.0.1:8080
}
```

Open `https://hearth.example.org`, sign in, and go to Administration to
invite people and set sign-in and security policies. Traefik and nginx
examples, and what any proxy must do (no buffering of the event stream,
no body limit, hour-long requests, `X-Forwarded-For` from the real
client), are in [Configuring the reverse proxy](docs/manual/admin/install.md#configuring-the-reverse-proxy).

## 7. Backups

Go to Administration > Backups, choose where the backup goes (a folder,
S3, B2 and others), the schedule and how long backups are kept, and
download the restore kit. Hearth backs up with restic: encrypted,
deduplicated, and readable by a plain restic. A restore test runs every
week. To run one now:

```sh
docker compose exec -T hearth /hearth backup run
docker compose exec -T hearth /hearth backup status
```

Never back up or restore `data/sync-lineage`. After restoring a database
by hand, run `docker compose exec -T hearth /hearth sync new-epoch` before
anyone uses Hearth. See [Backups and restore](docs/manual/admin/backups.md).

## 8. Upgrades

```sh
cd /srv/hearth   # set HEARTH_TAG in .env to the new release first
docker compose pull hearth
docker compose exec -T hearth-postgres pg_dump -U hearth -Fc hearth > hearth-$(date +%F).dump
docker compose up -d hearth
curl -fsS http://127.0.0.1:8080/readyz
```

Read the release notes first for new or required settings. Hearth never
migrates a database back down: to go back, run the previous image on the
dump taken before. See [Upgrades and migrations](docs/manual/admin/upgrades.md).

## Next

- [Office](docs/manual/admin/office.md): Hearth Office for Word, Excel and
  PowerPoint files (its own SELF-HOSTING.md in the hearth-office
  repository).
- [Talk and calls](docs/manual/admin/calls.md): `TALK: "true"`, LiveKit
  for calls (profile `calls`), and phone dial-in to meetings (profile
  `dialin`). Dial-in numbers and the provider's addresses are set in
  Administration > Talk > Phone dial-in. With a firewall, dial-in needs
  SIP on 5060 UDP and TCP and the audio range UDP 51001-51200, which can
  be limited to the provider's addresses; LiveKit's own ports are listed
  on that page.
- [Mailboxes and mail](docs/manual/admin/mailboxes.md): Hearth Mail or any
  IMAP and JMAP server.
- Browser notifications: the three `PUSH_WEB_VAPID_*` settings
  ([configuration](docs/manual/admin/configuration.md#push_web_vapid_public_key)).
- More people: a second container with `HEARTH_ROLE: jobs` for background
  work ([Running background work apart](docs/manual/admin/install.md#running-background-work-apart)).
