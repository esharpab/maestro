# Maestro

**Maestro** is a self-hosted test-automation platform — you run it on your own machines with Docker.
This is the public home for its **documentation and downloads**. (The product source lives in a
private repository; only the container images and these docs are public.)

- 📖 **Setup guide:** <https://esharpab.github.io/maestro/>
- 📦 **Downloads:** see the [Releases](../../releases) — `Maestro-Server` and `Maestro-Station`.
- 🐳 **Container images:** `ghcr.io/esharpab/testdevelopment-tat/*` (public).

## What you get
- A **Server** (database, Dashboard, license) and a **Station** (the test client). Run both on one
  machine for a trial, or split them across machines.
- Runs on **Windows** (Docker Desktop) or **Linux** (Docker Engine) — plain `docker compose`.
- Works **air-gapped** (offline license, local packages, offline image bundles).

## Quick start
1. Install Docker.
2. Download **Maestro-Server**, run `Start-Maestro-Server`, activate your license.
3. Download **Maestro-Station**, run `Start-Maestro-Station`, run a test.

Full instructions: **[the setup guide](https://esharpab.github.io/maestro/)**.

---

*Evaluating, or need a license? **sales@esharp.se**.*
