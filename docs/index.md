---
title: Assert — Setup Guide
---

# Assert — Setup Guide

Assert is a hardware test-automation platform you run yourself with Docker. This guide takes you from
"nothing installed" to "running a test," and then — when you're ready — to authoring your own test
packages, off-site backups, and air-gapped installs.

Assert comes as **two packages**: a **Server** (Orchestra, the Dashboard, the database and the
licence) and a **Station** (where tests run). A Station keeps nothing of its own: every result, every
report and every setting lives on the Server, and the Station reaches it over one HTTPS/HTTP address.
Run both on one machine for a trial, or one Server and any number of Stations. It's the same software
either way — everything is plain `docker compose`, identical on Windows (Docker Desktop) and Linux
(Docker Engine).

---

## Part A — Install & run a test

**You need:** a machine with Docker, ~10 GB free disk, ~20 minutes, and the image-pull credential E#
sent you (the images are private).

### 1. Install Docker
- **Laptop / desktop trial:** **Docker Desktop** — <https://www.docker.com/products/docker-desktop/>
  (accept the WSL 2 option on Windows, launch it, wait for the whale icon to settle).
- **Production server (or Linux, or air-gapped):** **Docker Engine** — <https://docs.docker.com/engine/install/>
  (free, no GUI).

> **Docker licensing:** Docker Desktop is free for personal use and small businesses (under 250
> employees **and** under $10M revenue); larger organisations need a paid Docker subscription. Docker
> Engine on Linux is free (Apache-2.0). Assert runs identically on either.

### 2. Start the Server
In the **Assert-Server** package, run:
```powershell
./Start-Assert-Server.ps1 -RegistryUser <user> -RegistryToken <token>
```
It pulls the images, starts the database, Orchestra and the Dashboard, and opens the Dashboard at
**http://localhost:7002**. (The first pull is a few GB.) Orchestra — the address every Station dials —
listens on **port 8080**.

### 3. Activate your licence
Dashboard → **/admin/license** → paste the key you were sent. A fresh install runs no tests until a
licence is activated.

### 4. Start the Station
In the **Assert-Station** package, run:
```powershell
./Start-Assert-Station.ps1 -OrchestraUrl http://localhost:8080 -RegistryUser <user> -RegistryToken <token>
```
It starts the test client, seeds the bundled **sample packages**, and opens the Assert UI at
**http://localhost:7001**. On the same machine as the Server, `http://localhost:8080` is the only
address it needs.

### 5. Run a test
Assert UI → **Packages** (the samples are already installed) → **Test Monitor** → pick a test → Run.
Results stream live, and the same result is on the Server's Dashboard under **Test Results**.

### Same machine vs. two machines
The Station finds the Server through one setting, `ASSERT__CENTRALURL` in its `.env`:

| Setup | What to do |
|---|---|
| **Same machine** (default) | `-OrchestraUrl http://localhost:8080` — done. |
| **Two machines** | `./Start-Assert-Station.ps1 -OrchestraUrl http://<Server IP or name>:8080`. Open port **8080** on the Server to the Station. Nothing else — the Station has no database connection. |

### The Station's identity
The first time a Station starts it creates a signing key and enrols it with the Server; from then on
the Server knows that Station by that key, not by a shared password. If you **reinstall** a Station
(or it loses its `api-identity` Docker volume), its new key shows up on the Dashboard under
**Fleet → the station → Identity** as "key change pending" — click **Trust new key** and it is back.
A Station you no longer trust is one click away from **Revoke** on the same page.

---

## Part B — Author your own test packages

The bundled samples need no setup. To create and **save your own** packages, Assert stores them in
**git** — one repo per package plus a small catalog repo (`tat-registry`). You can use **GitHub.com**,
a self-hosted **Gitea/Forgejo**, or **GitLab** (cloud or on-prem).

### 1. Create a Personal Access Token (PAT)
Assert uses a token to clone and push your package repos.

| Host | Where | Scope |
|---|---|---|
| **GitHub.com** | Settings → Developer settings → Personal access tokens | **`repo`** (a classic token is simplest) |
| **GitLab** | Preferences → Access Tokens | **`write_repository`** |
| **Gitea / Forgejo** | Settings → Applications → Generate New Token | **`repo`** |

Assert stores the token per-station, write-only (masked in the UI, never written into URLs). Set an
expiry and rotate it like a password. (This is *your* token for *your* package repos — a different
thing from the image-pull credential E# issues.)

### 2. Create the registry (catalog) repo
Create one empty repo named **`tat-registry`**, add a file `catalog.json` containing `[]`, and push.
Its clone URL (e.g. `https://github.com/your-org/tat-registry.git`) is your **Registry URL**. Assert
fills in `catalog.json` and creates the per-package repos for you as you publish.

### 3. Connect Assert & publish
In the Assert UI → **Station Config** (`/config`) → **Package Registry**: enter the Registry URL,
your git username, and the PAT, then **Save**. Now **Packages → + New Package** scaffolds, commits,
and publishes a package using your token. The settings are held on the Server, so a reinstalled
Station finds them again.

---

## Part C — Off-site backups (optional)

The Server can take a nightly database backup and push it off-site via **rclone** (OneDrive, S3, Google
Drive, and ~40 others). It's **off by default** — your data lives in the Server's database regardless;
this adds a disaster-recovery copy. Stations hold no data, so there is nothing to back up on them.

To enable:
1. Install **rclone** (<https://rclone.org/downloads/>) and run `rclone config` to create a remote.
2. Copy the resulting config over the placeholder `rclone.conf` in the **Assert-Server** folder.
3. In the Server `.env`, set `BACKUP_ENABLED=true` (optional: `BACKUP_CRON`, `BACKUP_REMOTE`,
   `BACKUP_REMOTE_PATH`, `BACKUP_RETAIN_DAYS`).
4. Re-run `Start-Assert-Server` and check `docker compose logs backup`.

---

## Part D — Air-gapped install & updates

Assert **runs** fully offline: the licence verifies offline, packages can be local-only, and Python
dependencies install from vendored wheels. The only thing that needs the internet is **getting and
updating the container images** — on an air-gapped machine you transfer them on media instead.

**First install:** on an internet-connected staging machine, build an offline bundle (it `docker
save`s the pinned images and zips them with the compose, config, and sample packages). Transfer the
zip to the air-gapped host, run the loader (`docker load`), then start the Server and Station as in
Part A. The licence activates offline.

**Updates:** the in-product Update button needs a registry, so it doesn't work air-gapped. Each
release is the same controlled process — load a new offline bundle, bump the image tag, restart.

| What would otherwise need the internet | Air-gap handling |
|---|---|
| Container images (install + update) | Offline bundle (`docker save` / `docker load`) |
| Python package dependencies | Vendor wheels per package (the default) |
| Test packages | Local-only, or an on-prem git host |
| AI chat / Trace AI | Off by default |
| Licence | Already fully offline |

---

*Questions or a licence request: **sales@esharp.se**.*
