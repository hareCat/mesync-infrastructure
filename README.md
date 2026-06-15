# meSync

> "I want to sync my messages across all my devices."
>
> "I can do that for you.
> I can help keep your life in sync."

**SYNC MESsages for ME**

---

☁️ Cloud          ✅
🏗 Infrastructure ✅
🤖 Android        🚧
🖥 Desktop        🚧
🌐 Web            🚧 


**One ecosystem.
Many devices.
One meSync.**

---

🟢 **meSync Cloud**

Spring Boot backend for secure end-to-end encrypted message synchronization.

🟢 **meSync Infrastructure**

Local development environment based on Docker Compose, PostgreSQL, Redis and Keycloak.

🚧 **meSync Android** *(planned)*

Android client for secure multi-device synchronization.

🚧 **meSync Desktop** *(planned)*

Desktop client for secure multi-device synchronization.

🚧 **meSync Web** *(planned)*

Web client for secure access to synchronized messages.

---



# meSync Infrastructure

This repository contains the local infrastructure required to run the meSync backend.

## What's inside

* PostgreSQL
* Redis
* Keycloak
* Docker Compose
* Realm import and initialization scripts

## Quick start

```bash
docker compose up -d --build
```

Then start the backend application from the `mesync-cloud` repository.
