# Plan: Build Ubuntu 24.04 VirtualBox Dev Template

## Purpose

Create a reusable VirtualBox VM template that becomes the base for all project development environments. Each project gets its own clone of this template. The template includes: SSH access, dev user with passwordless sudo, Node.js 22 (via nvm), PostgreSQL 17, Python 3, C++ build tools, and a documented credential set stored in Google Drive.

The entire setup is CLI-driven. No GUI interaction required.

## Architecture

```
Windows 11 host (Antigravity runs here)
  └── VirtualBox VM "dev-template" → exported as dev-template.ova
        ├── Ubuntu 24.04 Server (headless, no desktop)
        ├── dev user (passwordless sudo)
        ├── SSH server (key + password auth)
        ├── Node.js 22 via nvm
        ├── PostgreSQL 17
        ├── Python 3.12 + pip + venv
        └── C++ build tools (gcc, clang, cmake)

Networking:
  Adapter 1: NAT with port forwarding 2222→22  (internet + initial SSH access)
  Adapter 2: Host-Only 192.168.56.100/24        (stable LAN IP for day-to-day SSH)
```

---

## Credential Plan — Do This First

Before creating the VM, the agent must:

1. Generate three secure passwords (16+ characters, mix of letters/numbers):
   - `DEV_PASSWORD` — Linux dev user login password
   - `PG_SUPERUSER_PASSWORD` — PostgreSQL postgres superuser
   - `PG_DEV_PASSWORD` — PostgreSQL dev role (used by apps)

2. Write them to `G:\My Drive\dev\vm-credentials.md` using this exact format:

```markdown
# VM Credentials
Created: <date>

## All Dev VMs (template + project clones)

### Linux User
- Username: dev
- Password: <DEV_PASSWORD>
- Sudo: passwordless (no password required for sudo)

### SSH Access from Windows
- Key auth: ssh -i C:\Users\nicho\.ssh\id_ed25519 dev@<VM-IP>
- Password auth also works: ssh dev@<VM-IP>
- Windows public key authorized: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIK1YvSD8psZNfcKP2P9Y5A2wIkYRmgQ4ZeNhihEXl67W

### PostgreSQL
- postgres superuser password: <PG_SUPERUSER_PASSWORD>
- dev role password: <PG_DEV_PASSWORD>
- Connect from inside VM: psql -U dev -d <dbname>

## Project VMs

| VM Name   | IP Address     | Purpose      | Created    |
|-----------|----------------|--------------|------------|
| jit-dev   | 192.168.56.101 | JIT project  |            |
| mvps-dev  | 192.168.56.102 | MVPS project |            |
```

3. Also append to `G:\My Drive\dev\secrets.env`:
```
# VM credentials
VM_DEV_PASSWORD=<DEV_PASSWORD>
VM_POSTGRES_PASSWORD=<PG_SUPERUSER_PASSWORD>
VM_POSTGRES_DEV_PASSWORD=<PG_DEV_PASSWORD>
```

Do not proceed past this point until credentials are written to Google Drive.

---

## Part 1 — Prerequisites

**Verify VirtualBox is installed and add to PATH:**
```powershell
$env:PATH += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage --version
```
Expected: `7.x.x`. If command not found, VirtualBox is not installed or is in a non-default location. Check `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe` exists.

**Download Ubuntu 24.04 LTS Server ISO:**
```powershell
$isoPath = "$env:USERPROFILE\Downloads\ubuntu-24.04.4-live-server-amd64.iso"
if (-not (Test-Path $isoPath)) {
    Write-Host "Downloading Ubuntu 24.04 Server ISO (~2.6 GB)..."
    Invoke-WebRequest `
        -Uri "https://releases.ubuntu.com/24.04/ubuntu-24.04.4-live-server-amd64.iso" `
        -OutFile $isoPath `
        -UseBasicParsing
    Write-Host "Download complete."
} else {
    Write-Host "ISO already present: $isoPath"
}
```

**Verify the VirtualBox host-only network exists:**
```powershell
VBoxManage list hostonlyifs
```
Look for an interface with `IPAddress: 192.168.56.1`. If none exists:
```powershell
VBoxManage hostonlyif create
VBoxManage hostonlyif ipconfig "VirtualBox Host-Only Ethernet Adapter" `
    --ip 192.168.56.1 --netmask 255.255.255.0
VBoxManage dhcpserver modify --ifname "VirtualBox Host-Only Ethernet Adapter" --disable
```
The DHCP server on the host-only network must be disabled — we use static IPs.

---

## Part 2 — Create the VM

```powershell
$vmName  = "dev-template"
$vmPath  = "$env:USERPROFILE\VirtualBox VMs"
$isoPath = "$env:USERPROFILE\Downloads\ubuntu-24.04.4-live-server-amd64.iso"
$vdiPath = "$vmPath\$vmName\$vmName.vdi"

# Create and register the VM
VBoxManage createvm --name $vmName --ostype Ubuntu_64 --register --basefolder "$vmPath"

# Configure hardware
VBoxManage modifyvm $vmName `
    --memory 4096 `
    --cpus 2 `
    --vram 16 `
    --graphicscontroller vmsvga `
    --audio none `
    --usb off `
    --clipboard disabled

# Configure networking
# Adapter 1: NAT with SSH port forwarding (host:2222 → guest:22)
VBoxManage modifyvm $vmName --nic1 nat
VBoxManage modifyvm $vmName --natpf1 "ssh,tcp,,2222,,22"

# Adapter 2: Host-only (for stable IP after first boot)
VBoxManage modifyvm $vmName --nic2 hostonly
VBoxManage modifyvm $vmName --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"

# Create and attach the virtual disk
VBoxManage createhd --filename "$vdiPath" --size 40960 --format VDI

VBoxManage storagectl $vmName --name "SATA" --add sata --controller IntelAhci --portcount 2
VBoxManage storageattach $vmName `
    --storagectl "SATA" --port 0 --device 0 --type hdd --medium "$vdiPath"

# Attach the ISO for installation
VBoxManage storagectl $vmName --name "IDE" --add ide
VBoxManage storageattach $vmName `
    --storagectl "IDE" --port 1 --device 0 --type dvddrive --medium "$isoPath"

VBoxManage modifyvm $vmName --boot1 dvd --boot2 disk --boot3 none --boot4 none
```

---

## Part 3 — Ubuntu Installation (GUI)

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

## Part 4 — Authorize the Windows SSH Key

All subsequent steps use the Windows SSH key (`C:\Users\nicho\.ssh\id_ed25519`). First add it via password-based SSH.

```powershell
# Copy the public key into authorized_keys using ssh-copy-id equivalent
$pubKey = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIK1YvSD8psZNfcKP2P9Y5A2wIkYRmgQ4ZeNhihEXl67W"
ssh -p 2222 -o "StrictHostKeyChecking=no" dev@localhost `
    "mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo '$pubKey' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```
Enter `<DEV_PASSWORD>` when prompted.

**Verify key auth works (should not prompt for password):**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "echo 'Key auth works'"
```
Expected output: `Key auth works`

From here, all SSH commands use:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "<command>"
```

---

## Part 5 — Configure Static IP on Host-Only Adapter

> **Important:** Passwordless sudo is configured in Part 6, but the commands in this
> section need sudo. Until Part 6 runs, prefix every `sudo` command with
> `echo "<DEV_PASSWORD>" | sudo -S` instead. The commands below already do this.

SSH into the VM and find the adapter names:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "ip link show"
```

The output will list adapters. Identify:
- The NAT adapter: has a DHCP IP in the 10.x.x.x range (run `ip addr show` to see IPs)
- The host-only adapter: has no IP assigned yet

Typical names are `enp0s3` (NAT) and `enp0s8` (host-only). Confirm with:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "ip addr show"
```

Write the Netplan config (replace `enp0s3`/`enp0s8` with actual names if different):
```powershell
$netplanConfig = @"
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: no
      addresses:
        - 192.168.56.100/24
"@

ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost @"
echo "<DEV_PASSWORD>" | sudo -S tee /etc/netplan/01-network.yaml > /dev/null << 'EOF'
$netplanConfig
EOF
echo "<DEV_PASSWORD>" | sudo -S chmod 600 /etc/netplan/01-network.yaml
echo "<DEV_PASSWORD>" | sudo -S netplan apply
"@
```

**Verify the static IP is up:**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 dev@localhost "ip addr show enp0s8 | grep 'inet '"
```
Expected: `inet 192.168.56.100/24`

**Test SSH via the host-only IP (this is the normal connection going forward):**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 "echo 'Host-only IP works'"
```
Expected: `Host-only IP works`

From here, all remaining SSH commands use `dev@192.168.56.100` (no `-p 2222`).

---

## Part 6 — Passwordless Sudo

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "echo 'dev ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/dev && sudo chmod 440 /etc/sudoers.d/dev"
```

Verify:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 "sudo whoami"
```
Expected: `root` with no password prompt.

---

## Part 7 — System Update and Core Tools

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 @"
sudo apt-get update && sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y

sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
    git \
    curl \
    wget \
    unzip \
    jq \
    htop \
    tree \
    tmux \
    build-essential \
    cmake \
    ninja-build \
    clang \
    lldb \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    ca-certificates
"@
```

---

## Part 8 — Install Node.js 22 via nvm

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

Verify:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "source ~/.nvm/nvm.sh && node --version && npm --version"
```
Expected: `v22.x.x` and `10.x.x`

---

## Part 9 — Install PostgreSQL 17

Ubuntu 24.04 ships PostgreSQL 16 in its default repos. PostgreSQL 17 requires the official PGDG repository.

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 @"
# Add the PostgreSQL apt repository
sudo apt-get install -y curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
    --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc
sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] \
    https://apt.postgresql.org/pub/repos/apt \$(lsb_release -cs)-pgdg main" \
    > /etc/apt/sources.list.d/pgdg.list'
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y postgresql-17 postgresql-client-17

# Start and enable PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql
"@
```

Verify PostgreSQL is running:
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo systemctl is-active postgresql"
```
Expected: `active`

**Set postgres superuser password:**
```powershell
$pgSuperPassword = "<PG_SUPERUSER_PASSWORD>"  # Replace with value from vm-credentials.md

ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo -u postgres psql -c `"ALTER USER postgres PASSWORD '$pgSuperPassword';`""
```

**Create the dev role:**
```powershell
$pgDevPassword = "<PG_DEV_PASSWORD>"  # Replace with value from vm-credentials.md

ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo -u postgres psql -c `"CREATE ROLE dev WITH LOGIN CREATEDB PASSWORD '$pgDevPassword';`""
```

**Verify both roles exist:**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo -u postgres psql -c '\du'"
```
Expected: table showing both `postgres` and `dev` roles.

**Test dev role can connect:**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "PGPASSWORD='<PG_DEV_PASSWORD>' psql -U dev -d postgres -c 'SELECT current_user;'"
```
Expected: `dev`

---

## Part 10 — Configure .bashrc

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 @"
cat >> ~/.bashrc << 'BASHRC'

# nvm
export NVM_DIR="\$HOME/.nvm"
[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"
[ -s "\$NVM_DIR/bash_completion" ] && \. "\$NVM_DIR/bash_completion"

# Aliases
alias ll='ls -alF'
alias la='ls -A'
alias gs='git status'
alias gd='git diff'
alias gp='git pull'
alias gb='git branch'
alias pg='sudo -u postgres psql'
alias psdev='PGPASSWORD=\$PG_DEV_PASSWORD psql -U dev'

# Git branch in prompt
parse_git_branch() {
  git branch 2>/dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1='\u@\h:\w\$(parse_git_branch)\$ '
BASHRC
"@
```

---

## Part 11 — Set Timezone

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 `
    "sudo timedatectl set-timezone America/Chicago && timedatectl"
```
Adjust `America/Chicago` to the correct timezone if different.

---

## Part 12 — Final Verification

Run all checks and confirm each passes:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 @"
echo '=== System ===' && uname -a
echo '=== User ===' && whoami
echo '=== Sudo ===' && sudo whoami
echo '=== Network ===' && ip addr show enp0s8 | grep 'inet '
echo '=== Node ===' && source ~/.nvm/nvm.sh && node --version && npm --version
echo '=== Python ===' && python3 --version
echo '=== PostgreSQL ===' && sudo systemctl is-active postgresql
echo '=== PG Version ===' && sudo -u postgres psql -c 'SELECT version();' | head -3
echo '=== PG Roles ===' && sudo -u postgres psql -c '\du' | grep -E 'postgres|dev'
echo '=== GCC ===' && gcc --version | head -1
echo '=== Clang ===' && clang --version | head -1
echo '=== CMake ===' && cmake --version | head -1
echo '=== Git ===' && git --version
echo '=== All checks done ==='
"@
```

Expected results:
- `sudo whoami` → `root` (no password prompt)
- `inet 192.168.56.100/24` visible
- `node --version` → `v22.x.x`
- `postgresql` → `active`
- PG version contains `PostgreSQL 17`
- Both `postgres` and `dev` roles listed
- All build tools show version numbers

If any check fails, fix it before proceeding.

---

## Part 13 — Shut Down and Export as OVA

**Shut down the VM cleanly:**
```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" dev@192.168.56.100 "sudo shutdown -h now"
```

**Wait for the VM to reach powered-off state:**
```powershell
$vmStopped = $false
$attempts = 0
while (-not $vmStopped -and $attempts -lt 30) {
    Start-Sleep -Seconds 5
    $attempts++
    $state = VBoxManage showvminfo "dev-template" | Select-String "State:"
    if ($state -match "powered off") {
        $vmStopped = $true
        Write-Host "VM is powered off."
    }
}
if (-not $vmStopped) {
    Write-Host "VM did not stop cleanly. Force stop:"
    VBoxManage controlvm "dev-template" poweroff
    Start-Sleep -Seconds 5
}
```

**Eject the ISO:**
```powershell
VBoxManage storageattach "dev-template" `
    --storagectl "IDE" --port 1 --device 0 --type dvddrive --medium emptydrive
```

**Export as OVA:**
```powershell
New-Item -ItemType Directory -Path "C:\Dev\vm-templates" -Force
VBoxManage export "dev-template" `
    --output "C:\Dev\vm-templates\dev-template.ova" `
    --ovf20
Write-Host "Template exported to: C:\Dev\vm-templates\dev-template.ova"
```

---

## Part 14 — Update Google Drive Credentials File

Add the following to `G:\My Drive\dev\vm-credentials.md` (append to what was written earlier):

```
## Template Details
- VM name: dev-template
- OVA location: C:\Dev\vm-templates\dev-template.ova
- Template IP: 192.168.56.100 (only used during build; project VMs use .101, .102, etc.)
- OS: Ubuntu 24.04.4 LTS Server
- Node.js: 22 LTS (via nvm)
- PostgreSQL: 17
- Date built: <today's date>

## How to clone a project VM
  VBoxManage clonevm "dev-template" --name "jit-dev" --register --mode all
  VBoxManage startvm "jit-dev" --type headless
  Then SSH in and change hostname + IP (see project VM setup plan)
```

---

## Part 15 — How to Create a Project VM from This Template

Once the OVA exists, cloning a new project VM takes one command:

```powershell
# Clone from the live template VM (faster than importing OVA)
$projectName = "jit-dev"
VBoxManage clonevm "dev-template" --name $projectName --register --mode all
VBoxManage startvm $projectName --type headless
Write-Host "VM $projectName starting. SSH available in ~30 seconds at localhost:2222"
Write-Host "(The clone inherits the NAT port forwarding until you set the static IP)"
```

After cloning, SSH in via `localhost:2222` (NAT forwarding from template) and:
1. Change hostname: `sudo hostnamectl set-hostname jit-dev`
2. Change static IP in `/etc/netplan/01-network.yaml` from `192.168.56.100` to `192.168.56.101`
3. Run `sudo netplan apply`
4. From that point, SSH via `192.168.56.101`

Full project VM personalization is covered in a separate plan.

---

## Summary

| Item | Value |
|---|---|
| Install method | GUI (VBoxManage unattended install incompatible with 24.04) |
| Template VM name | dev-template |
| Template IP | 192.168.56.100 |
| OVA location | C:\Dev\vm-templates\dev-template.ova |
| Project VM IPs | .101, .102, .103... |
| SSH key (Windows) | C:\Users\nicho\.ssh\id_ed25519 |
| Credentials | G:\My Drive\dev\vm-credentials.md |
| Node.js | 22 LTS (nvm) |
| PostgreSQL | 17 (PGDG repo) |
| Python | 3.12 (Ubuntu default) |
