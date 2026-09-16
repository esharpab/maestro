# Assert

**Assert** is a self-hosted hardware test-automation platform — you run it on your own machines with
Docker. This is the public home for its **documentation and downloads**. (The product source lives in a
private repository; only the container images and these docs are public.)

- 📖 **Setup guide:** <https://esharpab.github.io/assert-docs/>
- 📦 **Downloads:** see the [Releases](../../releases) — `Assert-Server` and `Assert-Station`.
- 🐳 **Container images:** `ghcr.io/esharpab/assert/*` (the station) and
  `ghcr.io/esharpab/testdevelopment-tat/*` (the server). Private; E# issues the pull credential.

## What you get
- A **Server** (Orchestra, the Dashboard, the database and the licence) and a **Station** (the test
  client, which keeps nothing locally — every result and every setting lives on the Server). Run both
  on one machine for a trial, or one Server and any number of Stations.
- Runs on **Windows** (Docker Desktop) or **Linux** (Docker Engine) — plain `docker compose`.
- Works **air-gapped** (offline licence, local packages, offline image bundles).

## Quick start
1. Install Docker.
2. Download **Assert-Server**, run `Start-Assert-Server`, activate your licence.
3. Download **Assert-Station**, run `Start-Assert-Station -OrchestraUrl http://<server>:8080`, run a test.

Full instructions: **[the setup guide](https://esharpab.github.io/assert-docs/)**.

---

*Evaluating, or need a licence? **sales@esharp.se**.*
