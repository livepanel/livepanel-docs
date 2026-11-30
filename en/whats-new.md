# What’s new

LivePanel checks for a new version every 6 hours and when an administrator signs in; it installs automatically or with the **Update** button — [Updates and notifications](updates-notifications.md). The version number is the date and time (UTC): `YYYY.MM.DD.HHMM`. The current version is shown at the bottom of the panel menu. This page lists the latest changes, newest first.

## 2026.11.30.1337 — Licenses page

- **Settings → Licenses** lists the open source libraries built into the panel (Go, React, Next.js, CodeMirror, xterm and others) with their full license texts, and the software the panel installs on the server (Nginx, Apache, PHP, MariaDB, PostgreSQL, Exim, Dovecot, Roundcube, ClamAV and others) with their licenses. GNU licenses (GPL, LGPL) are marked; every license name links to its official text.

## 2026.11.30.0705 — Security update

Recommended for every server.

- When the panel writes a file in a site folder, unpacks an archive, empties a folder or moves a file, it stays inside the site owner's home: a symbolic link placed in the folder cannot reach other files. This covers the antivirus quarantine too.
- A proxy site can no longer point at the panel's internal services (phpMyAdmin, webmail, Adminer, Apache, the panel itself); proxying to your own application (for example `127.0.0.1:3000`) and to outside addresses works as before — [Site settings](site-settings.md).
- Application installers (Joomla, Drupal, Django, Strapi, Ghost) get the admin and database passwords through the environment, not on the command line: other users of the server cannot see them during the installation — [Application installer](app-installer.md).
- Node.js builds (Strapi, Next.js) get a memory limit sized to the server's RAM and swap: on small servers they no longer stop with "heap out of memory".

## 2026.11.29.1659 — Security update

Recommended for every server.

- Restoring a backup copy loads its databases as a user that can reach only that database: a copy brought in from outside (Google Drive) can no longer affect the rest of the database server — [Backups](backups.md).
- Password reset links always point to the panel's own address (a panel domain or the server's IP).
- The panel takes the visitor's IP address only from requests of its own nginx: the sites on the server cannot claim another address.

## 2026.11.29.1534 — Installer: the password is always shown

- Run again on a server that already has the panel, the install command gives **liveadmin** a new password and shows it on the screen — [Installation](installation.md).
- Only one installation runs on a server at a time: a second one stops with “another LivePanel installation is already running”.
- `livepanel remove` also deletes SpamAssassin's `/root/.spamassassin` folder.

## 2026.11.29.1344 — Debian 12

- The panel now also installs on **Debian 12**: system PHP 8.2, other versions (5.6–8.6) from packages.sury.org, MariaDB 10.11 as the database server, PostgreSQL 15, the WAF for Nginx 1.22.1 — [Installation](installation.md).
- Switching a site's PHP version no longer gives a moment of 502 errors.
- The virus scan says plainly that the ClamAV signatures are not downloaded yet instead of reporting the site as clean.
- BIND comes with the `dig` command.

## 2026.11.28.1825 — Maintenance mode, hotlink, SSH keys, sessions

- **Maintenance mode**: your own page in place of the site, while your IP sees the site as usual — [Site settings](site-settings.md).
- **Hotlink protection**: other sites cannot show your images and videos.
- **SSH keys**: SSH/SFTP without a password — [Panel settings](panel-settings.md).
- **Active sessions**: where the account is signed in, and signing out of the other sessions.

## 2026.11.28.1801 — “What’s new” shows at once

- The **What’s new** window of the update notice shows the description of a new version right after its release (before, it was sometimes empty).

## 2026.11.28.1749 — Speed and protection

- **Pro**: **page cache** (PHP pages many times faster), **WebP and AVIF images** (30–70% lighter), **a Redis per site** and **blocking by country** — the Speed and Protection sections of the site settings — [Site settings](site-settings.md).
- **Premium**: **attack mode** — during a bot attack visitors pass a short browser check.
- Panel access by country (Pro) — **Settings → Login protection** — [Panel settings](panel-settings.md).

## 2026.11.28.1714 — Update schedule and virus scan

- **Automatic updates** now run on a schedule: every 1–7 days at the time you choose (AM/PM) — [Updates and notifications](updates-notifications.md).
- The “Update available” notice at the top has a **What’s new** button: see what changed in the version before installing it.
- **Settings → Virus scan**: every site is scanned with ClamAV on a schedule; if suspicious files are found, the administrator gets an email — [Panel settings](panel-settings.md).
- Mail is now written in every panel language (Spanish, Ukrainian, Turkish and Italian too).

## 2026.11.28.1654 — New languages

- The panel now also works in **Spanish, Ukrainian, Turkish and Italian** (pick the language in the menu). Mail for these languages comes in English.
- Flags no longer turn upside down when the language list opens.

## 2026.11.28.1617 — Opening over HTTP

- Opening `http://IP:6563` now redirects to `https://` by itself.

## 2026.11.28.1534 — Automatic updates setting

- **Settings → Automatic updates**: accepting updates automatically can be turned on or off. It is off by default.
- When off, a new version shows the notice `{version} Update available` with an **Update** button at the top right of the screen; the panel updates when you press it — [Updates and notifications](updates-notifications.md).

## 2026.11.26.1641 — Web firewall (WAF) and wildcard SSL with outside DNS

- **Web application firewall (WAF)** — ModSecurity + OWASP CRS per site: block or detect-only mode, WordPress/Drupal/Nextcloud exclusions, the list of stopped requests and switching a false-positive rule off in one click — [Site security](site-security.md#web-application-firewall-waf).
- **Wildcard SSL works with the DNS elsewhere too**: one `_acme-challenge` NS record at the registrar is enough, and the panel shows the exact record — [SSL certificates](ssl.md#wildcard-certificate-premium).
- API v2: `GET /sites/waf`, and the `waf`, `waf_app`, `waf_skip` site settings.

## 2026.11.26.1605 — Site statistics

- The **visitor report** (GoAccess) opens again: before, the page kept showing the loading spinner. The report still opens isolated from the panel (sandbox) — [Statistics](statistics.md).

## 2026.11.26.1523 — Wildcard SSL and DNSSEC

- **Wildcard SSL (Premium)** — one Let’s Encrypt certificate for the domain and all its subdomains (`example.uz` + `*.example.uz`). The panel adds and removes the check TXT record in the DNS zone itself; the certificate renews by itself — [SSL certificates](ssl.md#wildcard-certificate-premium).
- **DNSSEC** — the zone is signed and the panel shows the DS record for the registrar — [Domains and DNS](dns.md#dnssec).
- API v2: `wildcard` in `POST /sites/ssl`, the `dnssec` action of `POST /dns` — [API v2](api-reference.md).

## 2026.11.26.0718 — License protection

- A Free key cannot replace an active Premium license (`409 license_not_better`); within a plan the longer key stays.
- The “activate with a code” path, which never worked, is gone: paid keys arrive by themselves after payment — [License and plans](license.md#how-license-keys-are-protected).
- livepanel.uz hands a key only to the server that owns the license.

## 2026.11.25 — API v2

- **API v2 (Premium)**: almost everything the panel does, through the API — sites, files, databases, DNS, mail, FTP, cron, backups, Git, accounts, limits, branding and the server. 13 areas, each with “read” and “write” permissions — [API tokens](api-tokens.md), [API v2 reference](api-reference.md).
- PHP, Node.js and Bash examples and an OpenAPI file: [openapi.json](https://wiki.livepanel.uz/openapi.json). To hand the docs to an AI, every page has a “Copy for AI” button and a `.md` link.
- File manager: creating a folder that exists answers `file_exists`; uploads replace a file with `overwrite=1`.
- Backup storage sign-in (Google Drive, Dropbox) returns only to the panel’s own address.
