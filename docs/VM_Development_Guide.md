# VM Development Guide

## Section 1: Overview

The architecture consists of a Windows 11 host running VirtualBox, and Ubuntu 24.04.4 LTS Server VMs. We connect to the VMs via SSH Remote in Google Antigravity. One VM is allocated per project. Each VM has PostgreSQL 17 installed inside it. The Windows host connects to the VMs via a host-only network (192.168.56.x). A NAT adapter provides the VM with internet access.

| Item | Value |
|---|---|
| Template OVA | `C:\Dev\vm-templates\dev-template.ova` |
| Credentials | `G:\My Drive\dev\vm-credentials.md` |
| Template IP | 192.168.56.100 (not used after clone) |
| jit-dev IP | 192.168.56.101 |
| mvps-dev IP | 192.168.56.102 |
| SSH key | `C:\Users\nicho\.ssh\id_ed25519` |
| VBoxManage | `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe` |

## Section 2: Starting a New Project (VM Setup)

Follow these steps to spin up a new project VM from the dev-template:

1. Add VirtualBox to your system PATH:
   ```powershell
   $env:PATH += ";C:\Program Files\Oracle\VirtualBox"
   ```
2. Choose a VM name and IP (e.g., `myproject-dev` / `192.168.56.103`), and document this addition by adding a row to `vm-credentials.md`.
3. Clone the template VM:
   ```powershell
   VBoxManage clonevm "dev-template" --name "myproject-dev" --register --mode all
   ```
4. Start the VM headlessly:
   ```powershell
   VBoxManage startvm "myproject-dev" --type headless
   ```
5. Poll for SSH access on `localhost:2222`. This is the NAT port, which is identical to the template since a static IP isn't assigned yet.
6. SSH into the VM via `localhost:2222`:
   ```powershell
   ssh -p 2222 -i C:\Users\nicho\.ssh\id_ed25519 dev@localhost
   ```
   a. Set the hostname:
   ```bash
   sudo hostnamectl set-hostname myproject-dev
   ```
   b. Update `/etc/hosts`:
   Edit `/etc/hosts` to replace `dev-template` with `myproject-dev`.
   ```bash
   sudo nano /etc/hosts
   ```
   c. Edit the Netplan configuration:
   Edit `/etc/netplan/01-network.yaml` to change the IP address from `192.168.56.100` to the new IP (`192.168.56.103`).
   ```bash
   sudo nano /etc/netplan/01-network.yaml
   ```
   d. Apply the Netplan configuration:
   ```bash
   sudo netplan apply
   ```
7. Verify SSH access via the new static IP address:
   ```powershell
   ssh -i C:\Users\nicho\.ssh\id_ed25519 dev@192.168.56.103 "echo ok"
   ```
8. Clone the project git repository into `~/projects/`:
   ```bash
   cd ~/projects
   git clone <repo_url>
   ```
9. Create the project PostgreSQL database:
   ```bash
   sudo -u postgres psql -c "CREATE DATABASE myproject_development OWNER dev;"
   ```
10. Copy and configure the `.env` file for the project, referencing `G:\My Drive\dev\secrets.env` for shared values like API keys.
11. Add the VM to Antigravity SSH Remote targets:
    - Open Antigravity
    - Press `Ctrl+Shift+P` → type `Remote-SSH: Connect to Host...` and select it
    - Type `dev@192.168.56.103` and press Enter
    - It opens a new window connected to the VM
    - Open the project folder via `File → Open Folder` → `/home/dev/projects/myproject`
    - Install recommended extensions when prompted

## Section 3: Daily Startup Procedure

Run these exact commands to start a VM and connect to it for a work session:

```powershell
# In PowerShell on Windows:
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage startvm "jit-dev" --type headless
```

Wait approximately 30 seconds for the VM to start up and allow SSH connections. You can also continually poll SSH if preferred.

Then open Antigravity and reconnect via `Remote-SSH: Connect to Host...` → `dev@192.168.56.101`.

Note: If the SSH Remote session was previously open in Antigravity, it will attempt to reconnect automatically. If it shows a connection error, the VM just needs another 10-15 seconds to finish booting.

## Section 4: Daily Shutdown Procedure

1. Save all open files in Antigravity.
2. Commit and push any work-in-progress:
   ```bash
   git add -A && git commit -m "WIP: end of session" && git push
   ```
3. From the Antigravity terminal or PowerShell, initiate shutdown:
   ```bash
   sudo shutdown -h now
   ```
4. Wait for the VM to fully stop (in PowerShell):
   ```powershell
   VBoxManage showvminfo "jit-dev" | Select-String "State:"
   ```
   Repeat until output shows `powered off`. This takes about 10-15 seconds.
5. Antigravity will show a connection-lost message — this is expected. Close the remote window.

Note: It is safe to just close the VirtualBox VM window or use `VBoxManage controlvm "jit-dev" savestate` to save the VM state (like hibernate) instead of shutting down. Savestate is faster to resume but uses more disk space. Use `VBoxManage startvm "jit-dev" --type headless` to resume a saved state.

## Section 5: Backup Procedure

Backups are done by exporting the VM as an OVA snapshot. Complete this procedure:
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

**Note disk space:** OVAs are typically 3-10 GB each. Keep only the last 2-3 backups. Delete old ones with:
```powershell
Remove-Item "C:\Dev\vm-templates\backups\jit-dev-backup-2026-01-01.ova"
```

**Alternative — VM snapshots** (faster, disk-efficient, but stored inside VirtualBox):
```powershell
VBoxManage snapshot "jit-dev" take "before-refactor-2026-02-28" --description "Before auth system refactor"
```
List snapshots: `VBoxManage snapshot "jit-dev" list`
These stay inside the VM directory and are wiped if the VM is deleted. Use OVA exports for durable backups.

## Section 6: Rollback Procedure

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

## Section 7: Application Startup (JIT Project)

To start the JIT application services inside the VM once connected via Antigravity:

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

Also, to verify the database is up:
```bash
psql -U dev -d jit_development -c "SELECT current_database(), current_user;"
```

## Section 8: Troubleshooting

Common problems and exact fixes:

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
