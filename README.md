# GcpVMCreate

A Claude Code skill that provisions a preset GCP Compute Engine VM in Mumbai (`asia-south1-c`), pre-configured for hosting **Node.js + PM2 + Nginx** apps. You say "create a VM" — the skill asks only for a name, then does the rest via `gcloud` CLI.

The full behaviour lives in [SKILL.md](SKILL.md). This README is the quick tour.

---

## What you get

One `gcloud compute instances create` call produces:

| Setting | Value |
|---|---|
| Region / Zone | `asia-south1` / `asia-south1-c` (Mumbai) |
| Machine type | `e2-medium` (2 vCPU, 4 GB RAM — ~$30/mo) |
| OS image | `ubuntu-minimal-2510-amd64` (Ubuntu 25.10 Minimal) |
| Boot disk | 30 GB `pd-balanced` |
| Snapshot schedule | `default-schedule-1` (daily, Asia storage) — attached to boot disk |
| Firewall tags | `http-server`, `https-server` |
| Ops Agent | Enabled (monitoring + logging) |
| SSH user | `ubuntu` (key at `~/.ssh/gcp-ssh-key`) |
| Node.js | `23.6.0` via NVM |
| Process manager | PM2 (latest) |
| Web server | Nginx |
| Project-wide SSH keys | **Blocked** (see below) |

Total first-boot time to a working Node/PM2/Nginx stack: **~3–5 min** after the VM reports `RUNNING`.

---

## Quickstart

Prereqs (one-time):
- `gcloud` CLI installed and authenticated (`gcloud auth login`)
- A GCP project set (`gcloud config set project <PROJECT_ID>`)
- Homebrew on macOS (the skill will auto-install `gcloud` via `brew install --cask google-cloud-sdk` if missing)

Run it:

```
"Create VM for me like this"   →  pick a name (default: node-app-vm)  →  SSH session
```

Or manually, following [SKILL.md](SKILL.md) phases 0–8:

```bash
# Phase 5 — write startup script from SKILL.md to /tmp/gcp-vm-startup.sh
# Phase 6 — create the VM (full command in SKILL.md:215)
gcloud compute instances create <VM_NAME> \
  --zone=asia-south1-c \
  --machine-type=e2-medium \
  --image-family=ubuntu-minimal-2510-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --boot-disk-type=pd-balanced \
  --tags=http-server,https-server \
  --metadata-from-file=startup-script=/tmp/gcp-vm-startup.sh,ssh-keys=/tmp/gcp-vm-ssh-keys.txt \
  --metadata=enable-osconfig=TRUE,google-monitoring-enabled=TRUE,google-logging-enabled=TRUE,block-project-ssh-keys=TRUE \
  --shielded-vtpm --shielded-integrity-monitoring \
  --provisioning-model=STANDARD --scopes=default

# Phase 6b — attach snapshot schedule to the BOOT DISK (not the instance)
gcloud compute disks add-resource-policies <VM_NAME> \
  --resource-policies=default-schedule-1 \
  --zone=asia-south1-c

# Phase 8 — SSH in
ssh -i ~/.ssh/gcp-ssh-key ubuntu@<EXTERNAL_IP>
```

After SSH, verify the startup script finished:

```bash
sudo journalctl -u google-startup-scripts.service -f
# wait for: "🎉 Setup completed successfully for user ubuntu!"
node -v && npm -v && pm2 -v && systemctl is-active nginx
```

---

## Key design decisions (and the gotchas they fix)

These three fixes cost real debugging time on the first VM. They are now baked into the skill.

### 1. Hardcoded `USERNAME="ubuntu"` in the startup script — [SKILL.md:156-167](SKILL.md#L156-L167)

**The bug**: the original script detected the target user with `USERNAME=$(ls /home | head -n 1)`. If the GCP project had **any other SSH key in project-wide metadata**, the guest agent auto-created a user for it (e.g. `ashishchikane` from a teammate's key). Alphabetical sort made the teammate's user win, so Node got installed under `/home/ashishchikane/.nvm/...`. Symlinks in `/usr/bin` pointed into a home dir with mode 750 — so when you SSH'd in as `ubuntu`, `node -v` returned "command not found" because the kernel couldn't traverse into someone else's home.

**The fix**: hardcode `USERNAME="ubuntu"` and add a 60s wait loop in case the guest agent hasn't created the user yet by the time the startup script runs.

### 2. `block-project-ssh-keys=TRUE` — [SKILL.md:226](SKILL.md#L226)

**The bug**: even with (1) fixed, every other project SSH key still auto-provisions a Linux user on the VM — unnecessary users, unnecessary home dirs, unnecessary surprise when auditing `/home`.

**The fix**: block project-wide keys at the instance level. Only the `ubuntu:<pubkey>` this skill injects as **instance metadata** works. Per-VM isolation without needing OS Login.

### 3. Snapshot policy attaches to the **disk**, not the instance — [SKILL.md:234-240](SKILL.md#L234-L240)

**The bug**: the original `gcloud compute instances create` used `--resource-policies=default-schedule-1`. But `--resource-policies` on an instance only accepts VM-scheduling policies (`VmMaintenancePolicy`, `GroupPlacementPolicy`, `InstanceSchedulePolicy`). Snapshot schedules are disk-level resources. Result: `ERROR: Invalid value for field 'resource.resourcePolicies[0]'`.

**The fix**: create the VM first, then attach the snapshot schedule to the boot disk with `gcloud compute disks add-resource-policies <VM_NAME>`.

---

## Teardown

```bash
# delete VM (boot disk goes with it)
gcloud compute instances delete <VM_NAME> --zone=asia-south1-c --quiet

# snapshots created by default-schedule-1 are NOT deleted — check and prune:
gcloud compute snapshots list --filter="sourceDisk~<VM_NAME>"
gcloud compute snapshots delete <SNAPSHOT_NAME> --quiet
```

Stop (pause compute billing but keep the disk):

```bash
gcloud compute instances stop <VM_NAME> --zone=asia-south1-c
```

---

## Cost

~**$32.98/month** (~$0.05/hour) for the `e2-medium` + 30 GB `pd-balanced` disk. Snapshot storage is extra (a few cents per GB-month in `asia` storage).

---

## Files

- [SKILL.md](SKILL.md) — the skill definition. Phases 0–8, preset table, exact `gcloud` commands, startup script.
- [README.md](README.md) — this file.
