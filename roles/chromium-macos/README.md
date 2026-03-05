# Chromium macOS Role

This Ansible role sets up a Chromium development environment on macOS, specifically designed for physically assigned Macs.

## Description

This role automates the setup process for enlisting in Chromium development on macOS, following the Microsoft Edge Chromium contribution workflow.

## Requirements

- macOS (preferably latest version)
- At least 500GB of free disk space
- Ansible 2.9+

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
chromium_root: "{{ ansible_env.HOME }}/chromium"
home_dir: "{{ ansible_env.HOME }}"
```

- `chromium_root`: The directory where Chromium will be cloned and built
- `home_dir`: User's home directory

## Dependencies

None.

## What This Role Does

1. **Install Homebrew** - Package manager for macOS
2. **Install Git Credential Manager** - For authenticating with Microsoft repositories
3. **Clone depot_tools.cr-contrib** - Microsoft's version of Chromium depot tools
4. **Configure PATH** - Adds depot_tools to your .zshrc with FORCE_MAC_TOOLCHAIN=1
5. **Fetch Chromium source** - Downloads the Chromium source code (uses caffeinate to prevent sleep)
6. **Log output** - All major operations are logged to `.vscode/logs/` directory

## What You Need to Do After

This role handles the initial setup, but you'll need to:

1. **Set up RBE (Remote Build Execution)** - Follow instructions at https://aka.ms/rbe
2. **Add Microsoft Defender exclusions** (if installed) - For faster builds
3. **Build Chromium**:
   ```bash
   source ~/.zshrc
   cd ~/chromium/src
   autogn x64 release
   autoninja -C out/release_x64 chrome
   ```

## Example Playbook

```yaml
---
- hosts: localhost
  roles:
    - chromium-macos
```

Or with custom chromium directory:

```yaml
---
- hosts: localhost
  roles:
    - role: chromium-macos
      vars:
        chromium_root: "/Users/yourname/projects/chromium"
```

## Important Notes

- **PATH conflicts**: The depot_tools added to PATH will interfere with Edge enlistments. If you need to build Edge, comment out the Chromium exports in `.zshrc` and add Edge depot_tools instead.
- **Disk space**: Ensure you have at least 500GB free before running this role
- **Time**: The initial fetch can take several hours depending on your network speed
- **macOS version**: Should be on latest macOS version for best compatibility

## Logs

All build logs are saved to:
- `{{ chromium_root }}/.vscode/logs/fetch_chromium_*.log`

## License

MIT

## Author Information

Created based on Microsoft Edge Chromium contribution documentation.
