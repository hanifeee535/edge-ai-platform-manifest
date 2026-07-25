# Getting Started — Edge AI Multi sensor analyzer

---

## 1. What This Project Is

A multi-domain embedded project. 
it is three independently-versioned software components, integrated by a manifest:

```
                     Edge AI Multi sensor analyzer
                                |
            ----------------------------------------------------
            |                       |                          |
        STM32 MCU                ESP32                       Rock5T
     Real-time Sensore     Provides wireless                Linux + AI
            Node            data transfer from
                        sensor node to edge server
        Zephyr RTOS          Zephyr/FreeRTOS                Yocto Linux
```

| Domain | Repository | Role | RTOS/OS |
|---|---|---|---|
| Real-time control | `stm32-sensor-node` | Sensor acquisition, drivers, power management, comms protocol | Zephyr RTOS |
| Connectivity | `esp32-connectivity` | WiFi, BLE, MQTT, gateway comms, OTA transport | ESP-IDF / Zephyr |
| Linux + AI | `rock5t-edge-linux` | Yocto image, kernel/device tree, AI inference apps, containers | Yocto Linux |
| Integration | `edge-ai-platform-manifest` | Declares which commit of each of the above (plus which Zephyr version) makes up a project release | — |

Each domain has its own toolchain, release cadence, and CI. They are **not** developed in one repo, because they don't share a build system, a language, or a release rhythm.

---

## 2. Workspace structure

```
~/edge-ai-workspace                 <- disposable, machine-local, NOT itself a git repo
├── .west/                          <- west's bookkeeping (config, manifest pointer)
├── edge-ai-platform-manifest/      <- git repo: west.yml + docs/hardware/scripts/test
├── stm32-sensor-node/              <- git repo: Zephyr application
├── esp32-connectivity/             <- git repo: connectivity firmware
├── rock5t-edge-linux/              <- git repo: Yocto/Linux layer
└── zephyr/                         <- pulled in by `west update`, per west.yml's pinned revision
```

**The `~/edge-ai-workspace` directory can be deleted entirely and rebuilt from nothing but the manifest repo.**

---

## 3. How the Manifest Ties It Together

The manifest repository does **not** contain any of the three domains' source code. Its job is purely integration: it names the exact revisions that make up a buildable project.

Current manifest (`edge-ai-platform-manifest/west.yml`):

```yaml
manifest:
  version: "0.13"

  projects:
    - name: zephyr
      url: https://github.com/zephyrproject-rtos/zephyr
      revision: v4.3.0

  self:
    path: edge-ai-platform-manifest
```

Today this pins Zephyr `v4.3.0`. As the project matures, `west.yml` is where pinned revisions for `stm32-sensor-node`, `esp32-connectivity`, and any shared modules get added, so that a full project release reads like:

```
Edge AI Device v1.0
  stm32-sensor-node : 5ab21d
  esp32-connectivity: 8dc91f
  rock5t-edge-linux : 91ef22
  zephyr            : v4.3.0
```

**A dependency version bump is made in `west.yml`, not by hand-editing files inside `zephyr/`.** The manifest is the single source of truth for what version of what makes up the build.

The `edge-ai-platform-manifest/` repo also owns:

- `docs/` — architecture and process documentation (this file lives here)
- `hardware/` — schematics, board bring-up notes, pinout references
- `scripts/` — cross-repo tooling (e.g. release scripts, workspace bootstrap helpers)
- `test/` — system/integration-level tests that span more than one domain
- `.github/workflows/` — CI for the manifest/release pipeline itself

---

## 4. Setup

### 4.1 Prerequisites (one-time, per machine)

These are installed **once** on a machine and shared across every west workspace created there afterward; they are not reinstalled per project:

1. **West** — the multi-repo meta-tool.
   ```
   pip3 install --user west
   ```
   Verify: `west --version` (this machine currently has v1.5.0).

2. **Zephyr SDK** — compiler, linker, debugger, flashing tools. Installed independently of any workspace, e.g.:
   ```
   ~/zephyr-sdk-0.17.4
   ```
   Multiple workspaces on the same machine share one SDK install; a second copy per project is not needed.

3. **Python 3 + the Zephyr Python dependencies** (`pyelftools`, `pykwalify`, etc.) — installed via `requirements.txt` inside `zephyr/` after the first `west update`, not before.

On a brand-new machine, the SDK and `west` are installed first; the steps below assume both are already on `PATH`.

### 4.2 Bootstrap the Workspace

```bash
# 1. Clone the manifest — the only repository cloned by hand
mkdir -p ~/edge-ai-workspace
cd ~/edge-ai-workspace
git clone <git-hosting-url>/edge-ai-platform-manifest.git

# 2. Point west at it
west init -l edge-ai-platform-manifest

# 3. Pull everything the manifest declares (this fetches zephyr/ at v4.3.0)
west update

# 4. Install Zephyr's Python dependencies (one-time per workspace)
pip3 install --user -r zephyr/scripts/requirements.txt
```

At the end of this, `west list` should show:

```
manifest     edge-ai-platform-manifest    HEAD
zephyr       zephyr                       v4.3.0
```


> **Note on this specific workspace:** the three project repositories (`stm32-sensor-node`, `esp32-connectivity`, `rock5t-edge-linux`) are currently empty skeleton repos (git-initialized, no commits yet, no remote configured). They are not yet declared as `projects:` in `west.yml`. Until a repository has real content and a remote, it is referenced directly by path when work is done on it; once it is ready to be pinned into project releases, it is added to `west.yml` under `projects:` following the same pattern as the `zephyr` entry.

### 4.3 Sanity-Check the Toolchain

```bash
west build -p always -b <board_name> stm32-sensor-node   # once stm32-sensor-node has an app + boards/
```

A missing-board-or-app error at this stage indicates the repository has not been populated yet (see the note above); it does not indicate a broken environment.

---

## 5. Day-to-Day Development Workflow

The repository touched matches the domain being changed. A normal change rarely touches more than one repository.

### Working on real-time firmware (STM32)

```bash
cd ~/edge-ai-workspace/stm32-sensor-node
# edit code
west build -b <board> .
west flash
git add -A && git commit -m "..."
git push
```

### Working on connectivity firmware (ESP32)

```bash
cd ~/edge-ai-workspace/esp32-connectivity
# edit code, build with idf.py or west depending on the app's toolchain
git add -A && git commit -m "..."
git push
```

### Working on the Linux/AI platform (Rock5T)

```bash
cd ~/edge-ai-workspace/rock5t-edge-linux
# edit Yocto layers / recipes / AI application code
git add -A && git commit -m "..."
git push
```

### Practices to Avoid

- Editing inside `zephyr/` directly. A required Zephyr change is handled as an upstream contribution or a tracked fork revision in `west.yml`, not a local hand-edit.
- Committing build output (`build/`, `*.hex`, `*.bin`) — see [Section 8](#8-rules-that-must-not-be-broken).
- Treating `~/edge-ai-workspace` as backup. State that exists only locally is considered not to exist.

Each push to a repository triggers that repository's own CI; manually rebuilding the other domains to validate a change is not required.

---

## 6. Continuous Integration

Each project repository owns its own CI pipeline — there is no single monolithic build. A typical pipeline (e.g. for `stm32-sensor-node`) looks like:

```
git push
   |
Checkout code
   |
Install Zephyr environment (west update, SDK)
   |
west build
   |
Run tests
   |
Generate firmware artifact  ->  stm32_sensor_node.hex
```

The manifest repository's own CI (`edge-ai-platform-manifest/.github/workflows/`) is different in kind: instead of building firmware, it validates that `west.yml` is well-formed and that the pinned revisions actually resolve — it's the integration/release gate, not a firmware build.

A CI failure is fixed in the repository whose CI failed. A red pipeline in `stm32-sensor-node` is never fixed by editing the manifest.

---

## 7. Releases

A project release is a statement made by the manifest, not by any single domain repo:

```
Release: Edge AI Device v1.0

stm32-sensor-node : v1.2.3
esp32-connectivity: v2.0.1
rock5t-edge-linux : v3.4.0
zephyr            : v4.3.0
```

To cut a release: each domain repo tags/stabilizes its own commit, then the manifest's `west.yml` is updated to point at those exact revisions and the manifest itself is tagged. Anyone — a CI system or a new hire months later — can reproduce that exact project by cloning the manifest at that tag and running `west update`. If a release cannot be reproduced this way, something in the workflow was done wrong (usually: an uncommitted local change, or a floating branch reference instead of a pinned commit/tag in `west.yml`).

---

## 8. Rules That Must Not Be Broken

**Rule 1 — Generated files are never committed.**
`build/`, `*.hex`, `*.bin`, and similar artifacts do not belong in any repository. They are added to `.gitignore` in each project repo if not already present.

**Rule 2 — External dependencies are never hand-modified.**
Nothing under `zephyr/` or a future `modules/` directory is edited directly. A required upstream Zephyr change is handled as a pinned-fork or patch-via-manifest decision, not a local edit that `west update` would silently overwrite anyway.

**Rule 3 — Every release must be reproducible from source control alone.**
Deleting `~/edge-ai-workspace`, re-running the four bootstrap commands in [4.2](#42-bootstrap-the-workspace), and rebuilding should produce an identical, buildable project. Any deviation indicates the workspace (or a repository) has drifted from what is committed; that is treated as a bug to fix immediately, not a quirk to work around.

**Rule 4 — The workspace is disposable; the repos are not.**
Local, uncommitted state in `~/edge-ai-workspace` is never treated as the record of truth. If it is not pushed, it does not exist from the project's point of view.

---

## 9. Where This Goes Next

The multi-repo + manifest model is intentionally built to absorb new hardware/software domains without restructuring anything already in place — for example a camera module, an AI model-runtime component, a cloud service, a companion mobile app, or additional gateway firmware would each become their own repository and a new `projects:` entry in `west.yml`, following exactly the pattern `zephyr` follows today.

When it is unclear whether a new domain belongs in its own repository or inside an existing one, the test is: *does it have its own toolchain, its own release cadence, or its own test strategy?* A yes to any of those indicates a new repository is warranted.

---

## 10. Quick Reference

| Goal | Action |
|---|---|
| Set up a new machine | Install `west` + Zephyr SDK, then §4.2 bootstrap |
| Rebuild the workspace from scratch | `rm -rf ~/edge-ai-workspace` then §4.2 again |
| Change STM32 firmware | Edit in `stm32-sensor-node/`, `west build`/`west flash` |
| Change connectivity firmware | Edit in `esp32-connectivity/` |
| Change the Linux/AI image | Edit in `rock5t-edge-linux/` |
| Bump the Zephyr version | Edit `revision:` in `edge-ai-platform-manifest/west.yml`, then `west update` |
| Add a new hardware/software domain | New repo + new `projects:` entry in `west.yml` |
| Cut a project release | Pin each domain's commit/tag in `west.yml`, tag the manifest |
