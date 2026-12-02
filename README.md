# Setup a new MacOS machine

## Initial setup

```bash
chmod +x setup.sh
./setup.sh
```

### What is this script doing?

- Installing **Xcode Command Line Tools** `xcode-select --install`
- Installing **Homebrew** `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
- Installing **Ansible** `brew install ansible`

## Tools installation

- `ansible-playbook base.yml` — Configures macOS settings and installs everyday applications.
- `ansible-playbook apps.yml` — Installs specific applications.
- `ansible-playbook devtools.yml` — Sets up the development environment, installs developer tools, and symlinks dotfiles using GNU Stow.
