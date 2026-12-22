# ai-sandbox-playbook

Ansible playbook that provisions an Ubuntu 24.04 (x86_64) VM with Claude Code, Codex and Pi, plus their plugins, skills, MCP servers and supporting CLI tools.

## Prerequisites

On the control machine, install ansible-core 2.21 or newer and SOPS 3.13.3
or newer. Then install the Ansible collections.

```sh
ansible-galaxy collection install -r requirements.yml
```

The inventory user needs sudo on the VM. For a run from the Mac, that user
also needs SSH access.

## Setup

1. Point `inventory.yml` at your VM (host and `ansible_user`).
2. Make an enrolled age private key available on the control machine. SOPS uses
   `$XDG_CONFIG_HOME/sops/age/keys.txt` when `XDG_CONFIG_HOME` is set. Otherwise,
   it looks under `~/.config` on Linux or `~/Library/Application Support` on macOS.
   Use `SOPS_AGE_KEY_FILE` for a key stored elsewhere. Keep private keys outside Git.
3. Edit the encrypted secrets with `sops edit vars/vault.sops.yml`.

   | Variable | Used for |
   |---|---|
   | `vault_become_pass` | sudo password on the VM |
   | `vault_context7_api_key` | context7 MCP |
   | `vault_github_mcp_token` | GitHub MCP |
   | `vault_hatchdoor_token` | hatchdoor MCP |
   | `vault_home_assistant_mcp_url` | Home Assistant MCP webhook URL |
   | `vault_codex_openai_api_key` | Codex `auth.json` |
   | `vault_pi_openai_api_key` | Pi `auth.json` |

## Run

```sh
ansible-playbook playbook.yml
```

From the VM itself, override the inventory's SSH connection:

```sh
ansible-playbook playbook.yml -e ansible_connection=local
```

Run a single role with tags: `base`, `monitoring`, `nodejs`, `skills`, `claude`, `codex`, `pi`, `shell`, `android`, `t3`, `swift`, `docker`, `rust`. Example:

```sh
ansible-playbook playbook.yml --tags claude
```

`claude`, `codex` and `pi` need `nodejs` to have run once, and `skills` for the shared `~/.agents/AGENTS.md` their global instructions link to; `pi` also needs `base` (its MCP servers use serena and uvx).

The `swift` tag needs the Android NDK installed by the `android` tag for Android cross-compilation.

The playbook is idempotent: a second run should report `changed=0`.

### Run homeserver playbooks from the VM

The `base` tag installs SOPS and age. To install just those tools, run
`ansible-playbook playbook.yml --tags homeserver_sops` from the control machine.

In the VM's homeserver checkout, install the collections from that repo's
`requirements.yml` and supply a local `inventory.yml`. Follow its README to
enroll the VM's own age key and check that it can decrypt the vault.

## After the first run

- Claude Code uses OAuth: SSH in, run `claude`, then `/login`. Codex and Pi use the API keys from the vault.
- Node comes from nvm, which loads only in interactive shells. Use `zsh -lic '…'` for non-interactive commands over SSH.

### Android

Start the headless emulator with `emulator -avd pixel9pro-api37 -no-window -no-audio &`,
then check its connection with `adb devices`.

### T3 Code

The `t3` role installs the [official CLI](https://t3.codes/docs/install) and starts the background user service on first install. For Android emulators in the Device panel, run the `android` role first. The background service requires systemd user lingering. If lingering is disabled, enable it with `sudo loginctl enable-linger "$(id -un)"` on the VM before running the role. [Background service setup](https://t3.codes/docs/background-service)

SSH into the VM and run `t3 up` to choose remote access and pair your client. Sign in to at least one provider from T3 Code's welcome page or Settings → Providers. [Remote access setup](https://t3.codes/docs/remote-access)

As its last step, the role removes group and other write access from the T3 device state directory and its ancestors under `~/.t3`, and keeps `~/.t3/userdata` at `0700`. The systemd drop-in applies `UMask=0022` the next time the service starts.

### Code Mode

The playbook enables Codemode globally for Pi. Claude Code enables experimental Code Mode in its user settings. For Claude Code, use a supported model in a new interactive session and accept the first-run prompt. [Claude Code requirements](https://code.claude.com/docs/en/code-mode#requirements)

### Pi install and MCP

The Pi role uses the official installer and requires Pi 1.8.0 or later for MCP `2026-07-28`. It upgrades older managed installs. Run `pi update` to upgrade the managed install between playbook runs.

Pi uses its built-in MCP. The role writes shared servers to `~/.pi/agent/mcp.json`. Pi calls them through Codemode unless they are listed in `pi_mcp_direct` in `roles/pi/defaults/main.yml`. Put project-only servers in `.pi/mcp.json` in a trusted project. Run `/reload` after changing MCP settings.

### Pi models

The `cliproxy-provider` extension registers a `cliproxy` provider whose models come from the proxy: OpenAI-owned chat models from `/v1/models`, with limits and reasoning levels from its Codex catalog and prices from Pi's built-in `openai` catalog. The list refreshes when interactive Pi starts and is cached for `pi -p`; run `pi` once after provisioning. Fix limits or missing prices with `modelOverrides` in `models.json`.

### Pi permissions

`pi-permission-system` asks before any bash command except a read-only allowlist (`rtk` reads, `jq`, `yq`, read-only `gh`), before writes to `projects_dir` (`~/projects`), `~/.pi`, `~/.agents/skills` and global `node_modules`, and before reading credentials (`auth.json`, MCP OAuth, `~/.ssh`, `~/.aws/credentials`, `.env`). Asks go to `pi-permission-auto-review` first (`authorizerChain`), which approves or escalates to you; its model is set in `extensions/pi-permission-auto-review/config.json`.

### SOPS age keys

Agents can't read the age private keys in `~/.config/sops`, but `sops` can still use them. This is a fence against an agent reading the key file by accident or by habit. It is not a hard boundary: an agent can still decrypt any file with `sops -d`, and `sops exec-env` or `ansible-playbook` can run arbitrary commands with the keys available.

| Harness | Tool reads | Shell commands | `sops` |
|---|---|---|---|
| Claude Code | `permissions.deny` on `Read(~/.config/sops/**)` | The Bash sandbox (bubblewrap) has `denyRead` on `~/.config/sops` | Listed in `sandbox.excludedCommands`, so it runs outside the sandbox |
| Codex | No separate read tool | The `workspace-git` profile sets `~/.config/sops` to `deny` | Doesn't work in that profile: Codex enforces denied reads even for escalated commands and tells the model not to ask |
| Pi | `path_read` deny in `pi-permission-system` | `shellPath` is `~/.pi/agent/sandbox-bash`, which runs each command in bubblewrap with an empty tmpfs over `~/.config/sops`. Commands that name the path are also denied | A pipeline of only `sops`, `wc`, `gh secret set`, `ssh` and git network commands runs unwrapped |

Claude's sandbox needs `bubblewrap` and `socat` from the `base` role. `failIfUnavailable` is on, so Claude refuses Bash commands when the sandbox can't start, rather than running them unsandboxed. Writes are allowed anywhere under `~` and in `/tmp`, and every domain is allowed through the sandbox proxy. On Linux each sandboxed command has its own loopback interface, and plain `ssh` ignores the proxy. Commands that need the host's localhost or ssh are therefore excluded: git network commands, `ssh`, `adb`, `agent-device` and `curl` to `127.0.0.1` or `localhost`. The `rtk` hook rewrites some commands before the sandbox matches them, so those entries also appear with an `rtk` prefix. An excluded command must cover every part of a pipeline, so `sops -d … | wc -c` and `sops -d … | gh secret set` run unsandboxed, while `sops -d … | jq` stays sandboxed and fails. `allowUnsandboxedCommands` is off, so Claude can't retry a blocked command outside the sandbox. The role adds `~/.gradle/init.d/sandbox-proxy.gradle`, which passes the sandbox proxy to Gradle, because the JVM ignores `HTTPS_PROXY`.

T3 Code starts Codex with an explicit sandbox mode, which skips the `workspace-git` profile. `full-access` threads run with `danger-full-access`, and `auto` threads use the legacy `workspace-write` mode, which can read the whole filesystem. Neither gets the deny. Claude threads from T3 run in `bypassPermissions`, which still applies the deny rules and the sandbox.

## The VM on Proxmox

The VM is VM 100 `AI-Sandbox` on the Proxmox host `hp-elitedesk` (`192.168.178.115`). The playbook doesn't manage the VM itself, so set these by hand when you recreate it:

| Setting | Value |
|---|---|
| CPU and memory | 6 cores, 1 socket, CPU type `host`, 40 GiB RAM |
| Disk | `local-zfs`, 120G, with `discard=on,iothread=1,ssd=1` on VirtIO SCSI single |
| Network | `virtio` on `vmbr0` with `firewall=1,queues=6`. Keep the MAC `BC:24:11:9B:C4:D1`, because fritz.box hands out `192.168.178.58` by MAC. |
| Options | QEMU Guest Agent on (the `base` role installs `qemu-guest-agent`), start at boot on |

The VM is network-isolated, which affects what agents in it can reach:

- **Proxmox firewall** (`/etc/pve/firewall/100.fw`): from the LAN, the VM reaches only the homeserver `192.168.178.34` on ports 22, 80 and 443, and DNS on `192.168.178.55`. It can't reach the Proxmox host, other LAN devices or multicast discovery. Internet access is open.
- **Tailscale**: the VM is tagged `tag:sandbox`, and the tailnet ACL stops it from starting connections to other tailnet devices. You can still connect to it.
- **Proxmox host**: the VM has no SSH key or API token for the host.
- **Metrics**: incoming connections to port 9100 (node_exporter) are accepted only from the homeserver `192.168.178.34`. The rule is in `100.fw` too.

The full rules, the reasons behind them and how to revert each one are in the Hatchdoor notes `HP EliteDesk 705 G5 SFF` and `HomeLab - Proxmox security hardening (EliteDesk)`.

## Backups

Nothing in this playbook backs the VM up, and nothing backup-related is stored in it. The Proxmox host does it, managed by [proxmox-playbook](https://github.com/MrModest/proxmox-playbook). Every 2 hours the host snapshots the VM's disk, mounts the snapshot read-only and backs up `/home/me` with restic, to a local repository on the host and to Backblaze B2. Caches, SDKs, toolchains and build output are left out. Agents here can't read the backup keys or delete snapshots, because those live only on the host.

The VM itself is not in the nightly Proxmox Backup Server job. To rebuild it, create a fresh VM, run this playbook, then restore `/home/me` from restic.

To restore files, see "Restore" in proxmox-playbook's README. When you add a large folder that can be downloaded again, add it to `sandbox_backup_excludes` there.

## Monitoring

The `monitoring` role installs Ubuntu's `prometheus-node-exporter` on `:9100`. Alloy on the homeserver scrapes it as job `ai_sandbox` and writes to Prometheus, which keeps 180 days. Grafana shows it on the dashboard "AI sandbox (VM 100)" in the Proxmox folder.

`/usr/local/bin/dir-usage-textfile` runs every 10 minutes from `dir-usage-textfile.timer`, at idle I/O priority. It takes about 8 seconds and writes these metrics to `/var/lib/prometheus/node-exporter/dir_usage.prom`:

| Metric | What it measures |
|---|---|
| `sandbox_dir_bytes{group,name,path}` | Disk space used by each child of `/`, `~`, `~/projects`, `~/.cache`, `~/.local/share`, `/var`, `/var/lib`, `/opt`, `/tmp` and `/var/tmp` |
| `sandbox_worktree_bytes{tool,project,path}` | Every linked git worktree on the disk, found by its `.git` file, so Claude, Codex, Pi, T3 and remote-agent worktrees are all caught wherever they live. `project` is the main repository; `tool` is guessed from the path (`WORKTREE_TOOLS`), else `other` |
| `sandbox_artifact_bytes{project,kind}` | `node_modules`, `target`, `build`, `.gradle`, `dist` and `.next` folders inside each project |
| `sandbox_docker_bytes{type}`, `sandbox_docker_reclaimable_bytes{type}`, `sandbox_docker_objects{type}` | `docker system df`: images, containers, volumes and build cache |

To track another folder, add its parent to `CHILDREN_OF` in `roles/monitoring/files/dir-usage-textfile`, or another name to `ARTIFACTS`. To label a new agent's worktrees, add its path to `WORKTREE_TOOLS`.

## Layout

| Role | Installs |
|---|---|
| `base` | Ansible, Go and gopls from apt (Go from longsleep’s PPA), musl-tools, yamllint, ansible-lint, apt packages (incl. `gh` from GitHub's repo), fd, yq, rtk, hl, herdr-core (`hc`, for the Herdr app on your Mac), uv, serena + rtk config, daily `fstrim` so deleted files free space on the Proxmox host |
| `swift` | Swift 6.3.3 via swiftly and its Android SDK |
| `docker` | Docker Engine, Compose and Buildx |
| `rust` | rustup, the stable Rust toolchain, and a shared Cargo build-dir |
| `nodejs` | nvm, Node, pnpm, global npm packages (codex, gitnexus, TypeScript LSP, agent-browser + its Chrome) |
| `skills` | global `~/.agents/AGENTS.md`, `~/.agents/notes`, `~/.agents/skills`, shared by all harnesses (Codex and Pi read it natively; Claude gets a per-skill symlink in `~/.claude/skills`, refreshed by a SessionStart hook) |
| `claude` | Claude Code, plugin marketplaces and enabled plugins, settings, `CLAUDE.md` link, statusline, MCP servers |
| `codex` | ponytail plugin, `config.toml`, `auth.json`, `AGENTS.md` link |
| `pi` | managed Pi installation, config, extensions, packages, MCP servers, `auth.json`, `AGENTS.md` link |
| `android` | Temurin JDK 27, Android SDK, emulator, and Android Studio |
| `t3` | T3 Code CLI, background user service, and Device panel state permissions |
| `shell` | zsh: starship (same `starship.toml` as macOS), autosuggestions, and syntax highlighting |
| `monitoring` | node_exporter and `dir-usage-textfile`, a collector for folder sizes that runs every 10 minutes (see [Monitoring](#monitoring)) |

MCP servers are declared once in `playbook.yml` (`mcp_servers`) and rendered into each harness's own format. MCPs bundled with plugins or extensions aren't listed there.

Go, Swift and Android versions are pinned; other versions in role `defaults/main.yml` are minimums: a tool is installed when missing or older, and a newer one (e.g. after `pi update`) is never downgraded. Standalone binaries (rtk, hl, yq, herdr-core, starship, Claude Code) are only installed when missing. `node_version` is in `playbook.yml`.
