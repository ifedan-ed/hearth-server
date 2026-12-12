# Hearth

Hearth is a self-hosted suite for a family, a team or a school: files
with desktop and phone sync, mail, calendars, contacts, tasks, notes,
chat and calls, office documents, PDF tools, passwords, photos, team
sites and an assistant, in one fast web app on your own server. It is
written in Go, with a TypeScript web app and Rust engines.

![The mail screen](docs/manual/images/mail-inbox.png)

| Home | Files | Calendar | Notes |
| --- | --- | --- | --- |
| ![Home](docs/manual/images/home-files-first.png) | ![Files](docs/manual/images/files-folder.png) | ![Calendar](docs/manual/images/calendar-week.png) | ![Notes](docs/manual/images/notes.png) |

## Features

- Files: upload whole folders, versions, trash, favourites, tags, sharing
  with people, groups and links, uploads from a link, external storage,
  quotas, and end-to-end encrypted folders.
- Sync: Hearth's own sync engine for the desktop and phone apps, WebDAV
  for other sync apps.
- Mail: your Hearth Mail mailbox and any IMAP, JMAP, Gmail or Microsoft
  mailbox side by side, with search by meaning, scheduled sending,
  snooze, rules and invitations answered into the calendar.
- Calendar, contacts and tasks, with CalDAV and CardDAV for phones and
  desktop apps, appointments people book themselves, and a profile that
  sets up an iPhone or iPad in one step.
- Notes: notebooks, sections and pages with tables, checklists, ink and
  drawings, co-edited live, imported from OneNote and Markdown.
- Talk: encrypted or standard chats, threads, pins, stickers and polls,
  voice messages, calls with screen sharing, breakout rooms and a
  whiteboard, and meetings with a lobby.
- Office: Word, Excel and PowerPoint files edited together in the
  browser with Hearth Office.
- PDF: read, annotate, edit text in place, fill and make forms, sign
  with a picture or a certificate, and request signatures from others.
- Reader: a library of books, PDFs and audiobooks, with places and
  highlights kept across devices and read aloud.
- Spaces: team sites with document libraries, pages, news, a wiki,
  lists and forms; Tables and Forms on their own too.
- Passwords: a password manager that works with the Bitwarden apps.
- Photos: a timeline of your pictures and videos.
- Copilot: an assistant that reads your files, mail and notes when you
  ask about them, searches the web and PubMed, and makes documents,
  charts and presentations, through a model gateway you run.
- Search: one search across every app, by words and by meaning.
- Administration: invitations, groups, sign-in with passkeys, two-factor,
  OpenID Connect, SAML and Kerberos, security policies, retention and
  legal holds, an audit log, backups with restic, and a weekly summary.
- Native apps for iPhone, iPad and Android, and Hearth Talk for chats
  and calls, in the [hearth-apps](https://github.com/ifedan-ed/hearth-apps)
  repository.

## Running it

[SELF-HOSTING.md](SELF-HOSTING.md) gets one server running with Docker
Compose. The manual covers the rest:

- [User guide](docs/manual/user/index.md)
- [Administration guide](docs/manual/admin/index.md), with
  [installing and updating](docs/manual/admin/install.md) and the
  [configuration reference](docs/manual/admin/configuration.md)
- A Helm chart for Kubernetes in `deploy/kubernetes/hearth`

## Building and testing

The published image (`ghcr.io/ifedan-ed/hearth`) is what SELF-HOSTING.md
runs. The PDF engine's source is not in this repository, so the image
cannot be rebuilt from it alone; the Go server, the web app and their
tests can:

- Go tests: `scripts/test.sh` starts Postgres, Valkey and the other test
  services in containers and runs `go test ./...` against them.
- The web app: `npm ci` and `npm test` in `web/`; the browser tests with
  `npm run e2e` (Playwright).
- `.github/workflows/tests.yml` runs both on every push.

## Licence

MIT (LICENSE). A few parts keep their own licences, listed in NOTICE:
`onenote` is MPL-2.0, `pdf` MIT OR Apache-2.0, and test files, fonts,
citation styles and models from other projects keep theirs beside them.
