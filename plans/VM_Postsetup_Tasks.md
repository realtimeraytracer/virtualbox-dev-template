# Plan: VM Post-Setup Tasks

## Overview

Four tasks in order. Do them sequentially — do not skip any.

1. **Credential audit** — find every credential, key, and secret across the system; document and back up all of it to Google Drive
2. **Fix `VM_Template_Setup.md`** — edit the plan file to reflect what actually worked
3. **Fix the template timezone** — change America/Chicago → America/Los_Angeles on the live VM, then re-export the OVA
4. **Write comprehensive documentation** — create `c:\Dev\docs\VM_Development_Guide.md` covering the full lifecycle

---

## Task 1 — Credential Audit and Backup

**Goal:** Find every credential, SSH key, API key, and secret that exists anywhere on this machine. Document all of it in Google Drive. Back up SSH private keys. Flag anything incomplete so the user can fill it in.

This task has three phases: **Collect**, **Document**, and **Back up**.

### Known gaps going into this audit (discovered in advance)

- The WSL git email is set to the placeholder `your@email.com` — flag this, do not guess the real value
- The Gemini API key in `G:\My Drive\dev\secrets.env` is set to `REPLACE_WITH_REAL_VALUE` — flag this
- No GitHub access credentials have been found — the method (SSH vs HTTPS) is unknown
- Neither SSH private key has been backed up to Google Drive

---

### Phase A — Collect

Run each of the following discovery commands and note the output. The agent must read the actual content to fill in the documentation accurately — do not skip any step.

**A1. Windows SSH keys**

List the contents of `C:\Users\nicho\.ssh\`:
```powershell
Get-ChildItem "$env:USERPROFILE\.ssh\" | Select-Object Name, Length, LastWriteTime
```
Then read the public key:
```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```
Note the full public key string.

**A2. WSL SSH keys**

```bash
wsl -d Ubuntu-24.04 -u dev bash -c "ls -la ~/.ssh/ && echo '---' && cat ~/.ssh/id_ed25519.pub"
```
Note the full public key string. Compare it to the Windows public key from A1 — determine whether they are the same key or different keys.

**A3. Windows git identity**

```powershell
git config --global --list 2>$null
```
If no output, also try:
```powershell
Get-Content "$env:USERPROFILE\.gitconfig" -ErrorAction SilentlyContinue
```
Note: name, email, defaultBranch, credential helper.

**A4. WSL git identity**

```bash
wsl -d Ubuntu-24.04 -u dev bash -c "git config --global --list"
```
Note: name, email, defaultBranch. The email `your@email.com` is a known placeholder — flag it.

**A5. GitHub access method**

```bash
wsl -d Ubuntu-24.04 -u dev bash -c "cat ~/.ssh/known_hosts | grep github"
```
Also check:
```bash
wsl -d Ubuntu-24.04 -u dev bash -c "git config --global credential.helper"
```
And from PowerShell:
```powershell
git config --global credential.helper
```
Determine: does GitHub access use SSH keys, HTTPS with a credential helper, or neither? Note the result.

**A6. Windows Credential Manager — git entries**

```powershell
cmdkey /list | Select-String -Pattern "git|github|bitbucket|gitlab" -CaseSensitive:$false
```
Note any entries found.

**A7. Claude Code credentials**

```bash
wsl -d Ubuntu-24.04 -u dev bash -c "python3 -c \"
import json
with open('/home/dev/.claude/.credentials.json') as f:
    d = json.load(f)
print('subscriptionType:', d.get('subscriptionType', 'not found'))
print('has OAuth token:', 'claudeAiOauth' in d)
print('keys present:', list(d.keys()))
\" 2>/dev/null || echo 'credentials.json not found at expected path'"
```
Also check the Windows-side Claude credentials directory:
```powershell
Get-ChildItem "$env:USERPROFILE\.claude\" -ErrorAction SilentlyContinue | Select-Object Name
```
Note the subscription type and whether credentials exist on both sides.

**A8. Current state of secrets.env**

```powershell
Get-Content "G:\My Drive\dev\secrets.env"
```
Note which values are real and which are still placeholders.

**A9. VM credentials summary**

```powershell
Get-Content "G:\My Drive\dev\vm-credentials.md"
```
Confirm all passwords and keys are present and not placeholders.

**A10. VirtualBox VM inventory**

```powershell
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage list vms
VBoxManage list runningvms
```
Note: what VMs exist, which are running.

---

### Phase B — Document

Create the file `G:\My Drive\dev\all-credentials.md`. Write it with the following structure, filling in all real values found in Phase A. For anything that is unknown, a placeholder, or missing, write a clearly marked `[ACTION REQUIRED]` note.

```markdown
# All Development Credentials
Last updated: <today's date>

This is the master credential reference for this development environment.
See also: vm-credentials.md (VM-specific), secrets.env (API keys and secrets).

---

## SSH Keys

### Windows SSH Key
- Location: C:\Users\nicho\.ssh\id_ed25519 (private), id_ed25519.pub (public)
- Public key: <full public key string from A1>
- Backup: G:\My Drive\dev\ssh-keys\windows-id_ed25519.pub
- Private key backup: G:\My Drive\dev\ssh-keys\windows-id_ed25519 (see note below)
- Used for: SSH into all dev VMs from Windows PowerShell and Antigravity

### WSL SSH Key
- Location (in WSL): /home/dev/.ssh/id_ed25519 (private), id_ed25519.pub (public)
- Public key: <full public key string from A2>
- Same as Windows key: <yes / no — based on comparison>
- Backup: G:\My Drive\dev\ssh-keys\wsl-id_ed25519.pub
- Private key backup: G:\My Drive\dev\ssh-keys\wsl-id_ed25519 (see note below)
- Used for: SSH from WSL terminal, git operations via SSH

### SSH Key Backup Note
Private key backups are stored in G:\My Drive\dev\ssh-keys\.
Google Drive is synced to the cloud. Do not share this folder.
To restore: copy the private key file back to ~/.ssh/id_ed25519 and set permissions 600.

---

## Git Identity

### Windows Git Config
- Name: <value or "[ACTION REQUIRED: not configured]">
- Email: <value or "[ACTION REQUIRED: not configured]">
- Credential helper: <value or "none">
- Config location: C:\Users\nicho\.gitconfig

### WSL Git Config
- Name: <value from A4>
- Email: <value from A4 — if "your@email.com", write "[ACTION REQUIRED: placeholder not replaced]">
- Default branch: main
- Config location: /home/dev/.gitconfig

---

## GitHub Access

- Method: <SSH / HTTPS with credential manager / unknown>
- SSH key used: <Windows / WSL / neither>
- GitHub known host: <present / not present in known_hosts>
- Status: <working / [ACTION REQUIRED: not configured]>

To test GitHub SSH access from WSL:
  wsl -d Ubuntu-24.04 -u dev bash -c "ssh -T git@github.com"
Expected: "Hi <username>! You've successfully authenticated..."

---

## API Keys

All API keys are stored in G:\My Drive\dev\secrets.env.

| Key | Status |
|-----|--------|
| GEMINI_API_KEY | <"set" or "[ACTION REQUIRED: still REPLACE_WITH_REAL_VALUE placeholder]"> |
| ANTHROPIC_API_KEY | <"set" or "commented out (not needed)" or "[ACTION REQUIRED]"> |

To add a key: edit G:\My Drive\dev\secrets.env directly.

---

## Claude Code

- Subscription: Pro (not Max — usage menu will not appear, this is expected)
- Credentials stored in WSL: /home/dev/.claude/.credentials.json
- Credentials stored in Windows: C:\Users\nicho\.claude\ (settings only, no OAuth token)
- Re-authenticate if needed: run `claude` in WSL terminal → follow login prompt

---

## VM Credentials

See G:\My Drive\dev\vm-credentials.md for all VM passwords and IPs.

Summary:
- Linux dev user password: stored in vm-credentials.md
- PostgreSQL superuser password: stored in vm-credentials.md
- PostgreSQL dev role password: stored in vm-credentials.md
- All VMs use the same credentials (cloned from template)

---

## Windows Credential Manager

Git-related entries found:
<list from A6, or "None found">

---

## VirtualBox VM Inventory

<list from A10>

Template OVA: C:\Dev\vm-templates\dev-template.ova

---

## Action Items

List every [ACTION REQUIRED] found above as a numbered list here.
Example:
1. WSL git email is still placeholder — set real email: `git config --global user.email "real@email.com"`
2. Gemini API key not set — add real value to G:\My Drive\dev\secrets.env
3. GitHub SSH access not configured — add WSL public key to GitHub account settings

If there are no action items, write "None — all credentials are fully documented."
```

---

### Phase C — Back Up SSH Private Keys

Back up both SSH private keys to Google Drive. These are critical — without them, access to all VMs is lost if the machine is wiped.

**Create the backup directory:**
```powershell
New-Item -ItemType Directory -Path "G:\My Drive\dev\ssh-keys" -Force
```

**Back up the Windows private key:**
```powershell
Copy-Item "$env:USERPROFILE\.ssh\id_ed25519" "G:\My Drive\dev\ssh-keys\windows-id_ed25519"
Copy-Item "$env:USERPROFILE\.ssh\id_ed25519.pub" "G:\My Drive\dev\ssh-keys\windows-id_ed25519.pub"
Write-Host "Windows SSH key backed up."
```

**Back up the WSL private key:**
```powershell
# Copy from WSL filesystem to Google Drive via Windows path
$wslKey = wsl -d Ubuntu-24.04 -u dev bash -c "cat ~/.ssh/id_ed25519"
$wslPub = wsl -d Ubuntu-24.04 -u dev bash -c "cat ~/.ssh/id_ed25519.pub"
Set-Content "G:\My Drive\dev\ssh-keys\wsl-id_ed25519" $wslKey
Set-Content "G:\My Drive\dev\ssh-keys\wsl-id_ed25519.pub" $wslPub
Write-Host "WSL SSH key backed up."
```

**Verify:**
```powershell
Get-ChildItem "G:\My Drive\dev\ssh-keys\" | Select-Object Name, Length
```
Expected: four files — `windows-id_ed25519`, `windows-id_ed25519.pub`, `wsl-id_ed25519`, `wsl-id_ed25519.pub`.

> **Note to agent:** Do not print the private key contents in any summary or log output. Only confirm that the files were written and their byte sizes.

---

### Phase D — Report to User

After completing phases A, B, and C, output a brief summary:
- How many action items were found (items marked `[ACTION REQUIRED]`)
- List each action item plainly so the user knows exactly what still needs their attention
- Confirm that private key backups succeeded and their file sizes

Then continue to Task 1.

---

Do all three tasks in order. Do not skip any.

---

## Task 2 — Update VM_Template_Setup.md

File: `c:\Dev\plan\VM_Template_Setup.md`

Read the file first. Then make the following specific edits. Do not rewrite the entire file — make targeted edits only.

### Edit 1: Fix the ISO filename (Part 1, ISO download section)

Change:
```
ubuntu-24.04.2-live-server-amd64.iso
```
To:
```
ubuntu-24.04.4-live-server-amd64.iso
```
This appears in multiple places (the download URL, the `$isoPath` variable, and any verification commands). Change every occurrence.

### Edit 2: Replace Part 3 with GUI-first installation

Part 3 is currently titled "Unattended Ubuntu Installation" and uses `VBoxManage unattended install`. This does not work with Ubuntu 24.04 (Subiquity incompatibility). Replace the entire content of Part 3 with the following:

---

**## Part 3 — Ubuntu Installation (GUI)**

`VBoxManage unattended install` is not compatible with Ubuntu 24.04's Subiquity installer. Install via the GUI instead.

**Start the VM with a GUI window:**
```powershell
VBoxManage startvm $vmName --type gui
```

A VirtualBox window opens showing the Ubuntu installer. Complete the installer with these exact settings:

- **Language**: English
- **Keyboard**: English (US)
- **Type**: Ubuntu Server (NOT minimized)
- **Network**: Leave defaults (DHCP is fine — static IP configured later via SSH)
- **Proxy**: Leave blank
- **Mirror**: Leave default
- **Storage**: Use entire disk, no LVM, accept all defaults
- **Profile setup**:
  - Your name: `Dev User`
  - Server name: `dev-template`
  - Username: `dev`
  - Password: `<DEV_PASSWORD>` (from vm-credentials.md)
  - Confirm password: same
- **Ubuntu Pro**: Skip
- **SSH**: Check "Install OpenSSH server" — this is required
- **Featured snaps**: Do not select anything, skip
- **Installation**: Wait for it to complete (~10 minutes)
- **Reboot**: When prompted, press Enter to reboot

After the reboot the VM will boot into Ubuntu and display a login prompt. Wait 30 seconds for SSH to start, then continue to Part 4.

> **Note:** The VirtualBox window may show "Remove installation medium" — press Enter or close the dialog. The VM will reboot on its own.

**Verify SSH is accessible before continuing:**
```powershell
ssh -p 2222 -o "StrictHostKeyChecking=no" -o "ConnectTimeout=10" dev@localhost "echo ready"
```
If this returns `ready`, continue to Part 4. If it times out, wait 30 more seconds and retry.

---

### Edit 3: Add ordering note before Part 5 (Netplan/Static IP)

At the top of Part 5, add this warning box:

```
> **Important:** Passwordless sudo is configured in Part 6, but the commands in this
> section need sudo. Until Part 6 runs, prefix every `sudo` command with
> `echo "<DEV_PASSWORD>" | sudo -S` instead. The commands below already do this.
```

Then update the SSH commands in Part 5 that write the netplan config, replacing:
```
sudo tee /etc/netplan/01-network.yaml
sudo chmod 600 /etc/netplan/01-network.yaml
sudo netplan apply
```
With the password-prefixed versions:
```
echo "<DEV_PASSWORD>" | sudo -S tee /etc/netplan/01-network.yaml
echo "<DEV_PASSWORD>" | sudo -S chmod 600 /etc/netplan/01-network.yaml
echo "<DEV_PASSWORD>" | sudo -S netplan apply
```

### Edit 4: Split the nvm install into two SSH calls (Part 8)

The current Part 8 runs nvm install and nvm use in a single SSH session. This fails because `nvm` is not available in the PATH of a non-interactive SSH session immediately after install. Replace the single SSH block with two separate calls:

```powershell
# Step 1: Install nvm
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash"

# Step 2: Use nvm to install Node.js 22 (new SSH session picks up .bashrc changes)
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 @'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 22
nvm use 22
nvm alias default 22
'@
```

### Edit 5: Remove the Fallback section

The section titled "Fallback: If Unattended Install Fails" at the end of the document can be removed entirely. The GUI install is now the primary method. The fallback content is no longer needed.

### Edit 6: Update the Summary table

In the Summary table at the end, update:
- `ubuntu-24.04.2` → `ubuntu-24.04.4`
- Add a row: `Install method | GUI (VBoxManage unattended install incompatible with 24.04)`

---

## Task 3 — Fix Timezone on the Template VM

The timezone was set to `America/Chicago` during the original build. It needs to be `America/Los_Angeles` (Pacific Time). Fix it on the live VM, then re-export the OVA.

### Step 1: Add VirtualBox to PATH (if not already in session)

```powershell
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
```

### Step 2: Start the template VM

```powershell
VBoxManage startvm "dev-template" --type headless
Write-Host "VM starting. Waiting for SSH..."
```

### Step 3: Wait for SSH to be available

Poll until SSH responds. The VM should be reachable at 192.168.56.100 (host-only adapter) within ~30 seconds.

```powershell
$sshReady = $false
$attempts = 0
while (-not $sshReady -and $attempts -lt 20) {
    $attempts++
    Start-Sleep -Seconds 10
    $result = ssh -o "ConnectTimeout=5" -o "StrictHostKeyChecking=no" `
        -i "$env:USERPROFILE\.ssh\id_ed25519" `
        dev@192.168.56.100 "echo ready" 2>$null
    if ($result -eq "ready") {
        $sshReady = $true
        Write-Host "SSH is up."
    } else {
        Write-Host "Attempt $attempts/20 — waiting..."
    }
}
if (-not $sshReady) {
    Write-Host "ERROR: Could not reach VM after ~3 minutes. Check VM status:"
    VBoxManage showvminfo "dev-template" | Select-String "State:"
    exit 1
}
```

### Step 4: Change the timezone

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo timedatectl set-timezone America/Los_Angeles && timedatectl"
```

Expected output: shows `Time zone: America/Los_Angeles (PST, -0800)` or similar.

### Step 5: Shut down the VM cleanly

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 "sudo shutdown -h now"
```

### Step 6: Wait for VM to reach powered-off state

```powershell
$stopped = $false
$attempts = 0
while (-not $stopped -and $attempts -lt 24) {
    Start-Sleep -Seconds 5
    $attempts++
    $state = VBoxManage showvminfo "dev-template" | Select-String "State:"
    if ($state -match "powered off") {
        $stopped = $true
        Write-Host "VM powered off."
    }
}
if (-not $stopped) {
    Write-Host "VM did not stop cleanly. Force stopping."
    VBoxManage controlvm "dev-template" poweroff
    Start-Sleep -Seconds 5
}
```

### Step 7: Re-export the OVA (overwrite existing)

```powershell
VBoxManage export "dev-template" `
    --output "C:\Dev\vm-templates\dev-template.ova" `
    --ovf20
Write-Host "OVA updated: C:\Dev\vm-templates\dev-template.ova"
```

### Step 8: Update vm-credentials.md with the timezone fix

Append to `G:\My Drive\dev\vm-credentials.md`:

```
## Changelog
- 2026-02-28: Timezone corrected from America/Chicago to America/Los_Angeles
```

---

## Task 4 — Write Comprehensive Documentation

Create a new directory and file:

- Directory: `c:\Dev\docs\`
- File: `c:\Dev\docs\VM_Development_Guide.md`

Write the file with the following content. Write it completely — do not leave placeholders.

---

The file must contain all of the following sections, written in full prose with exact commands:

### Section 1: Overview

Describe the architecture: Windows 11 host running VirtualBox, Ubuntu 24.04.4 LTS Server VMs, connected via SSH Remote in Google Antigravity. One VM per project. Each VM has PostgreSQL 17 inside it. The Windows host connects via the host-only network (192.168.56.x). NAT adapter gives the VM internet access.

Include a quick-reference table:

| Item | Value |
|---|---|
| Template OVA | `C:\Dev\vm-templates\dev-template.ova` |
| Credentials | `G:\My Drive\dev\vm-credentials.md` |
| Template IP | 192.168.56.100 (not used after clone) |
| jit-dev IP | 192.168.56.101 |
| mvps-dev IP | 192.168.56.102 |
| SSH key | `C:\Users\nicho\.ssh\id_ed25519` |
| VBoxManage | `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe` |

### Section 2: Starting a New Project (VM Setup)

Exact step-by-step for spinning up a new project VM from the template. Must include:

1. Add VirtualBox to PATH (`$env:PATH += ";C:\Program Files\Oracle\VirtualBox"`)
2. Choose a VM name and IP (e.g., `myproject-dev` / `192.168.56.103`), add row to vm-credentials.md
3. Clone the template VM:
   ```powershell
   VBoxManage clonevm "dev-template" --name "myproject-dev" --register --mode all
   ```
4. Start it headless
5. Poll for SSH on `localhost:2222` (NAT port — same as template, no static IP yet)
6. SSH in via `localhost:2222` and:
   a. Set hostname: `sudo hostnamectl set-hostname myproject-dev`
   b. Update `/etc/hosts` to replace `dev-template` with `myproject-dev`
   c. Edit `/etc/netplan/01-network.yaml` to change IP from `192.168.56.100` to the new IP
   d. `sudo netplan apply`
7. Verify SSH via new IP: `ssh -i ... dev@192.168.56.103 "echo ok"`
8. Clone the project git repo into `~/projects/`
9. Create the project PostgreSQL database (show exact commands)
10. Copy and configure `.env` file for the project (show where to get values from)
11. Add the VM to Antigravity SSH Remote targets

For step 11, explain exactly how to connect Antigravity via SSH Remote:
- Open Antigravity
- Press `Ctrl+Shift+P` → `Remote-SSH: Connect to Host...`
- Type `dev@192.168.56.103` and press Enter
- It opens a new window connected to the VM
- Open the project folder via `File → Open Folder` → `/home/dev/projects/myproject`
- Install recommended extensions when prompted

### Section 3: Daily Startup Procedure

Exact commands to start a VM and connect to it for a work session.

```powershell
# In PowerShell on Windows:
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage startvm "jit-dev" --type headless
```

Wait for the VM — explain how to tell when it's ready (poll SSH or just wait 30 seconds).

Then open Antigravity and reconnect via `Remote-SSH: Connect to Host...` → `dev@192.168.56.101`.

Note: if the SSH Remote session was previously open in Antigravity, it will attempt to reconnect automatically. If it shows a connection error, the VM just needs another 10-15 seconds to finish booting.

### Section 4: Daily Shutdown Procedure

1. Save all files in Antigravity
2. Commit and push any work-in-progress:
   ```bash
   git add -A && git commit -m "WIP: end of session" && git push
   ```
3. From Antigravity terminal or PowerShell:
   ```bash
   sudo shutdown -h now
   ```
4. Wait for VM to stop (in PowerShell):
   ```powershell
   VBoxManage showvminfo "jit-dev" | Select-String "State:"
   ```
   Repeat until output shows `powered off`. This takes about 10-15 seconds.
5. Antigravity will show a connection-lost message — this is expected. Close the remote window.

Note: It is safe to just close the VirtualBox VM window or use `VBoxManage controlvm "jit-dev" savestate` to save the VM state (like hibernate) instead of shutting down. Savestate is faster to resume but uses more disk space. Use `VBoxManage startvm "jit-dev" --type headless` to resume a saved state.

### Section 5: Backup Procedure

Backups are done by exporting the VM as an OVA snapshot. Do this:
- Before making large changes to the VM
- After successfully completing a major feature
- Before installing new software or changing system configuration

**Create a dated backup:**
```powershell
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
$date = Get-Date -Format "yyyy-MM-dd"
$backupName = "jit-dev-backup-$date"

# Shut down first if running
VBoxManage controlvm "jit-dev" acpipowerbutton 2>$null
Start-Sleep -Seconds 15

# Export
New-Item -ItemType Directory -Path "C:\Dev\vm-templates\backups" -Force
VBoxManage export "jit-dev" `
    --output "C:\Dev\vm-templates\backups\$backupName.ova" `
    --ovf20
Write-Host "Backup saved: C:\Dev\vm-templates\backups\$backupName.ova"
```

**Note disk space**: OVAs are typically 3-10 GB each. Keep only the last 2-3 backups. Delete old ones with:
```powershell
Remove-Item "C:\Dev\vm-templates\backups\jit-dev-backup-2026-01-01.ova"
```

**Alternative — VM snapshots** (faster, disk-efficient, but stored inside VirtualBox):
```powershell
VBoxManage snapshot "jit-dev" take "before-refactor-2026-02-28" --description "Before auth system refactor"
```
List snapshots: `VBoxManage snapshot "jit-dev" list`
These stay inside the VM directory and are wiped if the VM is deleted. Use OVA exports for durable backups.

### Section 6: Rollback Procedure

**From an OVA backup** (full restore — use if VM is broken beyond repair):

```powershell
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"

# 1. Power off and delete the broken VM (DATA WILL BE LOST)
VBoxManage controlvm "jit-dev" poweroff 2>$null
Start-Sleep -Seconds 5
VBoxManage unregistervm "jit-dev" --delete

# 2. Import the backup OVA
VBoxManage import "C:\Dev\vm-templates\backups\jit-dev-backup-2026-02-27.ova" `
    --vsys 0 --vmname "jit-dev"

# 3. Reconfigure networking (OVA import may reset network settings)
VBoxManage modifyvm "jit-dev" --nic1 nat
VBoxManage modifyvm "jit-dev" --natpf1 "ssh,tcp,,2222,,22"
VBoxManage modifyvm "jit-dev" --nic2 hostonly
VBoxManage modifyvm "jit-dev" --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"

# 4. Start and verify
VBoxManage startvm "jit-dev" --type headless
Start-Sleep -Seconds 30
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.101 "echo ok"
```

**From a VirtualBox snapshot** (faster — use if code change broke things):

```powershell
# List available snapshots
VBoxManage snapshot "jit-dev" list

# Restore to a specific snapshot (VM must be powered off)
VBoxManage controlvm "jit-dev" poweroff 2>$null
Start-Sleep -Seconds 5
VBoxManage snapshot "jit-dev" restore "before-refactor-2026-02-28"

# Start VM
VBoxManage startvm "jit-dev" --type headless
```

**Code-only rollback** (when only code changed, VM is fine):
```bash
# Inside the VM:
git log --oneline -10   # find the commit to return to
git stash               # stash current changes if needed
git checkout <commit>   # or: git reset --hard <commit>
```

### Section 7: Application Startup (JIT Project)

Document how to start the JIT application services inside the VM once connected via Antigravity:

```bash
# Terminal 1 — Backend
cd ~/projects/JIT-Inventory-Management/packages/backend
npm run dev
# Expected: nodemon starting, "Server running on port 5000"

# Terminal 2 — Frontend
cd ~/projects/JIT-Inventory-Management/packages/frontend
npm run dev
# Expected: Vite server at http://localhost:3000

# Access from Windows browser:
# http://192.168.56.101:3000  (frontend)
# http://192.168.56.101:5000  (backend API)
```

Note: Ports 3000 and 5000 are accessible from Windows because VirtualBox host-only networking allows it. No port forwarding configuration needed.

Also document: how to verify the database is up:
```bash
psql -U dev -d jit_development -c "SELECT current_database(), current_user;"
```

### Section 8: Troubleshooting

Include the following common problems and exact fixes:

**VM won't start:**
```powershell
VBoxManage showvminfo "jit-dev" | Select-String "State:"
# If "aborted": VBoxManage startvm "jit-dev" --type headless
# If "saved": VBoxManage startvm "jit-dev" --type headless  (resumes saved state)
```

**SSH connection refused (VM is running but SSH fails):**
```powershell
# Try NAT port instead of direct IP:
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "echo ok"
# If that works, netplan may need to be re-applied inside the VM
```

**SSH host key changed error:**
```powershell
# Remove the old key:
ssh-keygen -R 192.168.56.101
# Then reconnect
```

**PostgreSQL not running:**
```bash
sudo systemctl status postgresql
sudo systemctl start postgresql
```

**npm/node not found in SSH session:**
```bash
source ~/.nvm/nvm.sh
node --version
```

**Antigravity lost connection:**
- VM may be sleeping or shut down. Start it:
```powershell
VBoxManage startvm "jit-dev" --type headless
```
- Then in Antigravity: `Ctrl+Shift+P` → `Remote-SSH: Connect to Host...` → reconnect.

---

End of file content. After writing the file, verify it exists and has content with a quick `Get-Item` check.

---

## Notes for the Agent

- Do all three tasks in order — Task 2 must happen before Task 3 is written (the docs should reflect the correct timezone)
- When editing `VM_Template_Setup.md`, edit in place — do not create a new file
- The documentation file (`VM_Development_Guide.md`) is a new file in a new directory — create both
- Do not modify any git repositories during this task
- Do not start any development servers
- After completing all tasks, report: which files were changed, any errors encountered, and whether the OVA was successfully re-exported
