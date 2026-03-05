
# Ansible Infrastructure Automation

This directory contains a comprehensive Ansible setup for automating development environment provisioning, configuration management, and infrastructure deployment across multiple platforms and machine types.

## Directory Structure

```
ansible/
├── Readme.md                          # This documentation
├── inventory.yml                      # Host inventory definitions
├── secrets.yml                        # Encrypted variables (use ansible-vault)
├── playbook.yaml                      # Legacy main playbook
├── onboard-dev.yml                    # Developer machine onboarding
├── pi-onboard.yml                     # Raspberry Pi setup
├── chromium-dev-wave-linux.yml        # Chromium development environment
├── docker-chromium.yml                # Chromium Docker setup
├── vidivault-node.yml                 # Video vault server setup
├── new-proxmox-container.yml          # Proxmox LXC provisioning
├── an-scripts/                        # Automation scripts
├── config/                            # Configuration files
├── roles/                             # Custom Ansible roles
└── tasks/                             # Reusable task modules
```

## Available Roles

### Core Infrastructure Roles

| Role | Description | Use Case | Platforms |
|------|-------------|----------|-----------|
| `ansible-role-docker` | Docker installation and configuration | Container workloads, development | Linux |
| `ansible-role-nvm` | Node Version Manager setup | JavaScript development | Linux/macOS |
| `ssh_setup` | SSH key deployment and Git access | Repository cloning, secure access | All |
| `sudo_nopasswd` | Passwordless sudo configuration | Automation, CI/CD | Linux |

### Development Environment Roles

| Role | Description | Use Case | Platforms |
|------|-------------|----------|-----------|
| `dotfiles` | Cross-platform dotfiles deployment | Shell configuration, tools | Linux/macOS |
| `devmate` | Development repository management | Project setup, workspace | All |
| `chromium-linux` | Chromium source build environment | Browser development | Linux |
| `xtrace_setup` | xTrace development containers | Code instrumentation | Linux |

### Remote Access Roles

| Role | Description | Use Case | Platforms |
|------|-------------|----------|-----------|
| `linux-remoting` | VNC/noVNC remote desktop setup | Remote development, GUI access | Linux |
| `xrdp` | RDP remote desktop with XFCE4 | Windows-compatible remote desktop | Linux |

## Inventory Groups

### Production Groups
- **`homedevs`**: Home development machines
- **`beast_containers`**: High-performance container hosts
- **`pmox`**: Proxmox virtualization hosts

### Development Groups
- **`crdevs`**: Chromium development machines
- **`beastdevs`**: Development containers
- **`hyd_desktops`**: Hyderabad office desktops
- **`pis`**: Raspberry Pi devices

## Quick Start

### Prerequisites
```bash
# Install Ansible
pip install ansible

# Install required collections
ansible-galaxy collection install community.docker
ansible-galaxy collection install community.general

# Set up vault password (if using encrypted secrets)
echo "your_vault_password" > ~/.passKey
chmod 600 ~/.passKey
```

### Basic Commands

```bash
# Navigate to ansible directory
cd /Users/rohanraja/.dotfiles/ansible

# Test connectivity
ansible homedevs -m ping -i inventory.yml

# Run developer onboarding
ansible-playbook -i inventory.yml onboard-dev.yml

# Set up Raspberry Pi
ansible-playbook -i inventory.yml pi-onboard.yml

ansible-playbook -i inventory.yml firefox-node.yml

# Deploy Chromium development environment
ansible-playbook -i inventory.yml chromium-dev-wave-linux.yml

# Create new Proxmox container
ansible-playbook -i inventory.yml new-proxmox-container.yml --vault-password-file ~/.passKey
```

### VS Code Integration

Available as VS Code tasks (Ctrl+Shift+P → "Tasks: Run Task"):

- `Ansible Ping Home Devices`
- `Ansible.Onboard.Devs`
- `Ansible.Onboard.Devs.AskPass`
- `Ansible.Onboard.Devs.AskBecomePass`
- `Ansible.Onboard.Devs.DebugTag`
- `Ansible.Pi.Onboard`
- `Ansible.Chromium.Linux.WaveDevs`
- `Ansible.Chromium.Linux.WaveDevs.Debug`
- `Ansible.Proxmox.LXCContainer.New`

## Playbook Details

### onboard-dev.yml
**Purpose**: Complete developer machine setup
**Target**: `homedevs` group
**Features**:
- SSH key deployment
- Docker installation
- Node.js development environment
- Dotfiles configuration
- Remote desktop access
- Development tools

### pi-onboard.yml
**Purpose**: Raspberry Pi configuration
**Target**: `pis` group
**Features**:
- Docker for ARM
- Node.js development
- SSH access
- Basic development tools

### chromium-dev-wave-linux.yml
**Purpose**: Chromium browser development setup
**Target**: `crdevs` group
**Features**:
- Complete Chromium source build environment
- Microsoft depot tools
- Build dependencies
- Development optimizations

### vidivault-node.yml
**Purpose**: Video management server setup
**Target**: `homedevs` group
**Features**:
- Video vault application deployment
- Configuration management
- Service setup

## Role-Specific Configuration

### dotfiles Role
**Cross-platform package management**:
- **macOS**: Homebrew packages
- **Debian/Ubuntu**: APT packages  
- **Fedora**: DNF packages
- **Arch Linux**: Pacman packages

**Installs**: zsh, git, neovim, tmux, stow, yarn, fzf, ripgrep, bat, make, gcc, zoxide, direnv

### devmate Role
**Manages development repositories**:
- `devmate-commands`: Command automation
- `super365`: Development tools
- Creates `devmate.config.yml`
- Runs npm install and build processes

**Environment Requirements**: Node.js, npm (via nvm role)

### linux-remoting Role
**Remote desktop setup**:
- **VNC Server**: tightvncserver with XFCE4
- **noVNC**: Web-based VNC client
- **Access**: VNC port 5901, Web interface port 6080
- **Session Management**: tmux integration

### chromium-linux Role
**Complete Chromium build environment**:
- Microsoft depot tools
- Google depot tools fallback
- Build dependencies
- Source code fetching
- Automated compilation

## Environment Variables

### Shell Environment
The original issue with npm not found was due to shell environment differences. Solutions implemented:

```yaml
# Option 1: Explicit bash with profile sourcing
ansible.builtin.shell:
  cmd: source ~/.profile && npm install
  executable: /bin/bash

# Option 2: Environment variable override
environment:
  PATH: "{{ ansible_env.PATH }}:/usr/local/bin:/opt/homebrew/bin"
```

### Required Variables
- `ansible_user`: Target machine username
- `ansible_host`: Target machine IP/hostname
- `chromium_root`: Chromium source directory (for chromium-linux role)

## Troubleshooting

### Common Issues

**1. npm not found**
- Ensure nvm role runs before devmate role
- Use `executable: /bin/bash` in shell tasks
- Source shell profile files explicitly

**2. SSH Key Access**
- Verify SSH keys exist in `~/.ssh/` on control machine
- Check SSH agent is running
- Ensure target hosts are in `~/.ssh/known_hosts`

**3. Permission Issues**
- Use `become: true` for system-level changes
- Set appropriate file permissions (SSH keys: 600, directories: 755)
- Check sudoers configuration

**4. Package Installation Failures**
- Update package cache before installation
- Check network connectivity
- Verify package names for target distribution

### Debug Mode
Add `--tags debug` to run only debug-tagged tasks:
```bash
ansible-playbook -i inventory.yml onboard-dev.yml --tags debug
```

## Security Considerations

- SSH keys are copied during setup - ensure secure key management
- Use ansible-vault for sensitive variables in `secrets.yml`
- Sudo access is configured where necessary
- VNC connections use password authentication (default: "password")

## Contributing

1. Test roles individually before integrating
2. Use descriptive task names and tags
3. Support multiple Linux distributions where possible
4. Document role variables and dependencies
5. Follow Ansible best practices for idempotency