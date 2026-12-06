# Phase 1 — Ansible Fundamentals

[← Main roadmap](README.md)

**Status:** Completed (Ubuntu and Kali practical labs); additional CentOS examples are reference exercises.

## Table of contents

1. [Introduction and architecture](#1-introduction-and-architecture)
2. [Lab environment](#2-lab-environment)
3. [Installation](#3-installation)
4. [SSH and privilege escalation](#4-ssh-and-privilege-escalation)
5. [Configuration](#5-configuration)
6. [Inventory](#6-inventory)
7. [Ad-hoc commands](#7-ad-hoc-commands)
8. [Command, shell, raw and script](#8-command-shell-raw-and-script)
9. [Package management](#9-package-management)
10. [Service management](#10-service-management)
11. [File management](#11-file-management)
12. [Copy and fetch](#12-copy-and-fetch)
13. [Users and groups](#13-users-and-groups)
14. [Facts and debug](#14-facts-and-debug)
15. [Idempotency and results](#15-idempotency-and-results)
16. [Documentation and troubleshooting](#16-documentation-and-troubleshooting)
17. [Integrated practical lab](#17-integrated-practical-lab)
18. [Cheat sheet and completion checklist](#18-cheat-sheet-and-completion-checklist)

## 1\. Introduction and architecture

Ansible is an automation tool for configuration management, application deployment, infrastructure orchestration and repeatable operational tasks. Ansible Core provides the execution engine and built-in modules; the broader Ansible community package includes additional collections.



\## Ansible Terminology



| Term | Definition |

| --- | --- |

| Control Node | A machine where Ansible is installed and from which automation commands and playbooks are executed. Linux and macOS are supported. Windows cannot natively act as a control node but can run Ansible through WSL. |

| Managed Node | A target device or server that Ansible manages, configures, and automates, such as Linux servers, Windows servers, network devices, and cloud instances. Managed nodes do not require a dedicated Ansible agent. |

| Inventory | A static file (INI or YAML) or dynamic inventory source that lists managed nodes, organizes them into logical groups, and defines host-specific or group-specific connection variables. |

| Module | A reusable unit of automation that performs a specific action, such as installing packages, copying files, creating users, or managing services. Modules typically execute on managed nodes. |

| Task | A single invocation of a module or action with specific arguments, representing one step in an automation workflow. |

| Play | A mapping that connects selected managed nodes from the inventory to a defined set of tasks, variables, roles, and execution settings. |

| Playbook | A YAML file containing one or more plays that defines the desired configuration, application deployment, or orchestration workflow. |

| Plugin | A component that extends Ansible's core functionality, such as handling connections (SSH/WinRM), transforming data (filters), processing inventory, or formatting execution output (callbacks). |

| Role | A standardized directory structure used to organize, package, and reuse related automation content, including tasks, variables, defaults, files, templates, handlers, and dependencies across multiple playbooks. |

| Collection | A standardized distribution format for packaging and sharing Ansible content, including modules, plugins, roles, and playbooks, commonly distributed through Ansible Galaxy. |

| Facts | System information collected from managed nodes, such as IP addresses, operating system family, CPU, disk space, memory, hostname, and environment variables. Facts are normally gathered automatically at the beginning of a play using the `setup` module. |

| Handlers | Special tasks that are normally triggered through the `notify` keyword when another task reports a change. They are commonly used to restart or reload services only when configuration changes occur. |

| Idempotency | The property of an automation operation that ensures repeated executions maintain the same desired system state without making unnecessary changes. Ansible makes changes only when required, provided the module or task supports idempotency. |



Ansible is agentless for normal Linux SSH management: no permanent Ansible agent is required. Most Linux modules require Python on the target; `raw` and `script` can operate without remote Python. SSH authentication and appropriate permissions are still required.

```mermaid
flowchart TD
 A\[CentOS control node] --> B\[Configuration and inventory]
 B --> C\[SSH as ansible user]
 C --> D\[Optional sudo become root]
 D --> E\[Execute module on managed node]
 E --> F\[Return structured result]
```

Compared with Bash, Ansible provides inventory, structured results, reusable modules and desired-state operations. Bash remains useful for custom commands and scripts; Ansible does not make arbitrary shell commands idempotent automatically.

Production uses include server onboarding, security configuration, package installation, service management, application deployments and fleet-wide maintenance.

## 2\. Lab environment

|Machine|Role|OS|IP|
|-|-|-|-|
|Local-Laptop|Control|CentOS Stream 9|Existing control IP|
|ubuntu|Managed|Ubuntu 24.04.3 LTS|192.168.10.7|
|kali|Managed|Kali Rolling|192.168.10.20|
|centos|Additional managed|CentOS Stream 9|192.168.10.30 (example only)|

VirtualBox networking: Bridged Adapter. Ensure unique IP addresses, routing and SSH connectivity. The additional CentOS VM is separate from the control node. Replace its example IP before using it. Ubuntu and Kali connectivity and exercises were reported successful; the additional CentOS host has not been verified.

```text
01-ansible-basic-task/
├── ansible.cfg
├── inventory.ini
├── app.conf
├── roles/
└── artifacts/
```

## 3\. Installation

On the CentOS control node:

```bash
sudo dnf update -y
sudo dnf info ansible-core
sudo dnf install -y ansible-core openssh-clients python3 git vim
```

If unavailable, check enabled repositories; EPEL may help depending on distribution/repository configuration:

```bash
sudo dnf install -y epel-release
sudo dnf makecache
sudo dnf install -y ansible-core
```

Verify:

```bash
ansible --version
ansible-playbook --version
ansible-galaxy --version
python3 --version
ssh -V
mkdir -p \~/01-ansible-basic-task/{roles,artifacts}
cd \~/01-ansible-basic-task
```

On Ubuntu/Kali targets, using an existing administrator account:

```bash
sudo apt update
sudo apt install -y openssh-server python3 sudo
sudo systemctl enable --now ssh
```

On the additional CentOS target:

```bash
sudo dnf install -y openssh-server python3 sudo
sudo systemctl enable --now sshd
# If firewalld is active and SSH is not already allowed:
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

## 4\. SSH and privilege escalation

On each managed node, create a dedicated automation account if it does not already exist:

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
sudo visudo -f /etc/sudoers.d/ansible
```

For this isolated lab, the sudoers entry may be:

```text
ansible ALL=(ALL) NOPASSWD: ALL
```

Validate with `sudo visudo -c`. Unrestricted passwordless sudo grants full administrative access; in production use approved access controls, protected credentials and appropriate privilege policies. Do not disable root SSH protections to make Ansible work.

On the control node (the existing lab runs as root):

```bash
# Generate only if a suitable key does not already exist.
ssh-keygen -t ed25519 -f /root/.ssh/id\_ed25519
ssh-copy-id -i /root/.ssh/id\_ed25519.pub ansible@192.168.10.7
ssh-copy-id -i /root/.ssh/id\_ed25519.pub ansible@192.168.10.20
# After confirming the new CentOS IP:
ssh-copy-id -i /root/.ssh/id\_ed25519.pub ansible@192.168.10.30
ssh ansible@192.168.10.7
```

Verify host fingerprints before accepting them. Never commit private keys or passwords. A non-root control account is preferable in production; adjust key paths accordingly.

`ansible\_user` controls SSH identity; `become` controls execution identity. Default become user is root. `-b` enables become; `-K` prompts for the sudo password if needed; `-k` prompts for SSH password.

```bash
ansible all -m command -a 'whoami' -i inventory.ini
ansible all -m command -a 'whoami' -e ansible\_become=false -i inventory.ini
ansible all -b -m command -a 'id' -i inventory.ini
```

Expected: first returns root with the inventory below; second returns ansible. Direct `ssh root@192.168.10.20` failed in the original lab. This could be root login policy, account restrictions or authentication failure; it does not mean sudo is broken.

## 5\. Configuration

`ansible.cfg`:

```ini
\[defaults]
inventory = ./inventory.ini
roles\_path = ./roles
interpreter\_python = auto\_silent
timeout = 30
forks = 10

\[privilege\_escalation]
become = False
```

Configuration discovery order (first applicable file): `ANSIBLE\_CONFIG`, current directory `ansible.cfg`, `\~/.ansible.cfg`, `/etc/ansible/ansible.cfg`. Ansible may ignore a current-directory config in a world-writable directory for security.

```bash
ansible --version
ansible-config dump --only-changed
```

Inventory connection variables can override configuration defaults; extra variables (`-e`) have high precedence. Here inventory enables become despite the config default being false. Forks controls parallel workers, timeout controls connection timeout, and auto\_silent suppresses interpreter discovery warnings.

## 6\. Inventory

Static inventory is maintained manually; dynamic inventory obtains hosts from external systems such as cloud APIs. INI and YAML are common formats.

Original verified inventory:

```ini
\[servers]
kali ansible\_host=192.168.10.20
ubuntu ansible\_host=192.168.10.7

\[servers:vars]
ansible\_user=ansible
ansible\_ssh\_private\_key\_file=/root/.ssh/id\_ed25519
ansible\_become=yes
ansible\_become\_method=sudo
```

Expanded inventory with parent/child groups (uncomment CentOS only after setup):

```ini
\[debian\_servers]
kali ansible\_host=192.168.10.20
ubuntu ansible\_host=192.168.10.7

\[redhat\_servers]
# centos ansible\_host=192.168.10.30

\[servers:children]
debian\_servers
redhat\_servers

\[servers:vars]
ansible\_user=ansible
ansible\_ssh\_private\_key\_file=/root/.ssh/id\_ed25519
ansible\_become=yes
ansible\_become\_method=sudo
```

Equivalent YAML example (`inventory.yml`):

```yaml
all:
  children:
    servers:
      vars:
        ansible\_user: ansible
        ansible\_ssh\_private\_key\_file: /root/.ssh/id\_ed25519
        ansible\_become: true
        ansible\_become\_method: sudo
      children:
        debian\_servers:
          hosts:
            kali:
              ansible\_host: 192.168.10.20
            ubuntu:
              ansible\_host: 192.168.10.7
        redhat\_servers:
          hosts: {}
          # Replace hosts: {} with a mapping for centos when ready.
```

Host aliases are inventory names, not necessarily DNS names. `all` includes every host; `ungrouped` includes hosts without explicit groups. Child groups inherit parent variables. Host variables can override group variables.

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --host ubuntu
ansible all --list-hosts -i inventory.ini
ansible all -m ping -i inventory.ini
ansible debian\_servers -m ping -i inventory.ini
ansible centos -m ping -i inventory.ini # after adding CentOS
```

Expected successful ping: `"changed": false, "ping": "pong"`. Ansible ping checks connection and usable Python, not ICMP. Ordinary network ping: `ping -c 3 192.168.10.7`.

## 7\. Ad-hoc commands

Syntax: `ansible <host-pattern> -m <module> -a '<arguments>' -i <inventory>`.

|Option|Meaning|
|-|-|
|`-m`|Module|
|`-a`|Module arguments|
|`-i`|Inventory|
|`-b`|Become|
|`-K`|Ask become password|
|`-e`|Extra variables|
|`-l`|Limit targets|
|`-f`|Forks|
|`-v`, `-vvv`|Verbosity|
|`-C`|Check mode (module-dependent)|
|`-D`|Diff mode (module-dependent; may expose sensitive data)|

```bash
ansible all -m ping
ansible ubuntu -m command -a 'hostname' -i inventory.ini
ansible 'ubuntu:kali' -m command -a 'uptime' -i inventory.ini
ansible servers -l ubuntu -m command -a 'df -h' -i inventory.ini
```

The first command relies on ansible.cfg. Ad-hoc commands are useful for quick diagnostics and one-off operations; repeatable workflows belong in version-controlled playbooks.

## 8\. Command, shell, raw and script

|Module|Behavior|
|-|-|
|command|Runs executable without shell pipes or redirects|
|shell|Runs through remote shell; supports pipes, redirects and expansion|
|raw|Sends a raw command through connection; no remote Python required|
|script|Transfers a local script and executes it remotely; no remote Python required by module|

```bash
ansible all -m command -a 'hostname' -i inventory.ini
ansible all -m command -a 'uptime' -i inventory.ini
ansible all -m command -a 'free -m' -i inventory.ini
ansible all -m command -a 'df -h' -i inventory.ini
ansible all -m command -a 'users' -i inventory.ini
ansible all -m command -a 'who' -i inventory.ini
ansible all -m command -a 'whoami' -i inventory.ini
ansible all -m command -a 'id' -i inventory.ini
ansible all -m command -a 'uname -r' -i inventory.ini
ansible all -m shell -a 'grep -i "^name=" /etc/os-release' -i inventory.ini
ansible all -m shell -a 'cat /etc/os-release | grep -iE "^(NAME|ID\_LIKE)="' -i inventory.ini
ansible all -m shell -a 'lscpu | grep -E "Model name|CPU\\(s\\)"' -i inventory.ini
ansible all -m raw -a 'python3 --version' -i inventory.ini
printf '#!/bin/sh\\nhostname\\nuptime\\n' > health.sh
ansible all -m script -a './health.sh' -i inventory.ini
```

Use single quotes around shell arguments containing double-quoted regular expressions. Incorrect nested quotes can cause the local shell to interpret `|` and produce `bash: id\_like: command not found`. `grep -i name` also matches PRETTY\_NAME and VERSION\_CODENAME; anchoring with `^NAME=` selects the exact key. `users` may repeat names for multiple sessions. Prefer command or dedicated modules over shell when possible; avoid interpolating untrusted input.

## 9\. Package management

|Distribution|Package manager|Module|
|-|-|-|
|Ubuntu, Debian, Kali|APT|`ansible.builtin.apt`|
|CentOS Stream, RHEL, Fedora|DNF|`ansible.builtin.dnf` (backend/version dependent)|
|Mixed Linux|Auto-detected|`ansible.builtin.package`|

```bash
# Original Ubuntu/Kali inventory only:
ansible all -m apt -a 'name=curl state=present update\_cache=yes' -i inventory.ini
# Expanded inventory:
ansible debian\_servers -m apt -a 'name=curl state=present update\_cache=yes' -i inventory.ini
ansible debian\_servers -m apt -a 'update\_cache=yes cache\_valid\_time=3600' -i inventory.ini
ansible redhat\_servers -m dnf -a 'name=curl state=present update\_cache=yes' -i inventory.ini
ansible all -m package -a 'name=tree state=present' -i inventory.ini
ansible all -m command -a 'which tree' -i inventory.ini
ansible all -m command -a 'which curl' -i inventory.ini
```

|State|Meaning|
|-|-|
|present|Ensure installed|
|absent|Ensure removed|
|latest|Ensure latest available version, if supported|

```bash
# Optional lab removal; do not remove packages needed by applications.
ansible all -m package -a 'name=tree state=absent' -i inventory.ini
ansible all -m package -a 'name=tree state=present' -i inventory.ini
```

APT `update\_cache` refreshes metadata, not all installed packages. DNF can require target Python DNF bindings and compatible Ansible/Python versions. The generic package module detects the backend but does not translate package names (e.g. `apache2` vs `httpd`) or guarantee all backend-specific arguments. Avoid uncontrolled `latest` upgrades in production.

Observed original output: curl returned `changed: false`, `cache\_updated: true` on both hosts; tree was found at `/usr/bin/tree`. The cache refreshed even though no package installation was required.

## 10\. Service management

```bash
ansible all -m package -a 'name=nginx state=present' -i inventory.ini
ansible all -m service -a 'name=nginx state=started enabled=yes' -i inventory.ini
ansible all -m command -a 'systemctl is-active nginx' -i inventory.ini
ansible all -m command -a 'systemctl is-enabled nginx' -i inventory.ini
ansible all -m systemd\_service -a 'name=nginx state=started enabled=true' -i inventory.ini
```

|Parameter|Purpose|
|-|-|
|state=started|Ensure running|
|state=stopped|Ensure stopped|
|state=restarted|Restart every invocation|
|state=reloaded|Reload every invocation (if supported)|
|enabled=yes/no|Enable/disable boot startup|

Optional lab operations: `ansible all -m service -a 'name=nginx state=restarted' -i inventory.ini` or `state=stopped`. Restart only when necessary in production; handlers will cover this later. `systemd\_service` supports systemd-specific options such as `daemon\_reload=true`. Service names may vary: Ubuntu SSH is commonly `ssh`, CentOS `sshd`. Nginx availability depends on enabled repositories; check port conflicts and firewall policy.

## 11\. File management

```bash
ansible all -m file -a 'path=/opt/devops state=directory mode=0755' -i inventory.ini
ansible all -m file -a 'path=/opt/devops/app.conf state=touch mode=0644' -i inventory.ini
ansible all -m file -a 'path=/opt/devops owner=ansible group=ansible mode=0755' -i inventory.ini
ansible all -m file -a 'src=/opt/devops/app.conf path=/opt/devops/app-link state=link' -i inventory.ini
ansible all -m command -a 'ls -la /opt/devops' -i inventory.ini
```

|State|Meaning|
|-|-|
|directory|Ensure directory exists|
|touch|Create file or update timestamps|
|file|Manage existing file; does not create missing file|
|absent|Remove file/directory (recursive for directory)|
|link|Symbolic link|
|hard|Hard link|

Permissions: 0755 = owner rwx, group/others rx; 0644 = owner rw, group/others r. `owner`, `group`, `mode` set metadata. `state=touch` normally updates timestamps every run; use `access\_time=preserve modification\_time=preserve` when appropriate. In YAML quote octal modes. Never use recursive deletion against an unverified path.

## 12\. Copy and fetch

```bash
echo 'Environment=Development' > app.conf
ansible all -m copy -a 'src=app.conf dest=/opt/devops/app.conf mode=0644' -i inventory.ini
ansible all -m copy -a "content='Managed by Ansible' dest=/opt/devops/info.txt mode=0644" -i inventory.ini
ansible all -m command -a 'cat /opt/devops/app.conf' -i inventory.ini
ansible all -m fetch -a 'src=/opt/devops/app.conf dest=./artifacts/' -i inventory.ini
```

Copy normally transfers control → target; fetch transfers target → control, organizing results by hostname by default. Copy can use `remote\_src=yes` for an existing remote source and `backup=yes` for backup before replacement. Ensure destination parent exists. Fetch may retrieve sensitive content; protect artifacts. Use templates later for variable-driven configuration. `copy` compares content and metadata to avoid unnecessary changes.

## 13\. Users and groups

```bash
ansible all -m group -a 'name=devops state=present' -i inventory.ini
ansible all -m user -a 'name=deploy groups=devops append=yes shell=/bin/bash create\_home=yes state=present' -i inventory.ini
ansible all -m command -a 'id deploy' -i inventory.ini
ansible all -m command -a 'getent group devops' -i inventory.ini
```

`groups` sets supplementary groups; `append=yes` preserves existing memberships; `create\_home=yes` creates home; `shell` selects login shell. Creating a user does not automatically configure SSH keys or usable password login. Do not grant sudo by default. Optional cleanup for disposable lab accounts only:

```bash
ansible all -m user -a 'name=deploy state=absent' -i inventory.ini
ansible all -m group -a 'name=devops state=absent' -i inventory.ini
```

## 14\. Facts and debug

```bash
ansible all -m setup -i inventory.ini
ansible all -m setup -a 'filter=ansible\_os\_family' -i inventory.ini
ansible all -m setup -a 'filter=ansible\_pkg\_mgr' -i inventory.ini
ansible all -m debug -a 'var=inventory\_hostname' -i inventory.ini
ansible all -m debug -a 'msg=Hello from Ansible' -i inventory.ini
```

|Fact|Meaning|
|-|-|
|ansible\_os\_family|Debian or RedHat|
|ansible\_distribution|Distribution name|
|ansible\_distribution\_version|OS version|
|ansible\_memtotal\_mb|RAM in MB|
|ansible\_processor\_vcpus|Logical CPU count|
|ansible\_hostname|System hostname|
|ansible\_default\_ipv4|Default IPv4 interface information, if available|
|ansible\_pkg\_mgr|Detected package manager|
|ansible\_kernel|Kernel version|
|ansible\_architecture|CPU architecture|

Use any fact above as `filter=<fact>` with setup. Ubuntu/Kali normally report Debian and apt; CentOS Stream 9 reports RedHat and normally dnf (backend can vary). Facts support OS-specific logic in playbooks. Separate ad-hoc invocations do not necessarily retain facts; debug can display inventory variables without gathering facts. Do not print secrets.

## 15\. Idempotency and results

|Result|Meaning|
|-|-|
|SUCCESS / ok|Operation succeeded|
|CHANGED|Module reports a change|
|FAILED|Task failed|
|UNREACHABLE|Connection/authentication failure|
|SKIPPED|Task not executed (e.g. condition or check-mode limitation)|

`rc=0` means a command exited successfully. `command` and `shell` commonly report changed even for read-only commands because they cannot infer side effects. Playbooks can use `changed\_when: false` for known read-only tasks. Dedicated modules generally converge on desired state; restart and touch are examples that may change on every run.

```bash
ansible all -m package -a 'name=tree state=present' -i inventory.ini
ansible all -m package -a 'name=tree state=present' -i inventory.ini
ansible all -m file -a 'path=/opt/devops state=directory mode=0755' -i inventory.ini --check --diff
```

Expected second package run: changed false if already installed. Check mode is a prediction, not a guarantee; not every module supports it. Diff may expose secrets.

## 16\. Documentation and troubleshooting

```bash
ansible-doc -l
ansible-doc apt
ansible-doc dnf
ansible-doc package
ansible-doc service
ansible-doc file
ansible-doc copy
ansible-doc user
ansible-doc -s copy
ansible --help
ansible-config dump --only-changed
ansible all -m ping -i inventory.ini -vvv
```

Prefer fully qualified collection names (FQCN), e.g. `ansible.builtin.copy`, in shared automation to avoid ambiguity.

|Problem|Check / solution|
|-|-|
|No hosts matched|Check inventory path, aliases, graph and host pattern|
|SSH permission denied|Test SSH as ansible; check key, authorized\_keys and permissions|
|Connection timeout|Verify IP, bridged networking, SSH service and firewall|
|Missing sudo password|Use `-K` or approved sudo policy|
|Python not found|Install Python using administrator access or raw bootstrap|
|Interpreter warning|Inspect detected interpreter; configure only if necessary|
|APT/DNF mismatch|Use correct group/module or generic package|
|Package unavailable|Check repositories, package names and metadata|
|Service failed|Inspect `systemctl status` and `journalctl -u nginx` on target|
|Shell quoting error|Protect remote pipes and regex with outer single quotes|
|Root SSH denied|Use automation account plus sudo; inspect SSH policy if necessary|

Official references: [Ansible documentation](https://docs.ansible.com/ansible/latest/), [Module index](https://docs.ansible.com/ansible/latest/collections/index_module.html), [Inventory guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html).

## 17\. Integrated practical lab

Run after confirming all intended hosts are reachable. This is an ad-hoc server onboarding exercise, not yet a playbook.

```bash
ansible all -m ping -i inventory.ini
ansible all -m setup -a 'filter=ansible\_os\_family' -i inventory.ini
ansible all -m package -a 'name=tree state=present' -i inventory.ini
ansible all -m package -a 'name=nginx state=present' -i inventory.ini
ansible all -m group -a 'name=devops state=present' -i inventory.ini
ansible all -m user -a 'name=deploy groups=devops append=yes create\_home=yes shell=/bin/bash state=present' -i inventory.ini
ansible all -m file -a 'path=/opt/devops state=directory owner=deploy group=devops mode=0755' -i inventory.ini
ansible all -m copy -a "content='Managed by Ansible' dest=/opt/devops/info.txt owner=deploy group=devops mode=0644" -i inventory.ini
ansible all -m service -a 'name=nginx state=started enabled=yes' -i inventory.ini
ansible all -m command -a 'systemctl is-active nginx' -i inventory.ini
ansible all -m command -a 'id deploy' -i inventory.ini
ansible all -m command -a 'cat /opt/devops/info.txt' -i inventory.ini
ansible all -m command -a 'curl -fsS http://localhost/' -i inventory.ini
```

Install curl first if missing. Expected: pong, correct OS families, nginx active, deploy member of devops, expected file content, and HTTP response. Rerun desired-state operations to verify idempotency. Do not expose nginx publicly without reviewing network policy.

## 18\. Cheat sheet and completion checklist

|Module|Purpose|
|-|-|
|ping|Ansible connectivity|
|command / shell|Execute commands / shell expressions|
|raw / script|Bootstrap / execute local script remotely|
|apt / dnf / package|Package management|
|service / systemd\_service|Service management|
|file|Files, directories, permissions|
|copy / fetch|Transfer files|
|user / group|Account management|
|setup / debug|Facts and diagnostics|



