# ansible-ubuntu-setup

Ansible-Playbook zum automatisierten Einrichten von **Linux Mint** und Ubuntu-Systemen.

Fehler in einzelnen Rollen werden abgefangen und übersprungen. Am Ende gibt es
einen Abschlussbericht mit Erfolgs-/Fehlerstatus pro Rolle.

## Voraussetzungen

```bash
sudo apt update && sudo apt install -y ansible
ansible-galaxy install -r requirements.yml
```

## Schnellstart — lokaler Rechner

```bash
ansible-playbook site.yml --ask-become-pass
```

## Remote-Hosts

`inventory/hosts.yml` anpassen, dann:

```bash
ansible-playbook site.yml --ask-become-pass
```

## Nur bestimmte Rollen ausführen (Tags)

```bash
ansible-playbook site.yml --tags base,docker --ask-become-pass
ansible-playbook site.yml --tags unity --ask-become-pass
ansible-playbook site.yml --tags vscode,java --ask-become-pass
```

Fehlgeschlagene Rollen gezielt wiederholen:

```bash
ansible-playbook site.yml --tags <rolle> --ask-become-pass
```

## Rollen-Übersicht

| Rolle       | Was sie macht                                                  |
|-------------|----------------------------------------------------------------|
| `base`      | Basis apt-Pakete, System-Updates                               |
| `shell`     | Zsh, Oh My Zsh, Aliases                                        |
| `ssh`       | Ed25519 SSH-Key für GitHub generieren + SSH-Config             |
| `java`      | OpenJDK (Version konfigurierbar), JAVA_HOME                   |
| `docker`    | Docker CE + Compose Plugin, Benutzer in docker-Gruppe          |
| `python`    | Python3, pip, venv, pipx + konfigurierte Pakete                |
| `node`      | nvm, Node.js LTS, globale npm-Pakete (inkl. Claude Code)      |
| `dev-tools` | gh CLI, lazygit, direnv, Git-Konfiguration                     |
| `vscode`    | VS Code via Microsoft-Repo                                     |
| `cursor`    | Cursor IDE (.deb) via offiziellem Download                     |
| `unity`     | Unity Hub + Editoren via tar.xz (mehrere Versionen parallel)   |
| `media`     | Blender (snap), Audacity, VLC, GIMP, FFmpeg                    |
| `brave`     | Brave Browser via offiziellem Repo, optional als Standard      |
| `obsidian`  | Obsidian (.deb) — neueste Version von GitHub Releases          |

## SSH Key für GitHub

Ein Ed25519 SSH-Key wird automatisch generiert. Nach dem Playbook-Lauf
den angezeigten Public Key auf GitHub hinterlegen:

```bash
# Manuell:
#   https://github.com/settings/ssh/new

# Oder per gh CLI (nach gh auth login):
gh ssh-key add ~/.ssh/id_ed25519_github.pub --title "mein-rechner"
```

## Unity Editoren

Unity Hub wird via apt installiert. Die Editoren werden direkt als tar.xz
von unity3d.com heruntergeladen und nach `/opt/unity/<version>/` entpackt.
Mehrere Versionen können parallel existieren:

```bash
# Starten über Symlinks:
unity-2021.3.45f2
unity-2022.3.62f3

# Neue Version hinzufügen: in group_vars/all.yml unter unity_editors eintragen
```

## Konfiguration anpassen

Alle Variablen in `inventory/group_vars/all.yml`:

| Variable                | Beschreibung                                      |
|-------------------------|---------------------------------------------------|
| `ssh_enabled`           | SSH-Key für GitHub generieren                     |
| `ssh_key_name`          | Dateiname des Keys (default: `id_ed25519_github`) |
| `java_version`          | OpenJDK-Version: `21`, `17`, `11`, `"default"`   |
| `docker_enabled`        | Docker installieren                               |
| `unity_enabled`         | Unity Hub + Editoren installieren                 |
| `unity_editors`         | Liste von `{version, url}` Einträgen             |
| `vscode_enabled`        | VS Code installieren                              |
| `cursor_enabled`        | Cursor IDE installieren                           |
| `brave_enabled`         | Brave Browser installieren                        |
| `brave_set_default`     | Brave als Standard-Browser setzen                 |
| `obsidian_enabled`      | Obsidian installieren                             |
| `blender_install_method`| `snap` (aktuell) oder `apt`                      |
| `node_global_packages`  | Globale npm-Pakete (inkl. claude-code)            |
| `pipx_packages`         | Python-Tools via pipx                             |
