# VirtualBox Dev Template

A reusable Ubuntu 24.04 LTS virtual machine template for local development environments.

## What This Is

A pre-built VirtualBox VM template configured with:
- Ubuntu 24.04.4 LTS Server
- Node.js 22 LTS (via nvm)
- PostgreSQL 17 (PGDG)
- Python 3.12
- SSH server (key + password auth)
- Passwordless sudo for the `dev` user
- VirtualBox Guest Additions (host observability via guestproperty, time sync)

Each project gets its own VM cloned from this template. VMs are isolated from each other and from the Windows host. Development tools (editors, extensions) live on the Windows side and connect to the VM via SSH Remote.

## Repository Contents

- `plans/VM_Template_Setup.md` — Step-by-step instructions for building the template VM from scratch
- `plans/VM_Postsetup_Tasks.md` — Post-build checklist: credential audit, timezone, documentation
- `docs/VM_Development_Guide.md` — Day-to-day usage: creating project VMs, daily startup/shutdown, backups, rollback

## OVA File

The exported template OVA is stored at `C:\Dev\vm-templates\dev-template.ova` (~2.7 GB). It is not tracked in git due to size.

## Template Details

| Property     | Value                           |
|--------------|---------------------------------|
| VM Name      | dev-template                    |
| OS           | Ubuntu 24.04.4 LTS Server       |
| RAM          | 4 GB                            |
| Disk         | 40 GB (dynamically allocated)   |
| Network      | NAT + Host-Only (192.168.56.100)|
| Node.js      | 22 LTS                          |
| PostgreSQL   | 17                              |
| Python       | 3.12                            |
| Guest Additions | 7.2.6 (matches VirtualBox host)  |
| Built        | 2026-03-06                      |

## Cloning a New Project VM

See `docs/VM_Development_Guide.md` for full instructions. Quick reference:

```powershell
VBoxManage clonevm "dev-template" --name "myproject-dev" --register --mode all
VBoxManage startvm "myproject-dev" --type headless
```

Then SSH in and configure the hostname and static IP for the new project.
