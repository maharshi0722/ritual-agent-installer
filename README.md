# Ritual Agent Installer

A simple, polished one-command installer for Ritual sovereign agents on Ubuntu/WSL.

## Quick Start

```bash
git clone https://github.com/maharshi0722/ritual-agent-installer.git
cd ritual-agent-installer
bash menu.sh
```

Or with curl:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/maharshi0722/ritual-agent-installer/main/menu.sh)
```

## What It Does

- ✅ Checks Ubuntu/WSL environment
- ✅ Installs dependencies (Git, Python, build-essential, curl)
- ✅ Sets up Foundry and uv
- ✅ Clones the official Ritual repo
- ✅ Creates and configures a Python virtual environment
- ✅ Manages environment variables securely
- ✅ Deploys sovereign agents with one click
- ✅ Handles updates and uninstallation

## Menu Options

1. **Install Everything** - Full setup from scratch
2. **Configure Environment** - Edit wallet and API keys
3. **Deploy Sovereign Agent** - Run the deployed agent
4. **Update Official Ritual Repo** - Pull latest changes
5. **Check Wallet Balance** - Verify wallet setup
6. **View Logs** - Show latest deployment logs
7. **Uninstall** - Remove everything (optional)
8. **Exit** - Close installer

## Requirements

- Ubuntu 20.04+ or WSL2
- 2GB+ free disk space
- Internet connection

## License

MIT
