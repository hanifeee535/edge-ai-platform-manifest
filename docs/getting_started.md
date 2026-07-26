# Getting Started — Edge AI Multi Sensor Analyzer Platform

## 1. Project Overview

This project follows an industrial embedded software development model based on:

* Multiple independently versioned repositories
* Repository ownership by domain team
* Continuous Integration (CI) per repository
* A manifest repository for system integration and release management

The platform consists of three independent embedded domains, tied together by one integration repository:

```
                    Edge AI Multi Sensor Analyzer

                              |
        -------------------------------------------------
        |                       |                       |
        |                       |                       |
   STM32 Sensor Node       ESP32 Connectivity      Rock5T Edge AI
   Real-time firmware     Wireless gateway        Linux + AI platform

   Zephyr RTOS            ESP-IDF / Zephyr        Yocto Linux
```

---

## 2. Repository Architecture

The project is intentionally separated into independent repositories, because each domain runs on a different toolchain, build system, and release cadence (Zephyr/C for STM32, ESP-IDF for connectivity, Yocto/Linux for the edge AI platform). Coupling them into one repository would force every sensor-firmware commit to drag the Yocto build and the ESP-IDF toolchain along with it. Each repository instead owns:

* Its own Git history
* Its own CI/CD pipeline
* Its own release cycle
* Its own development team

| Repository                  | Responsibility                                                    
| ---------------------------- | ------------------------------------------------------------------ 
| `stm32-sensor-node`          | Sensor acquisition, drivers, power management, real-time control   
| `esp32-connectivity`         | WiFi, BLE, MQTT, OTA communication                                  
| `rock5t-edge-platform`       | Yocto Linux, AI inference, applications                             
| `edge-ai-platform-manifest`  | System integration, dependency versions, release definition        

Repository layout on the Git hosting platform:

```
GitHub

├── edge-ai-platform-manifest
│
├── stm32-sensor-node
│
├── esp32-connectivity
│
└── rock5t-edge-platform
```

Of these four, `edge-ai-platform-manifest` is the only one a new developer clones by hand — see [Section 7](#7-environment-setup). The other three are fetched automatically once the manifest is in place.

---

## 3. Workspace Concept

A workspace is a local working directory that holds the manifest repository plus everything `west` fetches on its behalf. It is **not itself a Git repository**, and it is **not a shared or prescribed location** — its name and path are each developer's own local choice. This document uses `edge-ai-workspace/` as an example name only; any name and any location on disk works identically.

```
edge-ai-workspace/            <- example name — choose any directory

├── .west/
│
├── edge-ai-platform-manifest/
│
├── stm32-sensor-node/
│
├── esp32-connectivity/
│
├── rock5t-edge-platform/
│
└── zephyr/
```

A workspace is disposable: it can be deleted and recreated at any time from nothing but the manifest repository, with no loss of anything that matters. The source of truth is always the set of Git repositories on the hosting platform, never a local workspace.

---

## 4. Prerequisites (One-Time Machine Setup)

The following tools are installed once per machine and shared by every workspace created on it afterward:

* **West** — the multi-repository meta-tool (`pip3 install --user west`).
* **Zephyr SDK** — compiler, linker, debugger, and flashing tools, installed to its own directory (e.g. `~/zephyr-sdk-0.17.4`) independent of any workspace.
* **ESP-IDF**, if working on `esp32-connectivity` outside of Zephyr.
* **Yocto build dependencies**, if working on `rock5t-edge-platform`.

Zephyr's own Python dependencies (`pyelftools`, `pykwalify`, and the rest of `zephyr/scripts/requirements.txt`) are installed after the first `west update`, once the `zephyr/` directory exists — not before.

---

## 5. Role of the Manifest Repository

The manifest repository contains no application code. Its sole responsibility is to answer one question:

> What exact versions of all components create this project release?

```
Edge AI Platform v1.0

stm32-sensor-node     commit abc123
esp32-connectivity    commit def456
rock5t-edge-platform  commit 789abc
Zephyr                v4.3.0
```

The file `edge-ai-platform-manifest/west.yml` is the single source of truth for this composition. A version bump, an added dependency, or a new domain is always made there — never by hand-editing a checked-out dependency.

---

## 6. West Manifest

Current manifest:

```yaml
manifest:
  version: "0.13"

  projects:

    - name: zephyr
      url: https://github.com/zephyrproject-rtos/zephyr.git
      revision: v4.3.0
      import: true

    - name: stm32-sensor-node
      url: https://github.com/hanifeee535/stm32-sensor-node.git
      revision: main
      path: stm32-sensor-node
      groups:
        - firmware
        - stm32

    - name: esp32-connectivity
      url: https://github.com/hanifeee535/esp32-connectivity.git
      revision: main
      path: esp32-connectivity
      groups:
        - firmware
        - connectivity

    - name: rock5t-edge-platform
      url: https://github.com/hanifeee535/rock5t-edge-platform.git
      revision: main
      path: rock5t-edge-platform
      groups:
        - linux
        - edge-ai

  self:
    path: edge-ai-platform-manifest
```

Every repository a developer will ever need — `zephyr`, `stm32-sensor-node`, `esp32-connectivity`, `rock5t-edge-platform` — is declared here, by URL and pinned revision. Nobody needs to know or type these URLs by hand; `west update` reads this file and does the fetching.

`import: true` on the `zephyr` entry additionally pulls in Zephyr's own default module set (all upstream HALs, `mbedtls`, `mcuboot`, `trusted-firmware-a`, and the rest of `zephyr/west.yml`'s dependencies) — not just the subset this platform uses. This is expected: it is a one-time, several-gigabyte download on a fresh workspace, not a sign of misconfiguration.

> **Current known gap:** `stm32-sensor-node`, `esp32-connectivity`, and `rock5t-edge-platform` exist on GitHub but, as of this writing, contain no commits on `main`. `west update` will report `fatal: couldn't find remote ref main` for these three projects until each has an initial commit pushed. `west manifest --validate` is unaffected by this and will pass once `zephyr/` and its imported modules are present — validation only requires the manifest to resolve, not every project to be checked out with real content.

---

## 7. Environment Setup

Every developer, regardless of domain, starts the same way. Only `edge-ai-platform-manifest` is cloned by hand:

```bash
mkdir edge-ai-workspace && cd edge-ai-workspace

git clone https://github.com/hanifeee535/edge-ai-platform-manifest.git

west init -l edge-ai-platform-manifest
west update
```

`west update` reads `west.yml` and fetches `zephyr`, `stm32-sensor-node`, `esp32-connectivity`, and `rock5t-edge-platform` at their pinned revisions. The result:

```
edge-ai-workspace/
├── edge-ai-platform-manifest/
├── zephyr/
├── stm32-sensor-node/
├── esp32-connectivity/
└── rock5t-edge-platform/
```

A developer working on a single domain does not need all three product repositories, or Zephyr's full module set, on disk. Each project in `west.yml` carries a `groups:` tag (`stm32`, `connectivity`, `linux`), and the fetch can be scoped to just the projects needed by naming them explicitly:

```bash
west update zephyr stm32-sensor-node     # STM32-only work
west update esp32-connectivity           # connectivity-only work
```

The remaining, un-fetched repositories can be added later with the same command — nothing about the workspace needs to be recreated to do so.

---

## 8. Domain Development Workflows

The following assumes [Section 7](#7-environment-setup) has already been run and the relevant repository is present on disk.

### 8.1 STM32 Firmware Developer

```bash
cd edge-ai-workspace/stm32-sensor-node

west build -b <board>
west flash
west debug
```

Commit:

```bash
git add .
git commit -m "Add temperature sensor driver"
git push
```

`esp32-connectivity` and `rock5t-edge-platform` are not modified from this repository.

### 8.2 ESP32 Connectivity Developer

```bash
cd edge-ai-workspace/esp32-connectivity

idf.py build
idf.py flash
```

Development environment: ESP-IDF, or Zephyr where the application is built on Zephyr.

Commit:

```bash
git add .
git commit -m "Implement MQTT transport"
git push
```

### 8.3 Rock5T Edge AI Developer

```bash
cd edge-ai-workspace/rock5t-edge-platform

bitbake <image-name>
```

Development covers Yocto build configuration, kernel configuration, device tree, AI application code, and container deployment.

Commit:

```bash
git add .
git commit -m "Add AI inference pipeline"
git push
```

---

## 9. Integration and Release Workflow

The integration engineer maintains `edge-ai-platform-manifest` and is the one role that routinely runs a full, unscoped `west update` — every other repository, at every pinned revision, checked out at once. The responsibility is to verify one thing: does this exact combination of pinned versions build and run as a working product?

A release is created by the manifest, not by any single domain repository:

```
Edge AI Platform Release v1.0

Manifest:

stm32-sensor-node      v1.2.0
esp32-connectivity     v1.0.5
rock5t-edge-platform   v2.1.0
Zephyr                 v4.3.0
```

To cut it: each domain repository tags its own stable commit, `west.yml` is updated to pin those exact revisions, and the manifest repository itself is tagged (`edge-ai-platform-manifest v1.0`). Anyone reproduces the exact system afterward with:

```bash
git checkout v1.0
west update
```

If that sequence does not reproduce an identical, buildable system, something in the workflow was done wrong — usually an uncommitted local change, or a floating branch reference left in `west.yml` instead of a pinned commit or tag.

---

## 10. Continuous Integration Model

Each repository owns its own CI pipeline. There is no single monolithic build.

**STM32 CI**

```
Git Push
   |
Install Zephyr SDK
   |
west build
   |
Run tests
   |
Generate firmware artifact
```

**ESP32 CI**

```
Git Push
   |
Install ESP-IDF
   |
Build firmware
   |
Run tests
```

**Rock5T CI**

```
Git Push
   |
Build Yocto image
   |
Build AI applications
   |
Generate release artifacts
```

A CI failure is fixed in the repository whose pipeline failed — never by editing the manifest.

---

## 11. Rules

**Rule 1 — `zephyr/` is never edited directly.**
A required Zephyr modification is handled as an upstream contribution, a fork, or a patch repository — not a local edit that the next `west update` would silently overwrite.

**Rule 2 — Generated files are never committed.**
`build/`, `*.hex`, `*.bin`, `*.elf`, `*.o`, and similar artifacts do not belong in any repository.

**Rule 3 — The workspace is disposable.**
`rm -rf` on the workspace directory is a valid, safe operation regardless of its name or location, because everything of value exists in Git.

**Rule 4 — Local, unpushed state does not count.**
Anything not committed, pushed, and — for a release — tagged is treated as not existing.

**Rule 5 — Credentials are never stored inside the workspace.**
Access tokens are not kept as plaintext files inside the workspace directory or any repository. Use a Git credential helper or SSH keys instead; a stray token file sitting next to cloned repositories is a leak waiting to happen, not a convenience.

---

## 12. Adding a New Domain

Future components — a camera module, a mobile app, a cloud service, an AI model library — are added the same way, without restructuring anything already in place:

1. Create the new repository.
2. Add its CI pipeline.
3. Add an entry for it under `projects:` in `west.yml`.
4. Pin its version.
5. Release it through the manifest.

---

## 13. Final Architecture

```
                 Integration Team

                       |
                       |
        edge-ai-platform-manifest

                       |
       --------------------------------
       |              |               |
 STM32 Team       ESP32 Team      Linux Team
 stm32 repo       esp32 repo      rock5t repo

       |              |               |
       CI             CI              CI
       --------------------------------

              Project Release
              Manifest Tag
```

