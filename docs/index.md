---
title: Maestro — Setup Guide
---

# Maestro — Setup Guide

Maestro is a test-automation platform you run yourself with Docker. This guide takes you from
"nothing installed" to "running a test," and then — when you're ready — to authoring your own test
packages, off-site backups, and air-gapped installs.

Maestro comes as **two packages**: a **Server** (the database, Dashboard, and license) and a
**Station** (where tests run). Run both on one machine for a trial, or split them across machines.
It's the same software either way — everything is plain `docker compose`, identical on Windows
(Docker Desktop) and Linux (Docker Engine).

---

## Part A — Install & run a test

**You need:** a machine with Docker, ~10 GB free disk, ~20 minutes.

### 1. Install Docker
- **Laptop / desktop trial:** **Docker Desktop** — <https://www.docker.com/products/docker-desktop/>
  (accept the WSL 2 option on Windows, launch it, wait for the whale icon to settle).
- **Production server (or Linux, or air-gapped):** **Docker Engine** — <https://docs.docker.com/engine/install/>
  (free, no GUI).

> **Docker licensing:** Docker Desktop is free for personal use and small businesses (under 250
> employees **and** under $10M revenue); larger organisations need a paid Docker subscription. Docker
> Engine on Linux is free (Apache-2.0). Maestro runs identically on either.

### 2. Start the Server
In the **Maestro-Server** package, run:
```powershell
./Start-Maestro-Server.ps1
```
It pulls the images, starts the database + Dashboard, and opens the Dashboard at
**http://localhost:7002**. (The first pull is a few GB.)

### 3. Activate your license
Dashboard → **/admin/license** → paste the key you were sent. A fresh install runs no tests until a
license is activated.

### 4. Start the Station
In the **Maestro-Station** package, run:
```powershell
./Start-Maestro-Station.ps1
```
It starts the test client, seeds the bundled **sample packages**, and opens the Maestro UI at
**http://localhost:7001**. On the same machine as the Server it needs no configuration.

### 5. Run a test
Maestro UI → **Packages** (the samples are already installed) → **Test Monitor** → pick a test → Run.
Results stream live.

### Same machine vs. two machines
The Station finds the Server through its `.env`:

| Setup | What to do |
|---|---|
| **Same machine** (default) | Nothing — it's pre-pointed at the Server. |
| **Two machines** | Run `./Start-Maestro-Station.ps1 -ServerHost <Server IP>` (and use the same database password on both). Open ports **5432** and **8080** on the Server to the Station. |

---

## Part B — Author your own test packages

The bundled samples need no setup. To create and **save your own** packages, Maestro stores them in
**git** — one repo per package plus a small catalog repo (`tat-registry`). You can use **GitHub.com**,
a self-hosted **Gitea/Forgejo**, or **GitLab** (cloud or on-prem).

### 1. Create a Personal Access Token (PAT)
Maestro uses a token to clone and push your package repos.

| Host | Where | Scope |
|---|---|---|
| **GitHub.com** | Settings → Developer settings → Personal access tokens | **`repo`** (a classic token is simplest) |
| **GitLab** | Preferences → Access Tokens | **`write_repository`** |
| **Gitea / Forgejo** | Settings → Applications → Generate New Token | **`repo`** |

Maestro stores the token per-station, write-only (masked in the UI, never written into URLs). Set an
expiry and rotate it like a password.

### 2. Create the registry (catalog) repo
Create one empty repo named **`tat-registry`**, add a file `catalog.json` containing `[]`, and push.
Its clone URL (e.g. `https://github.com/your-org/tat-registry.git`) is your **Registry URL**. Maestro
fills in `catalog.json` and creates the per-package repos for you as you publish.

### 3. Connect Maestro & publish
In the Maestro UI → **Station Config** (`/config`) → **Package Registry**: enter the Registry URL,
your git username, and the PAT, then **Save**. Now **Packages → + New Package** scaffolds, commits,
and publishes a package using your token.

---

## Part C — Off-site backups (optional)

Maestro can take a nightly database backup and push it off-site via **rclone** (OneDrive, S3, Google
Drive, and ~40 others). It's **off by default** — your data lives in the local database regardless;
this adds a disaster-recovery copy.

To enable:
1. Install **rclone** (<https://rclone.org/downloads/>) and run `rclone config` to create a remote.
2. Copy the resulting config over the placeholder `rclone.conf` in the **Maestro-Server** folder.
3. In the Server `.env`, set `BACKUP_ENABLED=true` (optional: `BACKUP_CRON`, `BACKUP_REMOTE`,
   `BACKUP_REMOTE_PATH`, `BACKUP_RETAIN_DAYS`).
4. Re-run `Start-Maestro-Server` and check `docker compose logs backup`.

---

## Part D — Air-gapped install & updates

Maestro **runs** fully offline: the license verifies offline, packages can be local-only, and Python
dependencies install from vendored wheels. The only thing that needs the internet is **getting and
updating the container images** — on an air-gapped machine you transfer them on media instead.

**First install:** on an internet-connected staging machine, build an offline bundle (it `docker
save`s the pinned images and zips them with the compose, config, and sample packages). Transfer the
zip to the air-gapped host, run the loader (`docker load`), then start the Server and Station as in
Part A. The license activates offline.

**Updates:** the in-product Update button needs a registry, so it doesn't work air-gapped. Each
release is the same controlled process — load a new offline bundle, bump the image tag, restart.

| What would otherwise need the internet | Air-gap handling |
|---|---|
| Container images (install + update) | Offline bundle (`docker save` / `docker load`) |
| Python package dependencies | Vendor wheels per package (the default) |
| Test packages | Local-only, or an on-prem git host |
| AI chat / Trace AI | Off by default |
| License | Already fully offline |

---

*Questions or a license request: **sales@esharp.se**.*
