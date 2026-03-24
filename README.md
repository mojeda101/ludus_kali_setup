# ludus_kali_setup

An Ansible role that bootstraps a Kali Linux VM in a [Ludus](https://docs.ludus.cloud) range with some more preferable settings for demo and lab usage.

## What it installs

| Component | Details |
|---|---|
| **zsh** | Default shell with [oh-my-zsh](https://ohmyz.sh/), [Powerlevel10k](https://github.com/romkatv/powerlevel10k) lean two-line theme, [fzf-tab](https://github.com/aloxaf/fzf-tab), zsh-autosuggestions, zsh-syntax-highlighting |
| **pyenv** | Builds multiple CPython versions; default global is `3.12.9` |
| **pipx** | Isolated Python tool venvs using the pyenv global; optional tool list via `role_vars` |
| **uv** | Astral's fast Python package/project manager, installed per-user |
| **fzf** | Fuzzy finder via Kali apt repos (git-clone fallback available) |
| **bat** | `cat` replacement with syntax highlighting — aliased as `cat` |
| **lsd** | `ls` replacement with icons and colours — aliased as `ls`, `ll`, `la`, `lt` |
| **direnv** | Per-directory environment loader; pre-seeded `~/.envrc` for lab credentials via `role_vars` |
| **impacket-shell-integration** | [krbconf + proxyconf](https://github.com/dadevel/impacket-shell-integration) — per-shell Kerberos ticket and SOCKS proxy management with Powerlevel10k prompt segments |
| **neovim** | Latest stable AppImage + [LazyVim](https://www.lazyvim.org) starter config, bootstrapped headlessly |
| **tmux** | Catppuccin-flavoured status bar, vim key-bindings, mouse support |
| **SSH keys** | Optional `~/.ssh/authorized_keys` population from `role_vars` |

---

## Requirements

- Kali Linux VM (Debian-family) deployed via Ludus
- Ansible 2.9+

---

## Role Variables

All variables and their defaults are in `defaults/main.yml`.

### User

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_user` | `kali` | Target user to configure (created if absent) |
| `ludus_kali_user_home` | `/home/kali` | Home directory |
| `ludus_kali_force_reinstall` | `false` | Re-run installers even if already present |
| `ludus_kali_ssh_authorized_keys` | `[]` | SSH public key strings added to `~/.ssh/authorized_keys` |

### APT packages

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_base_packages` | See defaults | Always-installed packages (pyenv build deps, native extension libs) |
| `ludus_kali_extra_packages` | `[]` | Additional APT packages |

### pyenv

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_pyenv_install` | `true` | Install pyenv and build all listed versions |
| `ludus_kali_python_versions` | `["3.12.9", "3.11.9"]` | Python versions to build; all are available via `pyenv local` |
| `ludus_kali_python_global` | `3.12.9` | Version set as `pyenv global` and used by pipx |
| `ludus_kali_pyenv_root` | `~/.pyenv` | pyenv install path |

### fzf

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_fzf_install` | `true` | Install fzf |
| `ludus_kali_fzf_apt` | `true` | Use Kali apt repo; set `false` to use git-clone instead |
| `ludus_kali_fzf_version` | `0.54.3` | Version used only for the git-clone path |

### pipx

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_pipx_install` | `true` | Configure pipx |
| `ludus_kali_pipx_tools` | `[]` | List of tool dicts to install — see below |

Each entry in `ludus_kali_pipx_tools` supports the following keys:

| Key | Required | Description |
|---|---|---|
| `name` | yes | PyPI package name (also used as label for git installs) |
| `version` | no | Pin to a specific PyPI version |
| `git` | no | Install from this git URL instead of PyPI |
| `pip_args` | no | Extra flags forwarded via `--pip-args` |
| `include_deps` | no | Pass `--include-deps` to pipx |

```yaml
ludus_kali_pipx_tools:
  - name: impacket
  - name: certipy-ad
  - name: donpapi
  - name: mssql-spider
    git: https://github.com/dadevel/mssql-spider.git@main
  - name: mypackage
    version: "1.2.3"
    include_deps: true
```

### uv

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_uv_install` | `true` | Install uv |
| `ludus_kali_uv_version` | `latest` | `latest` or a semver string e.g. `0.4.18` |

### Zsh / Powerlevel10k

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_zsh_configure` | `true` | Install and configure zsh + p10k |
| `ludus_kali_zsh_default_shell` | `true` | Set zsh as the default shell |
| `ludus_kali_omz_install` | `true` | Install oh-my-zsh |
| `ludus_kali_omz_extra_plugins` | `[fzf-tab, zsh-autosuggestions, zsh-syntax-highlighting]` | Extra OMZ plugins to clone |
| `ludus_kali_p10k_config_file` | `""` | Custom `.p10k.zsh` from `files/` — empty uses the role default |
| `ludus_kali_zshrc_file` | `""` | Custom `.zshrc` from `files/` — empty uses the role template |

The default prompt is a lean two-line Powerlevel10k layout:

```
context  ~/path  git-branch  krbconf          proxyconf  tunnel  HH:MM:SS
❯
```

`krbconf`, `proxyconf`, and `tunnel` segments are provided by impacket-shell-integration and only appear when active.

### tmux

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_tmux_configure` | `true` | Deploy `.tmux.conf` |
| `ludus_kali_tmux_conf_file` | `""` | Custom `.tmux.conf` from `files/` — empty uses the role template |

### impacket-shell-integration

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_impacket_shell_install` | `true` | Clone and wire into zshrc + p10k |

Usage after deployment:

```zsh
# Set active Kerberos ticket (shown in left prompt)
krbconf set ./jdoeadm.ccache

# Set ticket + KDC (required for evil-winrm / GSSAPI tools)
krbconf set ./jdoeadm.ccache -K dc01.corp.local

# Run a one-off command under a specific ticket
krbconf exec ./jdoeadm.ccache impacket-smbclient -k -no-pass srv01.corp.local

# Route traffic through a proxy (shown in right prompt)
proxyconf set socks5 127.0.0.1 1080
proxyconf set http 127.0.0.1 8080

# Run a one-off command through a proxy without affecting the shell
proxyconf exec socks5 127.0.0.1 1080 impacket-smbclient corp.local/user@srv01

# Show current proxy
proxyconf whereami

# Unset proxy
proxyconf unset
krbconf unset
```

### Neovim / LazyVim

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_nvim_install` | `true` | Install neovim + LazyVim |
| `ludus_kali_nvim_appimage` | `true` | Use official AppImage (recommended — Kali apt version is too old for LazyVim) |

LazyVim starter is cloned to `~/.config/nvim` and all plugins are bootstrapped headlessly during provisioning. `vim` and `vi` are aliased to `nvim`.

### direnv / .envrc

| Variable | Default | Description |
|---|---|---|
| `ludus_kali_direnv_install` | `true` | Install direnv and deploy `~/.envrc` |
| `ludus_kali_envrc_vars` | `{}` | Free-form dict — every `KEY: value` pair becomes `export KEY="value"` in `~/.envrc` |
| `ludus_kali_envrc_extra_lines` | `""` | Raw lines appended verbatim after the generated exports |

There are no fixed or required keys in `ludus_kali_envrc_vars` — define whatever your engagement needs. The file is deployed with mode `0600` and trusted automatically via `direnv allow`.

---

## Example Ludus range config

```yaml
ludus:
  - vm_name: "{{ range_id }}-kali"
    hostname: "{{ range_id }}-kali"
    template: kali-x64-desktop-template
    vlan: 99
    ip_last_octet: 99
    ram_gb: 8
    cpus: 4
    linux: true
    testing:
      snapshot: true
      block_internet: false
    roles:
      - mojeda101.ludus_kali_setup
    role_vars:
      ludus_kali_ssh_authorized_keys:
        - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user@workstation"
        - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user@laptop"
      ludus_kali_python_versions:
        - "3.12.9"
        - "3.11.9"
      ludus_kali_python_global: "3.12.9"
      # -----------------------------------------------------------------------
      # Extra APT packages on top of the role's base set
      # -----------------------------------------------------------------------
      ludus_kali_extra_packages:
        - seclists
        - wordlists
        - feroxbuster
        - ffuf
        - nmap
        - netcat-traditional
        - socat
        - chisel
        - evil-winrm
        - crackmapexec
        - responder
        - gzip
        - p7zip-full
        - xclip
        - rlwrap
      # -----------------------------------------------------------------------
      # pipx tools (isolated Python environments)
      # -----------------------------------------------------------------------
      ludus_kali_pipx_tools:
        - name: impacket
        - name: pywhisker
        - name: donpapi
        - name: certipy-ad
        - name: coercer
        - name: ldeep
        - name: ldapdomaindump
        - name: mssql-spider
          git: https://github.com/dadevel/mssql-spider.git@main
      ludus_kali_envrc_vars:
        DOMAIN: "corp.local"
        DC_IP: "10.2.10.10"
        DC_HOSTNAME: "DC01"
        AD_USER: "administrator"
        AD_PASS: "Password1!"
        AD_HASH: ""
        CA_HOST: "ADCS01"
        CA_NAME: "corp-CA"
        WORKSPACE: "/home/kali/ops/corp"
      ludus_kali_envrc_extra_lines: |
        mkdir -p "$WORKSPACE"
        export TARGET="${AD_USER}:${AD_PASS}@${DC_IP}"
```

---

## Usage

```bash
# Add from local directory
ludus ansible roles add -d ./ludus_kali_setup

# Or once published to Ansible Galaxy
ludus ansible roles add mojeda101.ludus_kali_setup

# Deploy only this role (fast iteration during development)
ludus range deploy -t user-defined-roles --limit RANGEID-kali --only-roles
```

---

## Supplying your own dotfiles

Drop configs into the role's `files/` directory and reference them in `role_vars`:

```yaml
role_vars:
  ludus_kali_zshrc_file: "my_zshrc"       # files/my_zshrc
  ludus_kali_p10k_config_file: "my_p10k"  # files/my_p10k
  ludus_kali_tmux_conf_file: "my_tmux"    # files/my_tmux
```

When left empty the role deploys its own defaults from `files/` and `templates/`.

---

## License

MIT

## Credit

Thanks to [dadevel](https://github.com/dadevel) for the [impacket-shell-integration](https://github.com/dadevel/impacket-shell-integration)


## Author

Created by [mojeda101](https://github.com/mojeda101) for use with [Ludus](https://docs.ludus.cloud).
