---
name: create-gcp-vm-auto
description: Use this skill when the user wants to create a GCP Compute Engine VM in Mumbai (asia-south1-c) automatically via the gcloud CLI — pre-configured for Node.js + PM2 + Nginx hosting. Triggers on phrases like "Create VM for me like this", "create a VM", "spin up a GCP VM", "make me a Node VM", "create Mumbai VM and login". The skill installs gcloud if missing, generates an SSH key if missing, creates the VM with all preset settings + the Node/PM2/Nginx startup script, adds the public SSH key to the VM, and SSHs into the server.
---

# Create GCP VM (Automatic) — Mumbai, Node.js + PM2 + Nginx

A fully automated skill: the user says **"Create VM for me like this"** and the skill provisions a pre-configured GCP Compute Engine VM in **Mumbai (asia-south1-c)**, runs the Node/PM2/Nginx startup script, uploads the user's SSH public key, and opens an SSH session — all via `gcloud` CLI.

It asks the user **only** for inputs that cannot be defaulted. Everything else is hardcoded to the preferred preset.

---

## Preset values (hardcoded — NEVER ask the user)

| Setting | Value |
|---|---|
| **Region** | `asia-south1` (Mumbai) |
| **Zone** | `asia-south1-c` |
| **Machine type** | `e2-medium` (2 vCPU, 4 GB RAM — ~$30.58/mo) |
| **Operating system image** | `ubuntu-minimal-2510-questing-amd64` (Ubuntu 25.10 Minimal) |
| **Image project** | `ubuntu-os-cloud` |
| **Boot disk type** | `pd-balanced` (Balanced persistent disk) |
| **Boot disk size** | `30 GB` |
| **Snapshot schedule** | `default-schedule-1` (daily, 4–5 AM, asia storage) |
| **Firewall tags** | `http-server`, `https-server` (Allow HTTP + HTTPS) |
| **Ops Agent** | Enabled (Monitoring + Logging) |
| **Service account** | Compute Engine default |
| **Access scopes** | Default access |
| **Shielded VM** | vTPM + Integrity Monitoring (Secure Boot OFF) |
| **Provisioning model** | Standard |
| **Deletion protection** | Off |
| **Data encryption** | Google-managed key |
| **SSH user** | `ubuntu` |
| **Node.js** | `23.6.0` via NVM |
| **Process manager** | PM2 (latest) |
| **Web server** | Nginx |

---

## Required inputs (ask ONLY these)

Use `AskUserQuestion` to gather, in this order. Skip any question whose value is already known from context or environment.

1. **VM name** — default: `node-app-vm`. Rules: lowercase letters, digits, hyphens; must start with a letter; max 63 chars.
2. **GCP Project ID** — only ask if `gcloud config get-value project` returns nothing. Otherwise use the already-configured project and just confirm it with the user in a single sentence: `Using project: <id>. Continue?`

That's it. Do not ask about region, zone, machine type, image, disk, firewall, tags, service account, or startup script. Those are fixed.

---

## Execution flow

Run these phases in order. At each phase, print a one-line status update to the user. If a command fails, stop and show the exact error + remediation — do not silently continue.

### Phase 0 — Pre-flight: ensure `gcloud` CLI is installed

```bash
gcloud --version 2>/dev/null
```

- **If installed** → continue.
- **If not installed on macOS** → install via Homebrew (the user is on Darwin):
  ```bash
  # Check brew first
  brew --version 2>/dev/null || { echo "Homebrew required. Install from https://brew.sh"; exit 1; }
  brew install --cask google-cloud-sdk
  ```
  Then tell the user to restart their terminal or `source` the sdk init script, and re-run.
- **If on Linux** → point the user to `https://cloud.google.com/sdk/docs/install` (do not auto-install on Linux; too many distro variations).

### Phase 1 — Authenticate & select project

```bash
# Check if any account is active
gcloud auth list --filter=status:ACTIVE --format="value(account)"
```

- If empty → run `gcloud auth login` (opens browser). Wait for the user to complete.
- If the user has no `application-default` creds yet and plans to use SDKs later, suggest: `gcloud auth application-default login` (optional — don't block on it).

```bash
# Project
CURRENT_PROJECT=$(gcloud config get-value project 2>/dev/null)
```

- If `CURRENT_PROJECT` is empty → ask user for Project ID (see Required Inputs #2), then:
  ```bash
  gcloud config set project <PROJECT_ID>
  ```
- If non-empty → confirm it with user in one line.

### Phase 2 — Enable required APIs (idempotent — safe to re-run)

```bash
gcloud services enable compute.googleapis.com
```

### Phase 3 — Ensure SSH key exists at `~/.ssh/gcp-ssh-key`

```bash
KEY_PATH="$HOME/.ssh/gcp-ssh-key"
if [ ! -f "$KEY_PATH" ]; then
  mkdir -p "$HOME/.ssh"
  ssh-keygen -t rsa -b 2048 -f "$KEY_PATH" -C "ubuntu" -N ""
  chmod 600 "$KEY_PATH"
  chmod 644 "$KEY_PATH.pub"
fi
```

> Notes:
> - `-N ""` creates an empty passphrase so SSH can be non-interactive. If the user wants a passphrase, they can regenerate manually before running the skill.
> - The comment `-C "ubuntu"` is required — GCP parses the username from the key comment to create the matching Linux user.

Read the public key for injection into the VM metadata:

```bash
PUB_KEY=$(cat "$KEY_PATH.pub")
SSH_KEYS_VALUE="ubuntu:${PUB_KEY}"
```

### Phase 4 — Ensure snapshot schedule `default-schedule-1` exists (idempotent)

```bash
gcloud compute resource-policies describe default-schedule-1 \
  --region=asia-south1 2>/dev/null \
  || gcloud compute resource-policies create snapshot-schedule default-schedule-1 \
       --region=asia-south1 \
       --max-retention-days=14 \
       --start-time=22:00 \
       --daily-schedule \
       --storage-location=asia
```

> `--start-time=22:00` UTC ≈ 03:30 IST (within the 4–5 AM IST default window shown in the GCP console).

### Phase 5 — Write the startup script to a temp file

Write this **exact** content to `/tmp/gcp-vm-startup.sh` (do not modify):

```bash
#!/bin/bash
set -e

echo "🚀 Starting Node.js + PM2 + Nginx setup ..."

# ===== SYSTEM SETUP =====
sudo apt update -y
sudo apt upgrade -y
sudo apt install -y curl git nginx

sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx --no-pager || true

# ===== TARGET USER (hardcoded to 'ubuntu', the SSH user this skill provisions) =====
USERNAME="ubuntu"
USER_HOME="/home/$USERNAME"
NVM_DIR="$USER_HOME/.nvm"

# Wait up to 60s for the guest agent to create the ubuntu user from injected SSH key
for i in {1..30}; do
  id -u "$USERNAME" >/dev/null 2>&1 && break
  sleep 2
done

echo "👤 Installing for user: $USERNAME"

# ===== INSTALL NVM, NODE, PM2 =====
sudo -u $USERNAME bash <<EOF
set -e

export NVM_DIR="$NVM_DIR"
mkdir -p "\$NVM_DIR"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"

nvm install 23.6.0
nvm alias default 23.6.0
nvm use 23.6.0
npm install -g pm2@latest

if ! grep -q "NVM_DIR" "\$HOME/.bashrc"; then
  echo '' >> "\$HOME/.bashrc"
  echo 'export NVM_DIR="\$HOME/.nvm"' >> "\$HOME/.bashrc"
  echo '[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"' >> "\$HOME/.bashrc"
fi

echo 'source ~/.bashrc' >> "\$HOME/.bash_profile"
source ~/.bashrc

EOF

# ===== LINK NODE & PM2 GLOBALLY =====
NODE_PATH="$USER_HOME/.nvm/versions/node/v23.6.0/bin"
if [ -d "$NODE_PATH" ]; then
  sudo ln -sf "$NODE_PATH/node" /usr/bin/node
  sudo ln -sf "$NODE_PATH/npm" /usr/bin/npm
  sudo ln -sf "$NODE_PATH/npx" /usr/bin/npx
  sudo ln -sf "$NODE_PATH/pm2" /usr/bin/pm2
fi

# ===== VERIFY =====
echo "✅ Verification:"
sudo -u $USERNAME bash -c "source ~/.bashrc && node -v && npm -v && pm2 -v"

echo "🎉 Setup completed successfully for user $USERNAME!"
```

### Phase 6 — Create the VM

Run this single `gcloud` command. Substitute `<VM_NAME>` with the user's chosen name. Everything else is literal.

```bash
gcloud compute instances create <VM_NAME> \
  --zone=asia-south1-c \
  --machine-type=e2-medium \
  --image-family=ubuntu-minimal-2510-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --boot-disk-type=pd-balanced \
  --boot-disk-device-name=<VM_NAME> \
  --tags=http-server,https-server \
  --metadata-from-file=startup-script=/tmp/gcp-vm-startup.sh,ssh-keys=/tmp/gcp-vm-ssh-keys.txt \
  --metadata=enable-osconfig=TRUE,google-monitoring-enabled=TRUE,google-logging-enabled=TRUE,block-project-ssh-keys=TRUE \
  --shielded-vtpm \
  --shielded-integrity-monitoring \
  --provisioning-model=STANDARD \
  --scopes=default
```

> **Before running, write the SSH keys metadata to a file** (gcloud requires `ssh-keys` via `--metadata-from-file` since the value contains newlines):
> ```bash
> echo "$SSH_KEYS_VALUE" > /tmp/gcp-vm-ssh-keys.txt
> ```

> **Attach snapshot schedule to the boot disk after the VM is created** (snapshot policies attach to disks, not instances — `--resource-policies` on the instance command only accepts VM-scheduling policies):
> ```bash
> gcloud compute disks add-resource-policies <VM_NAME> \
>   --resource-policies=default-schedule-1 \
>   --zone=asia-south1-c
> ```

> **Firewall rules**: the `http-server` and `https-server` network tags map to the GCP default VPC's built-in firewall rules `default-allow-http` and `default-allow-https`. If the user is on a non-default VPC, those rules won't exist — in that case, create them:
> ```bash
> gcloud compute firewall-rules create default-allow-http \
>   --direction=INGRESS --action=ALLOW --rules=tcp:80 \
>   --source-ranges=0.0.0.0/0 --target-tags=http-server 2>/dev/null || true
> gcloud compute firewall-rules create default-allow-https \
>   --direction=INGRESS --action=ALLOW --rules=tcp:443 \
>   --source-ranges=0.0.0.0/0 --target-tags=https-server 2>/dev/null || true
> ```

> **Ops Agent**: installed automatically because `enable-osconfig=TRUE` + `google-monitoring-enabled=TRUE` + `google-logging-enabled=TRUE` metadata triggers the GCP OS Config agent to install Ops Agent.

### Phase 7 — Fetch external IP & wait for SSH to come up

```bash
EXTERNAL_IP=$(gcloud compute instances describe <VM_NAME> \
  --zone=asia-south1-c \
  --format='value(networkInterfaces[0].accessConfigs[0].natIP)')

echo "VM external IP: $EXTERNAL_IP"

# Wait for SSH port 22 to accept connections (up to ~90s)
for i in {1..30}; do
  nc -z -w 2 "$EXTERNAL_IP" 22 && break
  sleep 3
done
```

### Phase 8 — SSH into the VM

Tell the user:

```
VM ready! SSH command:
  ssh -i ~/.ssh/gcp-ssh-key ubuntu@<EXTERNAL_IP>
```

Then actually run it interactively (the skill should hand control to the SSH session — do NOT run it in the background):

```bash
ssh -i ~/.ssh/gcp-ssh-key -o StrictHostKeyChecking=accept-new ubuntu@$EXTERNAL_IP
```

> The startup script runs in the background on first boot — it can take **3–5 minutes** to finish installing Node + PM2 + Nginx. Inside the SSH session, the user can tail progress:
> ```bash
> sudo journalctl -u google-startup-scripts.service -f
> ```

---

## Post-create checklist (show to user after SSH command is printed)

- [ ] Wait 3–5 min for startup script to finish (node.js/pm2/nginx installs)
- [ ] Inside SSH, verify: `node -v && npm -v && pm2 -v && systemctl status nginx`
- [ ] Open in browser: `http://<EXTERNAL_IP>` — should show the Nginx welcome page
- [ ] Deploy your app:
  ```
  git clone <your-repo> && cd <dir>
  npm install
  pm2 start <entry-file>
  pm2 save
  pm2 startup   # follow the printed instruction to enable PM2 on boot
  ```
- [ ] Optional: point a domain at `<EXTERNAL_IP>`, then configure Nginx as a reverse proxy to your Node port.

---

## Teardown (when the user is done)

```bash
gcloud compute instances delete <VM_NAME> --zone=asia-south1-c --quiet
```

> The attached boot disk is deleted with the VM by default. Snapshots created by `default-schedule-1` persist — delete them manually if you don't want the storage charge.

---

## Estimated cost

**~$32.98/month** (~$0.05/hour) — e2-medium + 30 GB balanced disk. Snapshot storage varies. Stop the VM (`gcloud compute instances stop <VM_NAME> --zone=asia-south1-c`) to pause compute billing; disk charges continue.

---

## Summary of what the skill does end-to-end

1. Checks gcloud is installed (auto-installs on macOS via brew).
2. Ensures the user is authenticated and a project is set (prompts once if missing).
3. Enables Compute Engine API.
4. Generates `~/.ssh/gcp-ssh-key` (RSA, comment=`ubuntu`, no passphrase) if missing.
5. Ensures `default-schedule-1` snapshot policy exists in `asia-south1`.
6. Writes the Node/PM2/Nginx startup script to `/tmp/gcp-vm-startup.sh`.
7. Creates the VM in `asia-south1-c` as `e2-medium` / Ubuntu 25.10 Minimal / 30 GB balanced disk / HTTP+HTTPS tags / Ops Agent / snapshot schedule / startup script / SSH key injected.
8. Waits for SSH to open.
9. Hands the user an interactive SSH session as `ubuntu@<external-ip>`.

**User only ever answers: VM name (and Project ID if not pre-configured).**
