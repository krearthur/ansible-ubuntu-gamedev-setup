# ansible-ubuntu-gamedev-setup

Ansible playbook that turns a fresh **Linux Mint** or **Ubuntu** install into a fully configured game development workstation — in a single command.

Each role is wrapped in error handling: if something fails, it gets skipped and the rest keeps going. A summary report at the end shows what succeeded and what didn't.

## What gets installed

### Game Engines
- **Unity Hub** + Unity Editors (multiple versions side-by-side via direct tar.xz download)
- **Godot Engine** (latest stable from official downloads)

### IDEs & Editors
- **VS Code** (Microsoft repo)
- **Cursor** (AI-powered IDE, .deb)
- **Neovim**

### Creative Tools
- **Blender** (Flatpak for latest version, or apt)
- **Audacity** — audio editing
- **GIMP** — image editing
- **FFmpeg** — video/audio processing
- **VLC** — media player

### Dev Environment
- **Docker CE** + Compose Plugin
- **Java** (OpenJDK, version configurable)
- **Node.js** via nvm + global packages (TypeScript, Prettier, ESLint)
- **Python 3** + pip, venv, pipx (Poetry, Ruff, Black, httpie)
- **Claude Code** CLI (via npm)

### Developer Tools
- **GitHub CLI** (`gh`)
- **lazygit** — terminal UI for git
- **direnv** — per-directory environment variables
- **Git** — preconfigured (editor, default branch, etc.)

### Shell & System
- **Zsh** + Oh My Zsh (agnoster theme, plugins: git, docker, fzf, z, sudo)
- **Useful aliases** (ll, cat→bat, ports, myip, etc.)
- **SSH key** (Ed25519) auto-generated for GitHub
- **Base tools**: curl, wget, tmux, htop, btop, jq, fzf, ripgrep, fd, bat, tree, nmap, and more

### Browser
- **Brave Browser** (optionally set as default)

### Notes
- **Obsidian** (latest .deb from GitHub Releases)

## Quick Start

```bash
# 1. Install Ansible
sudo apt update && sudo apt install -y ansible

# 2. Install required collections
ansible-galaxy install -r requirements.yml

# 3. Configure your details
#    Edit inventory/group_vars/all.yml and set:
#    - git_user_name
#    - git_user_email
#    - Enable/disable any roles you want

# 4. Run it
ansible-playbook site.yml --ask-become-pass
```

## Run specific roles only

Every role has a tag. Use `--tags` to run only what you need:

```bash
# Just the game engines
ansible-playbook site.yml --tags unity,godot --ask-become-pass

# Just the dev environment
ansible-playbook site.yml --tags docker,java,node,python --ask-become-pass

# Just the IDEs
ansible-playbook site.yml --tags vscode,cursor --ask-become-pass

# Retry a failed role
ansible-playbook site.yml --tags <role> --ask-become-pass
```

## Roles

| Role        | Tag         | Description                                             |
|-------------|-------------|---------------------------------------------------------|
| `base`      | `base`      | Core apt packages, symlinks (fd, bat), system upgrade   |
| `shell`     | `shell`     | Zsh, Oh My Zsh, theme, plugins, aliases                 |
| `ssh`       | `ssh`       | Ed25519 SSH key for GitHub + SSH config                 |
| `java`      | `java`      | OpenJDK (configurable version), JAVA_HOME               |
| `docker`    | `docker`    | Docker CE, Compose plugin, user added to docker group   |
| `python`    | `python`    | Python 3, pip, venv, pipx + tools (poetry, ruff, etc.)  |
| `node`      | `node`      | nvm, Node.js LTS, global npm packages + Claude Code     |
| `dev-tools` | `dev-tools` | gh CLI, lazygit, direnv, git global config              |
| `vscode`    | `vscode`    | VS Code via Microsoft apt repo                          |
| `cursor`    | `cursor`    | Cursor IDE (.deb package)                               |
| `unity`     | `unity`     | Unity Hub + editor versions via tar.xz                  |
| `godot`     | `godot`     | Godot Engine (latest stable)                            |
| `media`     | `media`     | Blender, Audacity, VLC, GIMP, FFmpeg                    |
| `brave`     | `brave`     | Brave Browser, optionally set as default                |
| `obsidian`  | `obsidian`  | Obsidian note-taking app                                |

## Unity Editors

Unity Hub is installed via apt. Editors are downloaded as tar.xz archives
and extracted to `~/Unity/Hub/Editor/<version>/Editor/` — the standard
Unity Hub path, so Hub auto-detects them.

Multiple versions can be installed side-by-side:

```yaml
# inventory/group_vars/all.yml
unity_editors:
  - version: "2021.3.45f2"
    url: "https://download.unity3d.com/download_unity/88f88f591b2e/LinuxEditorInstaller/Unity-2021.3.45f2.tar.xz"
  - version: "2022.3.62f3"
    url: "https://download.unity3d.com/download_unity/96770f904ca7/LinuxEditorInstaller/Unity-2022.3.62f3.tar.xz"
```

Editors are also available via symlinks: `unity-2021.3.45f2`, `unity-2022.3.62f3`.

## SSH Key

An Ed25519 SSH key is auto-generated during setup. Add it to GitHub:

```bash
# Via gh CLI (after gh auth login):
gh ssh-key add ~/.ssh/id_ed25519_github.pub --title "my-workstation"

# Or manually at: https://github.com/settings/ssh/new
```

## Configuration

All variables are in [`inventory/group_vars/all.yml`](inventory/group_vars/all.yml).
Every role can be enabled/disabled individually:

| Variable                | Description                                       |
|-------------------------|---------------------------------------------------|
| `git_user_name`         | Your git username                                 |
| `git_user_email`        | Your git email                                    |
| `ssh_enabled`           | Generate SSH key for GitHub                       |
| `java_version`          | OpenJDK version: `21`, `17`, `11`, or `"default"` |
| `docker_enabled`        | Install Docker CE                                 |
| `unity_enabled`         | Install Unity Hub + editors                       |
| `unity_editors`         | List of `{version, url}` entries                  |
| `godot_enabled`         | Install Godot Engine                              |
| `vscode_enabled`        | Install VS Code                                   |
| `cursor_enabled`        | Install Cursor IDE                                |
| `brave_enabled`         | Install Brave Browser                             |
| `brave_set_default`     | Set Brave as default browser                      |
| `obsidian_enabled`      | Install Obsidian                                  |
| `blender_install_method`| `flatpak` (recommended for Mint) or `apt`         |
| `node_global_packages`  | Global npm packages (includes Claude Code)        |
| `pipx_packages`         | Python tools via pipx                             |

## Summary Report

After every run, a summary is printed and saved to `~/setup-report.log`:

```
╔══════════════════════════════════════════════════════════╗
║               SETUP ABSCHLUSSBERICHT                    ║
╠══════════════════════════════════════════════════════════╣
║  ✔  base             OK
║  ✔  shell            OK
║  ✔  docker           OK
║  ✘  unity            FEHLER: ...
║  ✔  brave            OK
╠══════════════════════════════════════════════════════════╣
║  Erfolgreich: 13/14     Fehlgeschlagen: 1               ║
╚══════════════════════════════════════════════════════════╝
```

## Linux Mint Compatibility

This playbook handles Mint-specific quirks:
- Uses `UBUNTU_CODENAME` (not Mint's `VERSION_CODENAME`) for apt repos
- Uses `dpkg --print-architecture` (returns `amd64`) instead of `ansible_architecture` (returns `x86_64`)
- Blender defaults to Flatpak since Mint blocks snap

## License

MIT
