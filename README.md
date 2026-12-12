category: Users, Groups & Auth
script number: CFG-0402.001

# CFG-0402.001: polkit-rules

## Project Summary
Deploys a scoped polkit status rule and audits /etc/polkit-1/rules.d for broad Result.YES grants. Distributed as a named Git submodule (`submodules/CFG-0402.001-polkit-rules`) within [`Kdacones94/Debian-Systemd-Example-Services`](https://github.com/Kdacones94/Debian-Systemd-Example-Services.git) for Debian 13 (Trixie).

## Package Dependencies
Required Debian packages for this submodule and runtime service:

| Package | Role & Purpose |
| :--- | :--- |
| `polkitd` | Required runtime/tooling package for `CFG-0402.001` |
| `gawk` | Required runtime/tooling package for `CFG-0402.001` |
| `coreutils` | Required runtime/tooling package for `CFG-0402.001` |
| `grep` | Required runtime/tooling package for `CFG-0402.001` |
| `systemd` | Required runtime/tooling package for `CFG-0402.001` |

## Directory Structure
```text
submodules/CFG-0402.001-polkit-rules/
├── bin/
│   └── CFG-0402.001-polkit-rules.sh          # Main idempotent administration script
├── systemd/
│   ├── CFG-0402.001-polkit-rules.service     # Hardened oneshot systemd service unit
│   └── CFG-0402.001-polkit-rules.timer       # Recurring systemd timer unit
├── metadata/
│   ├── manifest.json             # Submodule metadata and dependencies
│   └── MANIFEST.sha256           # SHA-256 checksums of repository files
├── .env.example                  # Default environment variable template
├── .gitignore                    # Git ignore patterns
├── CHANGELOG.md                  # Release changelog
├── LICENSE                       # MIT License
└── README.md                     # Submodule documentation
```

## File Descriptions & Target Locations
| Repository File | Installed Path on Debian | Purpose |
| :--- | :--- | :--- |
| `bin/CFG-0402.001-polkit-rules.sh` | `/usr/local/sbin/CFG-0402.001-polkit-rules.sh` | Idempotent Bash script (`0750`). |
| `systemd/CFG-0402.001-polkit-rules.service` | `/etc/systemd/system/CFG-0402.001-polkit-rules.service` | Hardened `oneshot` service (`0644`). |
| `systemd/CFG-0402.001-polkit-rules.timer` | `/etc/systemd/system/CFG-0402.001-polkit-rules.timer` | Recurring `systemd` timer (`daily`, `0644`). |
| `.env.example` | `/etc/default/CFG-0402.001-polkit-rules` | Configuration overrides (`0640`). |

## Setup Instructions
```bash
git submodule add https://github.com/Kdacones94/CFG-0402.001-polkit-rules.git submodules/CFG-0402.001-polkit-rules
sudo install -m 0750 bin/CFG-0402.001-polkit-rules.sh /usr/local/sbin/
sudo install -m 0640 .env.example /etc/default/CFG-0402.001-polkit-rules
sudo install -m 0644 systemd/CFG-0402.001-polkit-rules.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now CFG-0402.001-polkit-rules.timer
```
