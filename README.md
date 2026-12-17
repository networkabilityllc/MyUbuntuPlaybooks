# My Ubuntu Ansible Playbooks

This repository contains my highly opinionated and personalized Ansible playbooks for provisioning Ubuntu and Debian-based virtual machines, containers, and Raspberry Pi systems.

These playbooks automate DNS configuration, Docker installation, shell customization, CLI tool installation, and general system hardening that I commonly apply to new systems.

> **WARNING:** These playbooks are designed for my personal workflows and lab environments. Review every task before running them on any system you care about.

## Templates:
 - bashrc-additions.j2 contains the managed shell configuration inserted into the `.bashrc` files for existing users, root, and 
 /etc/skel.
- inputrc.j2 customizes GNU Readline behavior for interactive shells. It enables case-insensitive and more verbose tab completion, includes hidden files in completion, adds colored completion hints and file-type indicators, preserves cursor position when navigating command history, increases the history buffer to 10,000 entries, and maps common terminal keys for history searching, word-by-word movement, beginning/end-of-line navigation, and character deletion.

## Playbooks

### configure_dns.yml

Configures local DNS resolution using Stubby and DNS-over-TLS.

Features:

- Disables systemd-resolved
- Installs and configures Stubby
- Replaces /etc/resolv.conf
- Configures Cloudflare and Quad9 DNS-over-TLS upstream resolvers

### docker_install.yml

Installs and configures Docker.

Features:

- Removes legacy Docker packages
- Installs Docker Engine
- Installs Docker Compose plugin
- Enables Docker at boot
- Starts Docker services

### update_new.yml

Performs post-provisioning customization and quality-of-life improvements.

Note: The latest revision completely refactors update_new.yml to move large inline configuration blocks into Jinja2 templates and simplify provisioning logic for reliable, error-free execution across virtual machines and containers.

Features:

- Ensures cloud-init startup ordering is respected
- Installs commonly used administration tools
- Installs Fastfetch from distro repositories when available
- Falls back to GitHub releases when Fastfetch is unavailable in repositories
- Configures needrestart for automatic service restarts
- Deploys customized .screenrc and .inputrc files
- Configures shell aliases and fzf integration
- Displays Fastfetch at login
- Configures journald retention limits
- Disables cloud-init after provisioning

Supported architectures:

- amd64 / x86_64
- arm64 / aarch64

Tested on:

- Ubuntu 22.04 LTS
- Ubuntu 24.04 LTS
- Debian 13 (Trixie)
- Raspberry Pi OS (Debian-based)

### install_bash_hist.yml

Builds and installs [bash-hist](https://github.com/networkabilityllc/bash-hist), a full-screen, searchable Bash history browser on Ctrl+R backed by a SQLite database.

Features:

- Installs build dependencies (build-essential, git, curl, acl)
- Clones or updates the bash-hist repository in /opt/bash-hist/src
- Installs a current stable Rust toolchain with rustup in /opt/bash-hist (not added to any user's PATH)
- Builds and installs /usr/local/bin/bash-hist, rebuilding only when the source changes
- Adds a managed bash-hist block to .bashrc for existing users, root, and /etc/skel, which sets HISTTIMEFORMAT and replaces fzf's Ctrl+R with bash-hist
- Imports each user's existing ~/.bash_history once

Run update_new.yml first on new systems, so the bash-hist block comes after the fzf block and its Ctrl+R binding wins.

Variables:

- bash_hist_version: branch or tag to build (default main)
- bash_hist_force_build: rebuild even when the source is unchanged (default false)
- bash_hist_import: import existing history (default true)

## Usage

### Install Ansible
```
sudo apt update
sudo apt install -y ansible git
```

### Clone Repository
```
sudo mkdir -p /ansible_scripts
sudo chown -R $USER:$USER /ansible_scripts
cd /ansible_scripts
git clone https://github.com/networkabilityllc/MyUbuntuPlaybooks.git
```

### Run update_new.yml
```
cd /ansible_scripts/MyUbuntuPlaybooks
ansible-playbook -i inventory update_new.yml --become
```

### Run configure_dns.yml
```
ansible-playbook -i inventory configure_dns.yml --become
```

### Run docker_install.yml
```
ansible-playbook -i inventory docker_install.yml --become
```

### Run install_portainer.yml

Installs Portainer Community Edition.
```
ansible-playbook -i inventory install_portainer.yml --become
```

### Run install_bash_hist.yml

Builds and installs bash-hist. Open a new shell afterwards.
```
ansible-playbook -i inventory install_bash_hist.yml --become
```

Force a rebuild:
```
ansible-playbook -i inventory install_bash_hist.yml --become -e bash_hist_force_build=true
```

## License

This project is licensed under the MIT License. See the LICENSE file for details.