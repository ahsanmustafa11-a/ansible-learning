# Phase 2 — Ansible Playbooks and YAML

## Table of Contents

- [1. Introduction to Ansible Playbooks](#1-introduction-to-ansible-playbooks)
- [2. Ad-hoc Commands vs Playbooks](#2-ad-hoc-commands-vs-playbooks)
- [3. Lab Environment and Project Structure](#3-lab-environment-and-project-structure)
- [4. Playbook Structure and Anatomy](#4-playbook-structure-and-anatomy)
- [5. Plays, Tasks and Modules](#5-plays-tasks-and-modules)
- [6. Package Management in Playbooks](#6-package-management-in-playbooks)
- [7. Host Targeting and Execution](#7-host-targeting-and-execution)
- [8. Privilege Escalation](#8-privilege-escalation)
- [9. Multiple Tasks and Multiple Plays](#9-multiple-tasks-and-multiple-plays)
- [10. Playbook Execution Commands](#10-playbook-execution-commands)
- [11. Syntax Checking](#11-syntax-checking)
- [12. Check Mode and Diff Mode](#12-check-mode-and-diff-mode)
- [13. Idempotency](#13-idempotency)
- [14. Execution Results and Return Codes](#14-execution-results-and-return-codes)
- [15. Error Handling](#15-error-handling)
- [16. Practical Playbook Examples](#16-practical-playbook-examples)
- [17. Production Best Practices](#17-production-best-practices)
- [18. Cheat Sheet](#18-cheat-sheet)

---

## 1. Introduction to Ansible Playbooks

An Ansible playbook is a YAML file containing one or more plays that define an automation workflow for managed nodes.

Playbooks allow DevOps engineers to combine multiple administrative operations into a reusable, version-controlled automation file.

### Common Use Cases

- Linux server configuration
- Package installation and management
- Application deployment
- Service management
- User and group management
- Configuration file deployment
- Infrastructure provisioning
- Security configuration
- CI/CD automation
- Server maintenance and patching

### Playbook Hierarchy

```text
Playbook
├── Play 1
│   ├── Hosts
│   ├── Variables
│   ├── Tasks
│   │   ├── Task 1
│   │   │   ├── Module
│   │   │   └── Arguments
│   │   ├── Task 2
│   │   └── Task 3
│   └── Handlers
│
└── Play 2
    ├── Hosts
    └── Tasks
```

### Playbook Architecture

```mermaid
flowchart TD
    A[Ansible Control Node] --> B[Ansible Playbook]
    B --> C[Play 1]
    B --> D[Play 2]
    C --> E[Web Servers]
    D --> F[Database Servers]
    E --> G[Install Packages]
    E --> H[Configure Services]
    F --> I[Install Database]
    F --> J[Configure Database]
```

---

## 2. Ad-hoc Commands vs Playbooks

| Feature | Ad-hoc Commands | Playbooks |
| --- | --- | --- |
| Format | Command line | YAML file |
| Operations | Single module invocation | Multiple tasks |
| Reusability | Limited | High |
| Version Control | Less convenient | Git-friendly |
| Variables | Supported | Extensive support |
| Conditionals | Limited | Supported |
| Loops | Limited | Supported |
| Error Handling | Limited | Supported |
| Handlers | Not supported directly | Supported |
| CI/CD Integration | Possible | Preferred |
| Production Usage | Quick operations and troubleshooting | Repeatable automation |

### Ad-hoc Command

```bash
ansible all -m package -a "name=nginx state=present" -b
```

### Equivalent Playbook

```yaml
---
- name: Install Nginx
  hosts: all
  become: true

  tasks:
    - name: Install Nginx package
      ansible.builtin.package:
        name: nginx
        state: present
```

### Ad-hoc to Playbook Mapping

| Ad-hoc Command | Playbook Equivalent |
| --- | --- |
| `all` | `hosts: all` |
| `-b` | `become: true` |
| `-m package` | `ansible.builtin.package:` |
| `-a` | Module arguments |
| `name=nginx` | `name: nginx` |
| `state=present` | `state: present` |
| `ansible` | `ansible-playbook` |

---

## 3. Lab Environment and Project Structure

### Lab Architecture

| Machine | Operating System | Purpose | IP Address |
| --- | --- | --- | --- |
| Control Node | CentOS Stream 9 | Ansible execution | Control node IP |
| Managed Node 1 | Ubuntu 24.04 LTS | Debian-based server | 192.168.10.7 |
| Managed Node 2 | Kali Linux | Debian-based server | 192.168.10.20 |
| Managed Node 3 | CentOS Stream 9 | Red Hat-based server | 192.168.10.30 (Example) |

Replace the example CentOS managed node IP with its actual IP address before execution.

```mermaid
flowchart TD
    A[CentOS Control Node] -->|SSH| B[Ubuntu]
    A -->|SSH| C[Kali Linux]
    A -->|SSH| D[CentOS Managed Node]
    B --> E[APT]
    C --> F[APT]
    D --> G[DNF]
```

### Project Structure

```text
02-ansible-task-playbook/
├── ansible.cfg
├── inventory.ini
├── ping-module.yaml
├── pkgs-install.yaml
├── webserver.yaml
├── server-setup.yaml
├── verify.yaml
└── error-handling.yaml
```

### Inventory Configuration

File: `inventory.ini`

```ini
[debian_servers]
ubuntu ansible_host=192.168.10.7
kali ansible_host=192.168.10.20

[redhat_servers]
centos ansible_host=192.168.10.30

[servers:children]
debian_servers
redhat_servers

[servers:vars]
ansible_user=ansible
ansible_ssh_private_key_file=/root/.ssh/id_ed25519
ansible_become=yes
ansible_become_method=sudo
```

### Ansible Configuration

File: `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
roles_path = ./roles
interpreter_python = auto_silent
timeout = 30
forks = 10

[privilege_escalation]
become = False
```

The inventory variable `ansible_become=yes` takes precedence over the default privilege escalation setting in `ansible.cfg`.

### Verify Inventory and Connectivity

```bash
ansible --version

ansible-inventory --graph

ansible all --list-hosts

ansible all -m ping

ansible all -m command -a "whoami"
```

---

## 4. Playbook Structure and Anatomy

Ansible playbooks use YAML syntax. Indentation defines the relationship between plays, tasks, modules and module arguments.

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true
  gather_facts: true

  vars:
    package_name: nginx

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

    - name: Deploy web page
      ansible.builtin.copy:
        content: "Managed by Ansible\n"
        dest: /usr/share/nginx/html/index.html
        mode: '0644'
```

The destination path in this example is commonly used on Red Hat-based systems. Ubuntu and Kali may use a different default Nginx document root.

### Important Playbook Keywords

| Keyword | Description |
| --- | --- |
| `---` | YAML document start marker |
| `name` | Human-readable description of a play or task |
| `hosts` | Defines targeted inventory hosts or groups |
| `become` | Enables privilege escalation |
| `become_user` | Defines the user to execute tasks as |
| `become_method` | Defines the privilege escalation mechanism |
| `gather_facts` | Enables or disables system information collection |
| `vars` | Defines variables within a play |
| `vars_files` | Loads variables from external files |
| `tasks` | Defines the list of operations |
| `handlers` | Defines tasks triggered through notifications |
| `notify` | Notifies a handler when a task reports a change |
| `roles` | Includes reusable automation roles |
| `tags` | Labels tasks for selective execution |
| `register` | Stores the result of a task |
| `when` | Defines a conditional expression |
| `loop` | Repeats a task for multiple values |
| `environment` | Defines environment variables for task execution |
| `pre_tasks` | Tasks executed before roles and regular tasks |
| `post_tasks` | Tasks executed after regular tasks and their notified handlers |

### Basic YAML Requirements

- Use spaces instead of tabs for indentation.
- Maintain consistent indentation.
- Use `-` to represent list items.
- Use `key: value` for mappings.
- Quote permission modes, such as `'0755'`.
- Quote values beginning with Jinja2 expressions, such as `"{{ package_name }}"`.
- Use `true` and `false` for boolean values.

---

## 5. Plays, Tasks and Modules

### Play

A play defines which managed nodes should execute a collection of tasks.

```yaml
- name: Configure web servers
  hosts: servers
  become: true
```

### Task

A task represents an individual operation within a play.

```yaml
tasks:
  - name: Install Nginx
    ansible.builtin.package:
      name: nginx
      state: present
```

### Module

A module performs a specific automation operation.

Examples:

- `package` installs packages.
- `service` manages services.
- `file` manages files and directories.
- `copy` transfers files.
- `user` manages user accounts.

### Module Arguments

Arguments define how a module should perform its operation.

```yaml
- name: Create application directory
  ansible.builtin.file:
    path: /opt/application
    state: directory
    owner: root
    group: root
    mode: '0755'
```

| Argument | Purpose |
| --- | --- |
| `path` | Target directory or file |
| `state` | Desired state |
| `owner` | File or directory owner |
| `group` | File or directory group |
| `mode` | File or directory permissions |

### Short Module Name vs FQCN

FQCN stands for Fully Qualified Collection Name.

Short module name:

```yaml
- name: Create directory
  file:
    path: /opt/devops
    state: directory
```

Fully qualified module name:

```yaml
- name: Create directory
  ansible.builtin.file:
    path: /opt/devops
    state: directory
```

Both normally resolve to the same built-in module in this context.

FQCN is recommended because it:

- Avoids ambiguity between modules from different collections.
- Improves readability and maintainability.
- Explicitly identifies the module's collection.
- Follows recommended Ansible coding practices.

### Common DevOps Modules

| Module | Production Usage |
| --- | --- |
| `ansible.builtin.ping` | Verify Ansible connectivity |
| `ansible.builtin.package` | Cross-platform package management |
| `ansible.builtin.apt` | Debian-based package management |
| `ansible.builtin.dnf` | Red Hat-based package management |
| `ansible.builtin.service` | Manage services |
| `ansible.builtin.systemd_service` | Manage systemd units |
| `ansible.builtin.file` | Manage files, directories and permissions |
| `ansible.builtin.copy` | Deploy static configuration files |
| `ansible.builtin.fetch` | Retrieve files from managed nodes |
| `ansible.builtin.template` | Deploy dynamic configuration files |
| `ansible.builtin.user` | Manage user accounts |
| `ansible.builtin.group` | Manage Linux groups |
| `ansible.builtin.command` | Execute commands without shell processing |
| `ansible.builtin.shell` | Execute commands requiring shell features |
| `ansible.builtin.script` | Transfer and execute local scripts |
| `ansible.builtin.raw` | Execute commands without remote Python |
| `ansible.builtin.debug` | Display variables and messages |
| `ansible.builtin.setup` | Gather system information |
| `ansible.builtin.git` | Clone and update Git repositories |
| `ansible.builtin.get_url` | Download files and binaries |
| `ansible.builtin.unarchive` | Extract archives |
| `ansible.builtin.uri` | Execute HTTP requests and health checks |
| `ansible.builtin.lineinfile` | Manage individual configuration lines |
| `ansible.builtin.blockinfile` | Manage blocks of configuration |
| `ansible.builtin.stat` | Retrieve file and directory information |
| `ansible.builtin.assert` | Validate conditions |
| `ansible.builtin.fail` | Explicitly fail a task |

### Module Documentation

```bash
# List available modules
ansible-doc -l

# Read module documentation
ansible-doc package
ansible-doc apt
ansible-doc dnf
ansible-doc service
ansible-doc file
ansible-doc copy

# Display module argument snippets
ansible-doc -s package
ansible-doc -s copy
```

Official module documentation:

https://docs.ansible.com/ansible/latest/collections/index_module.html

---

## 6. Package Management in Playbooks

Ansible provides both generic and package-manager-specific modules.

### Package vs APT vs DNF

| Feature | package | apt | dnf |
| --- | --- | --- | --- |
| Module Type | Generic | Package-manager-specific | Package-manager-specific |
| Ubuntu | Supported | Supported | Not normally used |
| Debian | Supported | Supported | Not normally used |
| Kali Linux | Supported | Supported | Not normally used |
| CentOS Stream | Supported | Not normally used | Supported |
| RHEL | Supported | Not normally used | Supported |
| Fedora | Supported | Not normally used | Supported |
| Automatic Package Manager Detection | Yes | No | No |
| Package Installation | Yes | Yes | Yes |
| Package Removal | Yes | Yes | Yes |
| Package Updates | Supported by backend | Yes | Yes |
| Package Manager-Specific Features | Limited portability | APT-specific | DNF-specific |
| Cross-platform Automation | Preferred | No | No |

### Generic Package Module Architecture

```mermaid
flowchart TD
    A[ansible.builtin.package] --> B[Detect Package Manager]
    B --> C[Ubuntu]
    B --> D[Kali Linux]
    B --> E[CentOS]
    C --> F[APT]
    D --> F
    E --> G[DNF]
```

### Generic Package Module

```yaml
- name: Install common packages
  ansible.builtin.package:
    name:
      - nginx
      - curl
      - git
      - tree
    state: present
```

The `package` module automatically detects the package manager available on each managed node.

It does not require separate APT and DNF tasks when the package names and desired operations are compatible across operating systems.

### APT Module

```yaml
- name: Install packages on Debian-based servers
  ansible.builtin.apt:
    name:
      - nginx
      - curl
      - git
    state: present
    update_cache: true
    cache_valid_time: 3600
```

| Argument | Description |
| --- | --- |
| `name` | Package name or list of packages |
| `state: present` | Ensure packages are installed |
| `update_cache: true` | Refresh APT package metadata |
| `cache_valid_time: 3600` | Refresh the cache when it is older than 3600 seconds |
| `state: absent` | Remove packages |
| `state: latest` | Install or update packages to their latest available versions |

### DNF Module

```yaml
- name: Install packages on Red Hat-based servers
  ansible.builtin.dnf:
    name:
      - nginx
      - curl
      - git
    state: present
    update_cache: true
```

DNF-specific repository example:

```yaml
- name: Install Nginx using a specific repository
  ansible.builtin.dnf:
    name: nginx
    state: present
    enablerepo: appstream
```

The specified repository must exist on the managed node.

### Common Package States

| State | Description |
| --- | --- |
| `present` | Ensure a package is installed |
| `absent` | Ensure a package is removed |
| `latest` | Install or update to the latest available version, where supported |

### Package Names Across Operating Systems

The generic `package` module detects the package manager but does not translate package names.

| Software | Ubuntu / Debian | CentOS / RHEL |
| --- | --- | --- |
| Nginx | nginx | nginx |
| Apache | apache2 | httpd |
| Git | git | git |
| Curl | curl | curl |
| SSH Server | openssh-server | openssh-server |
| DNS Utilities | dnsutils | bind-utils |
| Build Tools | build-essential | gcc, make, etc. |

Package availability depends on the operating system version and enabled repositories.

### Installing Packages Using Variables

File: `pkgs-install.yaml`

```yaml
---
- name: Configure Web Server
  hosts: servers
  become: true
  gather_facts: true

  vars:
    package_names:
      - nginx
      - tree
      - curl
      - git

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: "{{ package_names }}"
        state: present
```

Execute:

```bash
ansible-playbook pkgs-install.yaml
```

### Installing Packages Using a Loop

```yaml
- name: Install packages using a loop
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - tree
    - curl
    - git
```

Using a variable with a loop:

```yaml
vars:
  package_names:
    - nginx
    - tree
    - curl
    - git

tasks:
  - name: Install packages using a loop
    ansible.builtin.package:
      name: "{{ item }}"
      state: present
    loop: "{{ package_names }}"
```

### Package List vs Loop

| Package List | Loop |
| --- | --- |
| Passes multiple packages to one module invocation | Executes the module separately for each item |
| Generally more efficient | May perform multiple package transactions |
| Preferred for common package installation | Useful when individual item processing is required |
| Simpler output | Individual item results |

Passing a list through a variable is not the same as using an Ansible loop.

### Package Module Selection

| Requirement | Recommended Module |
| --- | --- |
| Install common packages on mixed Linux servers | package |
| Manage Ubuntu-specific package operations | apt |
| Manage CentOS-specific package operations | dnf |
| Refresh APT package metadata | apt |
| Manage DNF repositories during installation | dnf |
| Create reusable cross-platform playbooks | package |
| Use package-manager-specific functionality | apt or dnf |

---

## 7. Host Targeting and Execution

Host targeting determines which managed nodes execute a playbook.

### Host Patterns

| Host Pattern | Description |
| --- | --- |
| `all` | All inventory hosts |
| `servers` | Hosts belonging to the servers group |
| `ubuntu` | Only the Ubuntu inventory host |
| `kali` | Only the Kali inventory host |
| `centos` | Only the CentOS inventory host |
| `debian_servers` | Ubuntu and Kali |
| `redhat_servers` | CentOS |
| `ubuntu:kali` | Ubuntu and Kali |
| `all:!kali` | All hosts except Kali |
| `servers:&debian_servers` | Hosts belonging to both groups |
| `servers:!redhat_servers` | Servers excluding Red Hat hosts |
| `ungrouped` | Hosts without explicit group membership |

### Target All Hosts

```yaml
---
- name: Configure all servers
  hosts: all
  become: true

  tasks:
    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present
```

### Target Specific Group

```yaml
---
- name: Configure Debian servers
  hosts: debian_servers
  become: true

  tasks:
    - name: Install Git
      ansible.builtin.apt:
        name: git
        state: present
```

### Exclude Specific Hosts

```yaml
---
- name: Configure selected servers
  hosts: "servers:!redhat_servers"
  become: true

  tasks:
    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present
```

### Limit Playbook Execution

The `--limit` option restricts playbook execution without modifying the playbook.

```bash
# Execute against all hosts targeted by the playbook
ansible-playbook pkgs-install.yaml

# Execute only on Ubuntu
ansible-playbook pkgs-install.yaml --limit ubuntu

# Execute only on Kali
ansible-playbook pkgs-install.yaml --limit kali

# Execute only on CentOS
ansible-playbook pkgs-install.yaml --limit centos

# Execute on Debian-based servers
ansible-playbook pkgs-install.yaml --limit debian_servers

# Execute on Red Hat-based servers
ansible-playbook pkgs-install.yaml --limit redhat_servers

# Execute on multiple hosts
ansible-playbook pkgs-install.yaml --limit 'ubuntu:kali'

# Exclude Kali
ansible-playbook pkgs-install.yaml --limit 'all:!kali'

# Preview targeted hosts
ansible-playbook pkgs-install.yaml --limit ubuntu --list-hosts
```

The `--limit` option can only restrict hosts already targeted by a play. It cannot add hosts outside the play's host pattern.

### Production Usage

- Deploy changes to development before production.
- Target a specific application server.
- Troubleshoot individual managed nodes.
- Exclude servers undergoing maintenance.
- Validate changes on a limited number of servers.
- Reduce the impact of incorrect configuration changes.

---

## 8. Privilege Escalation

Privilege escalation allows Ansible to execute tasks with elevated permissions.

Ansible normally connects using a non-root SSH account and uses `sudo` to execute administrative operations.

```mermaid
flowchart TD
    A[Ansible Control Node] -->|SSH| B[Remote User: ansible]
    B -->|sudo / become| C[Effective User: root]
    C --> D[Execute Administrative Task]
```

### Privilege Escalation Keywords

| Keyword | Description |
| --- | --- |
| `become` | Enables privilege escalation |
| `become_user` | Target execution user |
| `become_method` | Privilege escalation mechanism |
| `remote_user` | User used for the remote connection |
| `ansible_user` | Inventory variable defining the connection user |
| `ansible_become` | Inventory variable enabling privilege escalation |
| `ansible_become_user` | Inventory variable defining the escalation user |
| `ansible_become_method` | Inventory variable defining the escalation mechanism |

### Inventory-Level Configuration

```ini
[servers:vars]
ansible_user=ansible
ansible_become=yes
ansible_become_method=sudo
ansible_become_user=root
```

### Configuration File Level

```ini
[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

### Play-Level Privilege Escalation

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

All tasks normally inherit the play-level privilege escalation setting.

### Task-Level Privilege Escalation

```yaml
---
- name: Configure servers
  hosts: servers
  become: false

  tasks:
    - name: Check connection user
      ansible.builtin.command: whoami
      changed_when: false

    - name: Install Nginx
      become: true
      ansible.builtin.package:
        name: nginx
        state: present
```

Task-level settings allow privilege escalation only where required.

For this example to work as intended, remove conflicting inventory variables such as `ansible_become=yes`.

### Execute as Another User

```yaml
- name: Check deployment user
  become: true
  become_user: deploy
  ansible.builtin.command: whoami
  changed_when: false
```

The target user must already exist.

### Command-Line Options

```bash
# Enable privilege escalation
ansible-playbook webserver.yaml -b

# Ask for sudo password
ansible-playbook webserver.yaml -b -K

# Ask for SSH password
ansible-playbook webserver.yaml -k

# Specify SSH connection user
ansible-playbook webserver.yaml -u ansible

# Specify privilege escalation user
ansible-playbook webserver.yaml -b --become-user root

# Explicitly disable privilege escalation using extra variables
ansible-playbook verify.yaml -e ansible_become=false
```

| Option | Description |
| --- | --- |
| `-b` | Enable privilege escalation |
| `-K` | Ask for privilege escalation password |
| `-k` | Ask for SSH connection password |
| `-u` | Specify remote connection user |
| `--become-user` | Specify privilege escalation user |
| `--become-method` | Specify privilege escalation mechanism |

### Verify Effective User

```bash
# Without privilege escalation
ansible all -m command -a "whoami" -e ansible_become=false

# With privilege escalation
ansible all -m command -a "whoami" -e ansible_become=true
```

Expected results:

```text
Without privilege escalation: ansible
With privilege escalation: root
```

### Important Considerations

Inventory connection variables can override playbook keywords and command-line options.

For example, `ansible_become=yes` in the inventory can override `become: false` in a play.

Direct root SSH access is not required when Ansible connects using a non-root user with appropriate sudo permissions.

---

## 9. Multiple Tasks and Multiple Plays

### Single Play with Multiple Tasks

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/devops
        state: directory
        mode: '0755'

    - name: Create application configuration
      ansible.builtin.copy:
        content: "Environment=Development\n"
        dest: /opt/devops/app.conf
        mode: '0644'
```

### Default Task Execution Flow

```mermaid
flowchart TD
    A[Start Play] --> B[Gather Facts]
    B --> C[Task 1: Install Nginx]
    C --> D[Task 2: Start Nginx]
    D --> E[Task 3: Create Directory]
    E --> F[Task 4: Deploy Configuration]
    F --> G[Execute Notified Handlers]
    G --> H[Play Recap]
```

Under the default `linear` strategy, Ansible normally completes each task across the active batch of hosts before proceeding to the next task.

### Multiple Plays in One Playbook

```yaml
---
- name: Configure Debian-based servers
  hosts: debian_servers
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true

    - name: Start Apache
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true

- name: Configure Red Hat-based servers
  hosts: redhat_servers
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

Plays execute in their defined order.

### Single Play vs Multiple Plays

| Single Play | Multiple Plays |
| --- | --- |
| One host pattern | Multiple host patterns |
| Common configuration | Different configurations |
| Multiple related tasks | Multiple groups of tasks |
| Suitable for similar servers | Suitable for different infrastructure components |

### Basic Handler Example

Handlers are special tasks that normally execute only when notified by a task reporting a change.

```yaml
---
- name: Configure Nginx
  hosts: servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy Nginx configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: 'nginx -t -c %s'
      notify: Restart Nginx

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

This example requires a valid local `nginx.conf` file compatible with the target operating system.

A handler defined without a corresponding notification will not execute automatically.

---

## 10. Playbook Execution Commands

### Basic Execution

```bash
# Execute a playbook
ansible-playbook webserver.yaml

# Specify inventory explicitly
ansible-playbook webserver.yaml -i inventory.ini

# Execute multiple playbook files
ansible-playbook pkgs-install.yaml webserver.yaml

# Execute on a specific host
ansible-playbook webserver.yaml --limit ubuntu
```

### List Hosts and Tasks

```bash
# Display targeted hosts
ansible-playbook webserver.yaml --list-hosts

# Display planned tasks
ansible-playbook webserver.yaml --list-tasks

# Display available tags
ansible-playbook webserver.yaml --list-tags
```

These commands display information without executing the playbook's tasks.

Dynamically included tasks may not appear in `--list-tasks` output.

### Interactive Execution

```bash
ansible-playbook webserver.yaml --step
```

The `--step` option asks for confirmation before executing each task.

### Start from a Specific Task

```bash
ansible-playbook webserver.yaml \
  --start-at-task "Start and enable Nginx"
```

The task name must match the name defined in the playbook.

Starting from a specific task can skip earlier tasks that install dependencies or prepare the environment.

This option does not work with tasks inside dynamically included content.

### Verbose Execution

```bash
ansible-playbook webserver.yaml -v

ansible-playbook webserver.yaml -vv

ansible-playbook webserver.yaml -vvv

ansible-playbook webserver.yaml -vvvv
```

| Option | Description |
| --- | --- |
| `-v` | Verbose output |
| `-vv` | More detailed task information |
| `-vvv` | Detailed execution and connection information |
| `-vvvv` | Extensive debugging information |

Verbose output can expose sensitive information. Use it carefully in shared CI/CD logs.

### Extra Variables

```bash
ansible-playbook webserver.yaml -e "environment=development"
```

Multiple variables:

```bash
ansible-playbook webserver.yaml \
  -e "environment=development package_name=nginx"
```

Load variables from a file:

```bash
ansible-playbook webserver.yaml -e @variables.yaml
```

Extra variables override most other variable sources.

Values supplied using `key=value` syntax are generally interpreted as strings. Use JSON or YAML when specific data types are required.

### Parallel Execution — Forks

Forks define the maximum number of worker processes Ansible can use to execute tasks across managed nodes.

```bash
ansible-playbook webserver.yaml -f 10
```

Configure forks in `ansible.cfg`:

```ini
[defaults]
forks = 10
```

The default number of forks is normally 5.

Increasing forks can improve execution speed across large inventories, but it also increases resource consumption and concurrent load on infrastructure.

### Execution Options

| Option | Description |
| --- | --- |
| `-i` | Specify inventory |
| `--limit` | Restrict targeted hosts |
| `--list-hosts` | List targeted hosts |
| `--list-tasks` | List planned tasks |
| `--list-tags` | List available tags |
| `--syntax-check` | Validate playbook syntax |
| `--check` | Simulate supported changes |
| `--diff` | Display configuration differences |
| `--step` | Interactive task execution |
| `--start-at-task` | Start from a named task |
| `-e` | Pass extra variables |
| `-f` | Configure forks |
| `-b` | Enable privilege escalation |
| `-K` | Ask for privilege escalation password |
| `-k` | Ask for SSH password |
| `-u` | Specify connection user |
| `-v` | Enable verbose output |

---

## 11. Syntax Checking

Syntax checking validates the playbook structure without executing its tasks.

```bash
ansible-playbook webserver.yaml --syntax-check
```

Expected output:

```text
playbook: webserver.yaml
```

### Syntax Checking Can Identify

- Invalid YAML syntax.
- Incorrect indentation.
- Invalid playbook structure.
- Certain invalid task definitions.
- Unresolvable module or action names.

### Syntax Checking Cannot Guarantee

- SSH connectivity.
- Package availability.
- Correct runtime variable values.
- Service availability.
- Valid runtime module arguments.
- Successful application deployment.

Syntax checking is validation, not execution testing.

### Recommended Validation Commands

```bash
ansible-playbook webserver.yaml --syntax-check

ansible-playbook webserver.yaml --list-hosts

ansible-playbook webserver.yaml --list-tasks
```

---

## 12. Check Mode and Diff Mode

Check mode and diff mode help review proposed configuration changes before production execution.

### Check Mode

Check mode attempts to predict changes without applying them.

```bash
ansible-playbook webserver.yaml --check
```

Short form:

```bash
ansible-playbook webserver.yaml -C
```

### Diff Mode

Diff mode displays before-and-after differences for modules that support it.

```bash
ansible-playbook webserver.yaml --diff
```

Short form:

```bash
ansible-playbook webserver.yaml -D
```

Diff mode alone does not prevent changes.

### Check and Diff Together

```bash
ansible-playbook webserver.yaml --check --diff
```

Short form:

```bash
ansible-playbook webserver.yaml -CD
```

Limit the preview to a specific host:

```bash
ansible-playbook webserver.yaml \
  --check --diff --limit ubuntu
```

### Execution Mode Comparison

| Execution Mode | Applies Changes | Displays Differences |
| --- | --- | --- |
| Normal execution | Yes, when required | Not normally |
| `--check` | Normally no | Limited |
| `--diff` | Yes, when required | Yes, for supported modules |
| `--check --diff` | Normally no | Yes, for supported modules |

### Practical Example

Existing configuration:

```ini
Environment=Development
```

Updated playbook task:

```yaml
- name: Update application configuration
  ansible.builtin.copy:
    content: "Environment=Production\n"
    dest: /opt/devops/app.conf
    mode: '0644'
```

Preview changes:

```bash
ansible-playbook webserver.yaml \
  --check --diff --limit ubuntu
```

Expected difference:

```diff
--- before: /opt/devops/app.conf
+++ after: proposed configuration

-Environment=Development
+Environment=Production
```

Apply changes:

```bash
ansible-playbook webserver.yaml --limit ubuntu
```

### Task-Level Check Mode

Force a task to run in check mode:

```yaml
- name: Preview package installation
  ansible.builtin.package:
    name: nginx
    state: present
  check_mode: true
```

Force a read-only command to execute even during check mode:

```yaml
- name: Check Nginx service status
  ansible.builtin.command: systemctl is-active nginx
  check_mode: false
  changed_when: false
```

A task with `check_mode: false` executes normally even when the playbook is run using `--check`.

### Disable Diff for Sensitive Tasks

```yaml
- name: Deploy sensitive configuration
  ansible.builtin.copy:
    src: secret.conf
    dest: /etc/application/secret.conf
    mode: '0600'
  diff: false
  no_log: true
```

The source file and destination directory must exist.

### Limitations

- Not every module supports check mode.
- Tasks depending on earlier simulated changes may fail or be skipped.
- Check mode cannot guarantee successful production execution.
- Tasks using `check_mode: false` can still modify managed nodes.
- Diff output may expose sensitive configuration values.

---

## 13. Idempotency

Idempotency ensures that repeated automation executions maintain the desired system state without making unnecessary changes.

### Example

```yaml
- name: Install Nginx
  ansible.builtin.package:
    name: nginx
    state: present
```

First execution when Nginx is missing:

```text
changed: [ubuntu]
```

Second execution when Nginx is already installed:

```text
ok: [ubuntu]
```

### Idempotent vs Non-idempotent Operations

| Operation | Normally Idempotent |
| --- | --- |
| package with state present | Yes |
| package with state absent | Yes |
| file with state directory | Yes |
| copy with unchanged content | Yes |
| user with state present | Yes |
| group with state present | Yes |
| service with state started | Yes |
| service with state stopped | Yes |
| service with state restarted | No |
| service with state reloaded | No |
| file with state touch | No, by default |
| command | Not automatically |
| shell | Not automatically |

### Read-Only Commands

The `command` and `shell` modules normally report changed when they execute successfully because they cannot automatically determine whether a command modified the system.

```yaml
- name: Check Nginx service status
  ansible.builtin.command: systemctl is-active nginx
  changed_when: false
```

`changed_when: false` prevents a task from reporting a change.

It does not prevent the command from modifying the system.

### Prevent Repeated Command Execution

Use the `creates` argument:

```yaml
- name: Extract application archive
  ansible.builtin.command: tar -xf /tmp/app.tar -C /opt/application
  args:
    creates: /opt/application/app.py
```

The command is skipped when the specified file already exists.

The archive and destination directory must exist before this task executes.

### Using removes

```yaml
- name: Remove temporary file
  ansible.builtin.command: rm /tmp/application.tmp
  args:
    removes: /tmp/application.tmp
```

The command executes only when the specified file exists.

The dedicated `file` module is preferable for removing files:

```yaml
- name: Remove temporary file
  ansible.builtin.file:
    path: /tmp/application.tmp
    state: absent
```

### Verify Idempotency

```bash
# First execution
ansible-playbook pkgs-install.yaml

# Second execution
ansible-playbook pkgs-install.yaml
```

Example output when the desired state already exists:

```text
PLAY RECAP

kali   : ok=2 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
ubuntu : ok=2 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

A second execution reporting `changed=0` is a useful indication that the playbook maintains the desired state.

It does not independently prove that every operation is idempotent or correctly implemented.

---

## 14. Execution Results and Return Codes

### Playbook Execution Flow

```mermaid
flowchart TD
    A[Execute ansible-playbook] --> B[Load ansible.cfg]
    B --> C[Load Inventory]
    C --> D[Parse YAML]
    D --> E[Connect to Managed Nodes]
    E --> F[Gather Facts if Enabled]
    F --> G[Execute Tasks]
    G --> H[Execute Notified Handlers]
    H --> I[Display Play Recap]
```

### Play Recap Status

| Status | Description |
| --- | --- |
| `ok` | Number of successful tasks, including changed tasks |
| `changed` | Number of tasks reporting changes |
| `unreachable` | Number of connection failures |
| `failed` | Number of unhandled failed tasks |
| `skipped` | Number of skipped tasks |
| `rescued` | Number of failures handled by rescue blocks |
| `ignored` | Number of failures explicitly ignored |

### Example Play Recap

```text
PLAY RECAP

kali   : ok=5 changed=2 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
ubuntu : ok=5 changed=2 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

### Linux Command Return Codes

| Return Code | Common Meaning |
| --- | --- |
| `0` | Successful execution |
| `1` | General failure or command-specific result |
| `2` | Incorrect usage or command-specific error |
| `126` | Command found but cannot be executed |
| `127` | Command not found |

Return code meanings depend on the underlying command.

For example, `grep` returns:

| Return Code | Meaning |
| --- | --- |
| `0` | Matching text found |
| `1` | No matching text found |
| `2` | An error occurred |

### Capture Command Results Using register

```yaml
---
- name: Verify web servers
  hosts: servers
  become: true

  tasks:
    - name: Check Nginx service status
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display complete result
      ansible.builtin.debug:
        var: nginx_status
```

### Display Specific Output

```yaml
- name: Display Nginx status
  ansible.builtin.debug:
    msg: "Nginx status is {{ nginx_status.stdout }}"
```

### Registered Result Fields

| Field | Description |
| --- | --- |
| `nginx_status.rc` | Command return code |
| `nginx_status.stdout` | Standard output |
| `nginx_status.stderr` | Standard error |
| `nginx_status.stdout_lines` | Standard output as a list |
| `nginx_status.stderr_lines` | Standard error as a list |
| `nginx_status.changed` | Whether the task reported a change |
| `nginx_status.failed` | Whether the task failed |
| `nginx_status.msg` | Additional module message, when available |

Available result fields depend on the module being used.

### Ansible Playbook Exit Status

The playbook process returns an exit status to the control node.

```bash
ansible-playbook webserver.yaml

echo $?
```

An exit status of `0` normally indicates successful playbook execution.

A non-zero exit status indicates an execution error, failure or another unsuccessful outcome.

CI/CD pipelines use these exit statuses to determine whether automation stages should continue or fail.

---

## 15. Error Handling

Error handling controls how Ansible responds when tasks fail, commands return unexpected results or managed nodes become unreachable.

### Default Failure Behavior

By default:

- Ansible marks a failed task as failed.
- Subsequent tasks normally stop executing on the failed host.
- Other healthy hosts can continue executing.
- Unreachable hosts are normally removed from the active host list.
- Notified handlers normally do not run on a host that subsequently fails.

### Error Handling Keywords

| Keyword | Description |
| --- | --- |
| `ignore_errors` | Continue execution after a task reports failure |
| `ignore_unreachable` | Continue attempting tasks after an unreachable result |
| `failed_when` | Define custom task failure conditions |
| `changed_when` | Define custom task change conditions |
| `register` | Capture task execution results |
| `block` | Group related tasks |
| `rescue` | Execute recovery tasks after a task failure |
| `always` | Execute cleanup or reporting tasks after block and rescue |
| `any_errors_fatal` | Stop the play across hosts after a fatal task failure |
| `max_fail_percentage` | Abort a play when the allowed host failure percentage is exceeded |
| `force_handlers` | Run notified handlers despite subsequent task failures, where possible |
| `until` | Retry until a condition is satisfied |
| `retries` | Configure retry attempts |
| `delay` | Configure delay between retry attempts |
| `no_log` | Suppress sensitive task output |

### 15.1 ignore_errors

Allows execution to continue when a task reports a failure.

```yaml
---
- name: Demonstrate error handling
  hosts: servers

  tasks:
    - name: Execute a command that fails
      ansible.builtin.command: /bin/false
      ignore_errors: true

    - name: Continue execution
      ansible.builtin.debug:
        msg: "Execution continued after the failed task"
```

Without `ignore_errors`, the next task would normally not execute on the failed host.

`ignore_errors` does not handle every type of error. It does not normally ignore syntax errors, undefined variables or unreachable hosts.

Production usage:

- Optional operations.
- Non-critical verification tasks.
- Operations where failure is explicitly acceptable.

Avoid using `ignore_errors: true` for critical installation or deployment tasks because it can hide real problems.

### 15.2 ignore_unreachable

Handles unreachable host results separately from normal task failures.

```yaml
- name: Check managed node connectivity
  ansible.builtin.ping:
  ignore_unreachable: true
```

Ansible continues attempting subsequent tasks on the host.

This does not repair the underlying connectivity problem.

### 15.3 failed_when

Defines custom conditions that determine whether a task should fail.

```yaml
- name: Check application configuration
  ansible.builtin.command: grep -q "Environment=Development" /opt/devops/app.conf
  register: config_result
  changed_when: false
  failed_when: config_result.rc != 0
```

The task fails when the command returns a non-zero return code.

### Accept Expected Non-Zero Return Codes

```yaml
- name: Search for optional configuration
  ansible.builtin.command: grep -q "DEBUG=true" /opt/devops/app.conf
  register: search_result
  changed_when: false
  failed_when: search_result.rc not in [0, 1]
```

In this example:

- Return code 0 means the text exists.
- Return code 1 means the text does not exist.
- Other return codes are treated as failures.

This is preferable to ignoring all errors.

### Multiple Failure Conditions

```yaml
- name: Check application health
  ansible.builtin.command: /opt/application/healthcheck.sh
  register: health_result
  changed_when: false
  failed_when: health_result.rc != 0 or "ERROR" in health_result.stdout
```

The task fails when either condition is true.

When multiple conditions are written as a YAML list, Ansible combines them using implicit AND logic.

```yaml
failed_when:
  - health_result.rc != 0
  - "'ERROR' in health_result.stdout"
```

The list example fails only when both conditions are true.

### 15.4 changed_when

Controls whether a task reports a changed state.

```yaml
- name: Check server uptime
  ansible.builtin.command: uptime
  changed_when: false
```

Conditional change reporting:

```yaml
- name: Execute application configuration script
  ansible.builtin.command: /opt/application/configure.sh
  register: configure_result
  changed_when: "'UPDATED' in configure_result.stdout"
```

The task reports changed only when the script output contains `UPDATED`.

This assumes the script reliably reports when it makes changes.

### 15.5 block, rescue and always

These keywords provide structured error handling.

| Keyword | Purpose |
| --- | --- |
| `block` | Execute a group of related tasks |
| `rescue` | Execute recovery tasks if a task in the block fails |
| `always` | Execute reporting or cleanup tasks after block and rescue |

```mermaid
flowchart TD
    A[Start] --> B[Execute Block]
    B --> C{Task Failed?}
    C -->|No| E[Always]
    C -->|Yes| D[Rescue]
    D --> E
    E --> F[Continue or Fail Based on Result]
```

### Basic Example

```yaml
---
- name: Demonstrate structured error handling
  hosts: servers

  tasks:
    - name: Execute application operation
      block:
        - name: Execute main operation
          ansible.builtin.command: /bin/false

      rescue:
        - name: Display recovery message
          ansible.builtin.debug:
            msg: "Main operation failed"

      always:
        - name: Display final message
          ansible.builtin.debug:
            msg: "Operation finished"
```

### Practical Configuration Validation and Recovery

```yaml
---
- name: Safely configure Nginx
  hosts: servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy and validate configuration
      block:
        - name: Back up existing configuration
          ansible.builtin.copy:
            src: /etc/nginx/nginx.conf
            dest: /etc/nginx/nginx.conf.predeploy
            remote_src: true
            mode: preserve

        - name: Deploy new configuration
          ansible.builtin.copy:
            src: nginx.conf
            dest: /etc/nginx/nginx.conf
            mode: '0644'
            validate: 'nginx -t -c %s'

        - name: Reload Nginx
          ansible.builtin.service:
            name: nginx
            state: reloaded

      rescue:
        - name: Restore previous configuration
          ansible.builtin.copy:
            src: /etc/nginx/nginx.conf.predeploy
            dest: /etc/nginx/nginx.conf
            remote_src: true
            mode: preserve

        - name: Restart Nginx with previous configuration
          ansible.builtin.service:
            name: nginx
            state: restarted

        - name: Report deployment failure
          ansible.builtin.fail:
            msg: "Deployment failed. Previous configuration restored."

      always:
        - name: Display deployment attempt result
          ansible.builtin.debug:
            msg: "Nginx configuration deployment attempt finished"
```

This example assumes:

- Nginx is installed and has an existing configuration.
- A compatible local `nginx.conf` file exists.
- The backup operation succeeds before deployment.
- The previous configuration is valid.

For production rollback workflows, verify backup creation and use versioned backups before attempting restoration.

A successful rescue normally allows the play to continue. Using `fail` inside rescue explicitly reports the deployment as failed after recovery.

Invalid task definitions and unreachable hosts do not normally trigger block recovery sections.

### 15.6 Retry Failed Operations

Retries are useful when a service or application requires time to become available.

```yaml
- name: Wait for Nginx to become active
  ansible.builtin.command: systemctl is-active nginx
  register: nginx_status
  changed_when: false
  until: nginx_status.rc == 0
  retries: 5
  delay: 10
```

| Keyword | Description |
| --- | --- |
| `register` | Capture the task result |
| `until` | Condition required for success |
| `retries` | Configure retry attempts |
| `delay` | Wait time in seconds between retries |

### HTTP Health Check

```yaml
- name: Verify application health
  ansible.builtin.uri:
    url: http://localhost:80/
    method: GET
    status_code: 200
  register: health_check
  until: health_check.status | default(0) == 200
  retries: 5
  delay: 10
```

The URL is accessed from the managed node because the module executes there.

### 15.7 Explicit Task Failure

The `fail` module intentionally stops execution on a host when a required condition is not satisfied.

```yaml
- name: Verify supported operating system
  ansible.builtin.fail:
    msg: "Unsupported operating system"
  when: ansible_facts['os_family'] not in ['Debian', 'RedHat']
```

Fact gathering must be enabled for this example.

### 15.8 Assert Module

The `assert` module validates one or more conditions.

```yaml
- name: Validate server requirements
  ansible.builtin.assert:
    that:
      - ansible_facts['memtotal_mb'] >= 1024
      - ansible_facts['processor_vcpus'] >= 1
    fail_msg: "Server does not meet minimum requirements"
    success_msg: "Server requirements validated"
```

Production usage:

- Validate infrastructure requirements.
- Verify required variables.
- Validate supported operating systems.
- Prevent deployment to incorrectly configured servers.

### 15.9 Stop Execution Across All Hosts

```yaml
---
- name: Critical infrastructure configuration
  hosts: servers
  become: true
  any_errors_fatal: true

  tasks:
    - name: Install required package
      ansible.builtin.package:
        name: nginx
        state: present
```

With `any_errors_fatal: true`, a fatal task failure can stop the play across all hosts after the current batch completes the failing task.

This is useful when infrastructure components depend on each other and partial execution is unacceptable.

### 15.10 Maximum Failure Percentage

```yaml
---
- name: Configure application servers
  hosts: servers
  become: true
  max_fail_percentage: 25

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: nginx
        state: present
```

The play is aborted when the percentage of failed hosts exceeds the configured threshold.

The percentage must be exceeded, not merely reached.

When using serial execution, the threshold applies to each batch.

### 15.11 Force Handlers

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true
  force_handlers: true

  tasks:
    - name: Deploy configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: 'nginx -t -c %s'
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Normally, a later task failure can prevent a notified handler from executing on that host.

`force_handlers: true` allows notified handlers to execute despite subsequent task failures, where possible.

An unreachable host may still prevent handler execution.

Command-line equivalent:

```bash
ansible-playbook webserver.yaml --force-handlers
```

### Error Handling Selection

| Requirement | Recommended Approach |
| --- | --- |
| Continue after an acceptable failure | ignore_errors |
| Continue after unreachable result | ignore_unreachable |
| Accept specific command return codes | failed_when |
| Prevent read-only tasks from reporting changes | changed_when |
| Capture task output | register |
| Recover after task failure | block and rescue |
| Execute cleanup or reporting | always |
| Retry temporary failures | until, retries and delay |
| Validate prerequisites | assert |
| Explicitly stop a task | fail |
| Stop the play across hosts | any_errors_fatal |
| Allow limited host failures | max_fail_percentage |
| Run notified handlers after failures | force_handlers |

---

## 16. Practical Playbook Examples

### Example 1 — Connectivity Verification

File: `ping-module.yaml`

```yaml
---
- name: Verify managed node connectivity
  hosts: servers
  gather_facts: false

  tasks:
    - name: Check Ansible connectivity
      ansible.builtin.ping:
```

Execute:

```bash
ansible-playbook ping-module.yaml
```

### Example 2 — Package Installation

File: `pkgs-install.yaml`

```yaml
---
- name: Configure Web Server
  hosts: servers
  become: true
  gather_facts: true

  vars:
    package_names:
      - nginx
      - tree
      - curl
      - git

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: "{{ package_names }}"
        state: present
```

Execute:

```bash
ansible-playbook pkgs-install.yaml
```

Verify idempotency:

```bash
ansible-playbook pkgs-install.yaml
```

### Example 3 — Web Server Configuration

File: `webserver.yaml`

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Create directory for web server
      ansible.builtin.file:
        path: /opt/devops
        state: directory
        mode: '0755'

    - name: Create application configuration
      ansible.builtin.copy:
        content: "Environment=Development\n"
        dest: /opt/devops/app.conf
        mode: '0644'
```

Execute:

```bash
ansible-playbook webserver.yaml
```

### Example 4 — Complete Linux Server Setup

File: `server-setup.yaml`

```yaml
---
- name: Prepare Linux servers for application deployment
  hosts: servers
  become: true
  gather_facts: true

  vars:
    required_packages:
      - nginx
      - curl
      - git
      - tree

    deployment_user: deploy
    deployment_group: devops
    application_directory: /opt/application
    application_environment: Development

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: "{{ required_packages }}"
        state: present

    - name: Create deployment group
      ansible.builtin.group:
        name: "{{ deployment_group }}"
        state: present

    - name: Create deployment user
      ansible.builtin.user:
        name: "{{ deployment_user }}"
        groups: "{{ deployment_group }}"
        append: true
        shell: /bin/bash
        create_home: true
        state: present

    - name: Create application directory
      ansible.builtin.file:
        path: "{{ application_directory }}"
        state: directory
        owner: "{{ deployment_user }}"
        group: "{{ deployment_group }}"
        mode: '0755'

    - name: Deploy application configuration
      ansible.builtin.copy:
        content: "Environment={{ application_environment }}\n"
        dest: "{{ application_directory }}/app.conf"
        owner: "{{ deployment_user }}"
        group: "{{ deployment_group }}"
        mode: '0644'

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Verify Nginx service
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display Nginx status
      ansible.builtin.debug:
        msg: "Nginx service status: {{ nginx_status.stdout }}"
```

### Execution and Verification

```bash
# Validate syntax
ansible-playbook server-setup.yaml --syntax-check

# Verify target hosts
ansible-playbook server-setup.yaml --list-hosts

# Review tasks
ansible-playbook server-setup.yaml --list-tasks

# Preview changes on an existing environment
ansible-playbook server-setup.yaml --check --diff

# Execute on Ubuntu
ansible-playbook server-setup.yaml --limit ubuntu

# Execute on all targeted servers
ansible-playbook server-setup.yaml

# Verify deployment user
ansible all -m command -a "id deploy"

# Verify application directory
ansible all -m command -a "ls -ld /opt/application"

# Verify application configuration
ansible all -m command -a "cat /opt/application/app.conf"

# Verify Nginx status
ansible all -m command -a "systemctl is-active nginx"

# Verify Nginx startup configuration
ansible all -m command -a "systemctl is-enabled nginx"

# Verify application HTTP response
ansible all -m uri -a "url=http://localhost:80/ status_code=200"

# Verify idempotency
ansible-playbook server-setup.yaml
```

Check mode may fail on a fresh server when later tasks depend on users, directories or packages that earlier tasks only simulated creating.

---

## 17. Production Best Practices

### Playbook Development

- Use descriptive names for plays and tasks.
- Use FQCN for Ansible modules.
- Prefer dedicated modules over shell commands.
- Use variables instead of unnecessary hardcoded values.
- Maintain consistent YAML indentation.
- Quote file permission modes.
- Keep related tasks logically organized.
- Write idempotent automation whenever possible.

### Package Management

- Use the generic package module for common cross-platform operations.
- Use APT or DNF for package-manager-specific requirements.
- Verify package availability across operating systems.
- Avoid uncontrolled package upgrades in production.
- Use tested package versions where reproducibility is required.

### Security

- Use a dedicated automation account.
- Prefer SSH key-based authentication.
- Avoid direct root SSH access where possible.
- Use privilege escalation only where required.
- Do not store plaintext credentials in playbooks or inventories.
- Use Ansible Vault or an approved secret-management system.
- Protect SSH private keys.
- Keep SSH host key verification enabled.
- Use `no_log: true` and `diff: false` where sensitive data could be exposed.

### Execution Safety

- Validate playbook syntax before execution.
- Verify target hosts using `--list-hosts`.
- Review tasks using `--list-tasks`.
- Use check and diff modes where appropriate.
- Test changes in development or staging environments.
- Use `--limit` to reduce the impact of incorrect changes.
- Verify application health after deployment.
- Maintain backups and recovery procedures.
- Avoid running untested playbooks against production.

### Error Handling

- Avoid ignoring critical task failures.
- Use `failed_when` for expected non-zero return codes.
- Use `changed_when: false` for read-only operations.
- Use retries for temporary service availability problems.
- Use assertions to validate deployment prerequisites.
- Use block and rescue for operations requiring recovery.
- Explicitly report failed deployments after rollback when required.

### Version Control and CI/CD

- Store playbooks in Git repositories.
- Review automation changes through pull requests.
- Maintain environment-specific inventories.
- Validate playbooks in CI/CD pipelines.
- Use Ansible Lint to identify common quality issues.
- Avoid exposing credentials and sensitive configuration in pipeline logs.

### Recommended Execution Workflow

```mermaid
flowchart TD
    A[Write or Update Playbook] --> B[Syntax Check]
    B --> C[Review Target Hosts]
    C --> D[Review Tasks]
    D --> E[Check and Diff Mode]
    E --> F[Execute in Development]
    F --> G[Verify Application Health]
    G --> H[Execute on Limited Production Hosts]
    H --> I[Verify Results]
    I --> J[Execute on Remaining Hosts]
```

Example workflow:

```bash
ansible-playbook webserver.yaml --syntax-check

ansible-playbook webserver.yaml --list-hosts

ansible-playbook webserver.yaml --list-tasks

ansible-playbook webserver.yaml --check --diff --limit ubuntu

ansible-playbook webserver.yaml --limit ubuntu

ansible ubuntu -m command -a "systemctl is-active nginx"

ansible-playbook webserver.yaml
```

---

## 18. Cheat Sheet

### Playbook Keywords

| Keyword | Purpose |
| --- | --- |
| `hosts` | Select managed nodes |
| `name` | Describe a play or task |
| `tasks` | Define automation operations |
| `become` | Enable privilege escalation |
| `become_user` | Define execution user |
| `gather_facts` | Collect system information |
| `vars` | Define variables |
| `vars_files` | Load external variables |
| `handlers` | Define notification-triggered tasks |
| `notify` | Trigger handlers |
| `register` | Capture task results |
| `when` | Conditional execution |
| `loop` | Repeat tasks |
| `tags` | Select specific tasks |
| `roles` | Include reusable automation |
| `environment` | Define task environment variables |

### Essential Modules

| Module | Purpose |
| --- | --- |
| `ping` | Verify connectivity |
| `package` | Generic package management |
| `apt` | Debian package management |
| `dnf` | Red Hat package management |
| `service` | Manage services |
| `systemd_service` | Manage systemd units |
| `file` | Manage files and directories |
| `copy` | Deploy files |
| `fetch` | Retrieve remote files |
| `template` | Deploy dynamic configurations |
| `user` | Manage users |
| `group` | Manage groups |
| `command` | Execute commands |
| `shell` | Execute shell commands |
| `setup` | Gather facts |
| `debug` | Display information |
| `git` | Manage Git repositories |
| `get_url` | Download files |
| `unarchive` | Extract archives |
| `uri` | HTTP requests and health checks |
| `lineinfile` | Modify configuration lines |
| `blockinfile` | Manage configuration blocks |
| `stat` | Retrieve file information |
| `assert` | Validate conditions |
| `fail` | Explicitly fail a task |

### Error Handling Keywords

| Keyword | Purpose |
| --- | --- |
| `ignore_errors` | Continue after task failure |
| `ignore_unreachable` | Continue after unreachable result |
| `failed_when` | Define failure conditions |
| `changed_when` | Define change conditions |
| `block` | Group related tasks |
| `rescue` | Execute recovery tasks |
| `always` | Execute cleanup or reporting tasks |
| `until` | Retry until condition succeeds |
| `retries` | Configure retry attempts |
| `delay` | Delay between retries |
| `any_errors_fatal` | Stop play across hosts after fatal failure |
| `max_fail_percentage` | Configure allowed host failure percentage |
| `force_handlers` | Run notified handlers despite failures |
| `no_log` | Suppress sensitive task output |

### Essential Commands

```bash
# Execute playbook
ansible-playbook playbook.yaml

# Specify inventory
ansible-playbook playbook.yaml -i inventory.ini

# Validate syntax
ansible-playbook playbook.yaml --syntax-check

# List hosts
ansible-playbook playbook.yaml --list-hosts

# List tasks
ansible-playbook playbook.yaml --list-tasks

# List tags
ansible-playbook playbook.yaml --list-tags

# Limit execution
ansible-playbook playbook.yaml --limit ubuntu

# Exclude host
ansible-playbook playbook.yaml --limit 'all:!kali'

# Check mode
ansible-playbook playbook.yaml --check

# Diff mode
ansible-playbook playbook.yaml --diff

# Check and diff
ansible-playbook playbook.yaml --check --diff

# Interactive execution
ansible-playbook playbook.yaml --step

# Start from specific task
ansible-playbook playbook.yaml --start-at-task "Task Name"

# Enable privilege escalation
ansible-playbook playbook.yaml -b

# Ask for sudo password
ansible-playbook playbook.yaml -b -K

# Ask for SSH password
ansible-playbook playbook.yaml -k

# Specify remote user
ansible-playbook playbook.yaml -u ansible

# Pass extra variables
ansible-playbook playbook.yaml -e "environment=development"

# Load variables from file
ansible-playbook playbook.yaml -e @variables.yaml

# Configure parallel execution
ansible-playbook playbook.yaml -f 10

# Enable verbose output
ansible-playbook playbook.yaml -v

# Troubleshoot execution
ansible-playbook playbook.yaml -vvv

# Force notified handlers
ansible-playbook playbook.yaml --force-handlers

# Check playbook exit status
echo $?

# List available modules
ansible-doc -l

# Read module documentation
ansible-doc package

# Display module arguments
ansible-doc -s package
```

### Basic Playbook Template

```yaml
---
- name: Configure Linux servers
  hosts: servers
  become: true
  gather_facts: true

  vars:
    package_names:
      - nginx
      - curl
      - git

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: "{{ package_names }}"
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Verify Nginx service
      ansible.builtin.command: systemctl is-active nginx
      register: service_status
      changed_when: false

    - name: Display service status
      ansible.builtin.debug:
        var: service_status.stdout
```

### Basic Error Handling Template

```yaml
---
- name: Application deployment
  hosts: servers
  become: true

  tasks:
    - name: Execute application operation
      block:
        - name: Execute main operation
          ansible.builtin.command: /opt/application/deploy.sh
          register: deployment_result
          failed_when: deployment_result.rc != 0

      rescue:
        - name: Report deployment failure
          ansible.builtin.fail:
            msg: "Application deployment failed"

      always:
        - name: Display execution message
          ansible.builtin.debug:
            msg: "Deployment attempt finished"
```
