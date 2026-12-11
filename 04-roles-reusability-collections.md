
# Phase 05 — Ansible Roles, Reusability and Collections

## Overview

This phase focuses on organizing Ansible automation using reusable
tasks, roles, collections, and environment-specific inventories.

Level: Basic to Intermediate

## Table of Contents

| No. | Topic |
|---|---|
| 5.1 | Ansible Tags |
| 5.2 | Reusable Playbooks and Tasks |
| 5.3 | Introduction to Roles |
| 5.4 | Role Directory Structure |
| 5.5 | Creating Roles |
| 5.6 | Role Variables |
| 5.7 | Using Roles in Playbooks |
| 5.8 | Importing and Including Roles |
| 5.9 | Role Dependencies |
| 5.10 | Ansible Galaxy |
| 5.11 | Ansible Collections |
| 5.12 | Requirements File |
| 5.13 | Project Organization |
| 5.14 | Practical Tasks and Solutions |

## Lab Environment

| Component | Configuration |
|---|---|
| Control Node | CentOS Stream 9 |
| Managed Node 1 | Ubuntu |
| Managed Node 2 | Kali Linux |
| Inventory Group | servers |
| Connection | SSH |
| Privilege Escalation | sudo |

---

## 5.1 Ansible Tags

Tags allow selective execution or skipping of tasks within a
playbook.

### YAML Example

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  tasks:
    - name: Install curl
      ansible.builtin.apt:
        name: curl
        state: present
      tags:
        - install

    - name: Configure application
      ansible.builtin.copy:
        content: "Environment=Development\n"
        dest: /tmp/app.conf
        mode: '0644'
      tags:
        - config

    - name: Verify configuration
      ansible.builtin.debug:
        msg: "Configuration completed"
      tags:
        - verify
```

### Commands

```bash
ansible-playbook site.yaml
ansible-playbook site.yaml --tags install
ansible-playbook site.yaml --tags config
ansible-playbook site.yaml --tags install,config
ansible-playbook site.yaml --skip-tags install
ansible-playbook site.yaml --list-tags
ansible-playbook site.yaml --list-tasks
```

### Special Tags

| Tag | Purpose |
|---|---|
| always | Runs unless explicitly skipped |
| never | Skipped unless explicitly selected through an applicable tag |

### Production Usage

- Selective configuration updates.
- Application deployments.
- Package installation.
- Service maintenance.

---

## 5.2 Reusable Playbooks and Tasks

Ansible supports separating automation into reusable YAML files.

| Keyword | Purpose | Type |
|---|---|---|
| import_tasks | Import task files | Static |
| include_tasks | Include task files | Dynamic |
| import_playbook | Import complete playbooks | Static |

### import_tasks

Statically imports tasks before task execution.

```yaml
tasks:
  - name: Import installation tasks
    ansible.builtin.import_tasks: install.yaml
```

### include_tasks

Dynamically includes tasks during playbook execution.

```yaml
tasks:
  - name: Include Debian tasks
    ansible.builtin.include_tasks: install.yaml
    when: ansible_facts['os_family'] == "Debian"
```

### Dynamic Includes with Tags

Dynamic includes do not automatically inherit tags.
The apply keyword can assign tags to included tasks.

```yaml
tasks:
  - name: Include Debian tasks
    ansible.builtin.include_tasks:
      file: install.yaml
      apply:
        tags:
          - debian
    when: ansible_facts['os_family'] == "Debian"
    tags:
      - debian
```

### import_playbook

Imports complete playbooks at the top level.

```yaml
---
- ansible.builtin.import_playbook: install01.yaml
- ansible.builtin.import_playbook: verify.yaml
```

### Static vs Dynamic

| Feature | Import | Include |
|---|---|---|
| Processing | Static | Dynamic |
| Execution selection | Before task execution | Runtime |
| Tag inheritance | Yes | No, by default |
| Loops on statement | No | Yes |

---

## 5.3 Introduction to Ansible Roles

A role organizes tasks, variables, handlers, files, and templates
into reusable automation components.

### Benefits

- Reusability.
- Maintainability.
- Separation of responsibilities.
- Standardized directory structure.
- Reduced code duplication.

### Production Examples

- Common system configuration.
- Docker installation.
- Web server configuration.
- Monitoring agent deployment.
- Linux security hardening.

---

## 5.4 Role Directory Structure

```text
roles/
└── common/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    ├── vars/
    │   └── main.yml
    ├── files/
    ├── templates/
    ├── meta/
    │   └── main.yml
    ├── tests/
    └── README.md
```

| Directory | Purpose |
|---|---|
| tasks | Main automation tasks |
| handlers | Event-driven actions |
| defaults | Low-precedence variables |
| vars | Higher-precedence role variables |
| files | Static files |
| templates | Jinja2 templates |
| meta | Metadata and dependencies |
| tests | Testing resources |

Not all directories are required for every role.

---

## 5.5 Creating Roles

### Manual Creation

```bash
mkdir -p roles/common/tasks
touch roles/common/tasks/main.yml
```

### Using Ansible Galaxy

```bash
ansible-galaxy role init common --init-path roles
tree roles/
```

Use either method to create a role.

### Role Task Example

File: roles/common/tasks/main.yml

```yaml
---
- name: Install common packages
  ansible.builtin.apt:
    name:
      - curl
      - tree
    state: present
```

Role task files contain tasks directly and do not require
hosts or a tasks section.

---

## 5.6 Role Variables

### Default Variables

File: roles/common/defaults/main.yml

```yaml
---
common_packages:
  - curl
  - tree
```

### Role Variables

File: roles/common/vars/main.yml

```yaml
---
common_config_path: /tmp/app.conf
```

| Feature | defaults | vars |
|---|---|---|
| Precedence | Low | Higher |
| Inventory overrides | Supported | Normally overridden by role vars |
| Purpose | Configurable settings | Role-specific settings |

### Using Role Variables

```yaml
---
- name: Install packages
  ansible.builtin.apt:
    name: "{{ common_packages }}"
    state: present
```

### Overriding Default Variables

```yaml
roles:
  - role: common
    vars:
      common_packages:
        - curl
        - tmux
```

Prefer defaults for settings that should be customizable.

---

## 5.7 Using Roles in Playbooks

### Single Role

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - common
```

### Multiple Roles

```yaml
roles:
  - common
  - webserver
  - monitoring
```

All referenced roles must exist.

### Role Execution Order

The simplified execution order is:

1. Gather facts.
2. pre_tasks
3. Role dependencies and roles.
4. Regular tasks.
5. post_tasks

Handlers run at defined execution points.

---

## 5.8 Importing and Including Roles

### import_role

Statically imports a role.

```yaml
tasks:
  - name: Import common role
    ansible.builtin.import_role:
      name: common
```

### include_role

Dynamically includes a role.

```yaml
tasks:
  - name: Include common role
    ansible.builtin.include_role:
      name: common
    when: ansible_facts['os_family'] == "Debian"
```

| Feature | roles | import_role | include_role |
|---|---|---|---|
| Type | Static | Static | Dynamic |
| Inside tasks | No | Yes | Yes |
| Automatic tag inheritance | Yes | Yes | No |
| Loops on statement | No | No | Yes |

---

## 5.9 Role Dependencies

Role dependencies execute prerequisite roles before
the dependent role.

File: roles/webserver/meta/main.yml

```yaml
---
dependencies:
  - role: common
```

File: site.yaml

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true

  roles:
    - webserver
```

The common role executes before the webserver role.

---

## 5.10 Ansible Galaxy

Ansible Galaxy is a platform for distributing reusable
Ansible roles and collections.

Website: https://galaxy.ansible.com/

### Commands

```bash
# Search roles
ansible-galaxy role search nginx

# Install role
ansible-galaxy role install geerlingguy.apache

# List installed roles
ansible-galaxy role list

# Display role information
ansible-galaxy role info geerlingguy.apache

# Remove role
ansible-galaxy role remove geerlingguy.apache

# Install role inside project
ansible-galaxy role install geerlingguy.apache -p roles/
```

### Using External Roles

```yaml
---
- name: Configure Apache
  hosts: ubuntu
  become: true

  roles:
    - geerlingguy.apache
```

Review role documentation, dependencies, supported operating
systems, and security before execution.

---

## 5.11 Ansible Collections

Collections are distribution packages containing modules,
roles, plugins, and other automation resources.

### Role vs Collection vs Galaxy

| Component | Purpose |
|---|---|
| Role | Reusable automation |
| Collection | Package of automation resources |
| Galaxy | Distribution platform |

### Common DevOps Collections

| Collection | Purpose |
|---|---|
| ansible.builtin | Built-in modules |
| ansible.posix | Linux administration |
| community.general | General automation |
| community.docker | Docker management |
| kubernetes.core | Kubernetes automation |
| amazon.aws | AWS automation |
| community.aws | Additional AWS automation |
| azure.azcollection | Azure automation |
| ansible.windows | Windows administration |
| community.crypto | Certificate management |
| community.hashi_vault | HashiCorp Vault integration |

### Collection Commands

```bash
ansible-galaxy collection list
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.posix

ansible-galaxy collection install community.general --upgrade
```

### Fully Qualified Collection Name (FQCN)

Format:

namespace.collection.module

Examples:

```text
ansible.builtin.apt
ansible.builtin.dnf
community.general.ini_file
community.docker.docker_container
kubernetes.core.k8s
amazon.aws.ec2_instance
azure.azcollection.azure_rm_virtualmachine
```

### Collection Module Example

```yaml
---
- name: Configure application
  hosts: servers
  become: true

  tasks:
    - name: Configure INI file
      community.general.ini_file:
        path: /tmp/application.ini
        section: application
        option: environment
        value: development
        mode: '0644'
```

### Module Documentation

```bash
ansible-doc -l
ansible-doc -l community.general
ansible-doc community.general.ini_file
ansible-doc -s community.general.ini_file
```

---

## 5.12 Requirements File

The requirements.yml file defines external Ansible
roles and collections required by a project.

```yaml
---
roles:
  - name: geerlingguy.apache

collections:
  - name: community.general
  - name: ansible.posix
```

### Install Dependencies

```bash
ansible-galaxy role install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

Using default installation paths, both can also be installed
with:

```bash
ansible-galaxy install -r requirements.yml
```

### Version Pinning

```yaml
collections:
  - name: community.general
    version: "10.0.0"
```

The version above illustrates exact version pinning.
Use versions tested with your installed ansible-core.

### Production Benefits

- Consistent dependency installation.
- Reproducible automation.
- Easier team collaboration.
- CI/CD integration.
- Controlled dependency upgrades.

---

## 5.13 Ansible Project Organization

```text
ansible-project/
├── ansible.cfg
├── requirements.yml
├── site.yaml
├── inventories/
│   ├── development/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   │       └── all.yml
│   ├── staging/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   │       └── all.yml
│   └── production/
│       ├── hosts.ini
│       └── group_vars/
│           └── all.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   └── monitoring/
├── .gitignore
└── README.md
```

### Development Variables

```yaml
---
app_environment: development

common_packages:
  - curl
  - tree
  - tmux
```

### Production Variables

```yaml
---
app_environment: production

common_packages:
  - curl
  - tree
```

### Main Playbook

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - common

  tasks:
    - name: Display environment
      ansible.builtin.debug:
        msg: "Environment: {{ app_environment }}"
```

### Environment-Based Execution

```bash
ansible-playbook -i inventories/development/hosts.ini site.yaml

ansible-playbook -i inventories/staging/hosts.ini site.yaml

ansible-playbook -i inventories/production/hosts.ini site.yaml
```

---

## 5.14 Practical Tasks and Solutions

Reuse the existing inventory.ini and ansible.cfg.
The following exercises are independent unless stated otherwise.

Keep the original inventory and configuration as backups.

### Section 1 — Tags and Reusability

#### Task 1: Practice Tags

Create tasks with install, config, and verify tags.

Solution:

Use the playbook from section 5.1.

```bash
ansible-playbook site.yaml --tags install
ansible-playbook site.yaml --tags config
ansible-playbook site.yaml --tags verify
ansible-playbook site.yaml --skip-tags install
```

#### Task 2: Import Tasks

Create a reusable package installation file.

File: install.yaml

```yaml
---
- name: Install packages
  ansible.builtin.apt:
    name:
      - curl
      - tree
    state: present
```

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  tasks:
    - name: Import installation tasks
      ansible.builtin.import_tasks: install.yaml
```

#### Task 3: Include Tasks

Include install.yaml only on Debian-family servers.

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  tasks:
    - name: Include Debian tasks
      ansible.builtin.include_tasks:
        file: install.yaml
        apply:
          tags:
            - debian
      when: ansible_facts['os_family'] == "Debian"
      tags:
        - debian
```

```bash
ansible-playbook site.yaml --tags debian
```

#### Task 4: Import Playbooks

File: install01.yaml

```yaml
---
- name: Install packages
  hosts: servers
  become: true

  tasks:
    - name: Install tmux
      ansible.builtin.apt:
        name: tmux
        state: present
```

File: verify.yaml

```yaml
---
- name: Verify servers
  hosts: servers

  tasks:
    - name: Verify tmux installation
      ansible.builtin.command: which tmux
      changed_when: false
```

File: import-playbook.yaml

```yaml
---
- ansible.builtin.import_playbook: install01.yaml
- ansible.builtin.import_playbook: verify.yaml
```

```bash
ansible-playbook import-playbook.yaml
```

---

### Section 2 — Ansible Roles

Create a separate practice directory and reuse the inventory.

#### Task 1: Create a Common Role

```bash
ansible-galaxy role init common --init-path roles
```

File: roles/common/tasks/main.yml

```yaml
---
- name: Install common packages
  ansible.builtin.apt:
    name:
      - curl
      - tree
    state: present
```

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - common
```

```bash
ansible-playbook site.yaml
```

#### Task 2: Use Role Variables

File: roles/common/defaults/main.yml

```yaml
---
common_packages:
  - curl
  - tree
```

Update roles/common/tasks/main.yml:

```yaml
---
- name: Install common packages
  ansible.builtin.apt:
    name: "{{ common_packages }}"
    state: present
```

Override defaults in site.yaml:

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - role: common
      vars:
        common_packages:
          - curl
          - tmux
```

#### Task 3: Use Multiple Roles

```bash
ansible-galaxy role init utilities --init-path roles
```

File: roles/utilities/tasks/main.yml

```yaml
---
- name: Install tmux
  ansible.builtin.apt:
    name: tmux
    state: present
```

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - common
    - utilities
```

#### Task 4: Import and Include Roles

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  tasks:
    - name: Import common role
      ansible.builtin.import_role:
        name: common

    - name: Include common role
      ansible.builtin.include_role:
        name: common
      when: ansible_facts['os_family'] == "Debian"
```

The repeated role is intentional for learning.

#### Task 5: Configure Role Dependencies

File: roles/utilities/meta/main.yml

```yaml
---
dependencies:
  - role: common
```

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - utilities
```

```bash
ansible-playbook site.yaml
```

Expected behavior:

The common dependency runs before the utilities role.

---

### Section 3 — Galaxy and Collections

#### Task 1: Install External Role

```bash
ansible-galaxy role search apache
ansible-galaxy role install geerlingguy.apache
ansible-galaxy role list
ansible-galaxy role info geerlingguy.apache
```

Apache deployment is optional.

#### Task 2: Install Collections

```bash
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.posix
ansible-galaxy collection list
```

#### Task 3: Use External Collection Module

File: site.yaml

```yaml
---
- name: Configure application
  hosts: servers
  become: true

  tasks:
    - name: Update application configuration
      community.general.ini_file:
        path: /tmp/application.ini
        section: application
        option: environment
        value: development
        mode: '0644'
```

```bash
ansible-playbook site.yaml

ansible servers -m command -a "cat /tmp/application.ini"
```

Expected output:

```ini
[application]
environment = development
```

#### Task 4: Create Requirements File

File: requirements.yml

```yaml
---
roles:
  - name: geerlingguy.apache

collections:
  - name: community.general
  - name: ansible.posix
```

```bash
ansible-galaxy role install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

#### Task 5: Explore Module Documentation

```bash
ansible-doc community.general.ini_file
ansible-doc ansible.builtin.apt
ansible-doc -s community.general.ini_file
```

---

### Section 4 — Project Organization

#### Task 1: Create Environment Directories

```bash
mkdir -p inventories/{development,staging,production}/group_vars

cp inventory.ini inventories/development/hosts.ini
```

For this lab, configure development only.
Staging and production directories are illustrative.

#### Task 2: Create Environment Variables

File: inventories/development/group_vars/all.yml

```yaml
---
app_environment: development

common_packages:
  - curl
  - tree
```

#### Task 3: Update Main Playbook

Reuse the common role created previously.

File: site.yaml

```yaml
---
- name: Configure servers
  hosts: servers
  become: true

  roles:
    - common

  tasks:
    - name: Display environment
      ansible.builtin.debug:
        msg: "Environment: {{ app_environment }}"
```

#### Task 4: Validate and Execute

```bash
ansible-inventory -i inventories/development/hosts.ini --graph

ansible-playbook -i inventories/development/hosts.ini \
  site.yaml --syntax-check

ansible-playbook -i inventories/development/hosts.ini \
  site.yaml --list-hosts

ansible-playbook -i inventories/development/hosts.ini \
  site.yaml --check

ansible-playbook -i inventories/development/hosts.ini \
  site.yaml
```

---

## Production Best Practices

- Maintain automation code in Git.
- Separate development, staging, and production inventories.
- Use roles to organize reusable automation.
- Prefer FQCN for modules.
- Pin tested dependency versions.
- Protect secrets using Ansible Vault.
- Maintain idempotent automation.
- Enable SSH host key checking.
- Review external roles and collections.
- Validate playbooks before production execution.
- Avoid duplicate and unnecessary tasks.
- Never commit plaintext credentials or private keys.

## Useful Commands

```bash
ansible --version
ansible-inventory --graph
ansible-playbook site.yaml --syntax-check
ansible-playbook site.yaml --list-hosts
ansible-playbook site.yaml --list-tasks
ansible-playbook site.yaml --list-tags
ansible-playbook site.yaml --check --diff
ansible-playbook site.yaml --limit ubuntu
ansible-galaxy role list
ansible-galaxy collection list
```

Check mode does not guarantee production success.
Avoid exposing sensitive information through diff output.

## Learning Outcomes

- Selective task execution using tags.
- Reusable task files and playbooks.
- Creating and managing Ansible roles.
- Understanding role variable precedence.
- Static and dynamic role inclusion.
- Managing role dependencies.
- Using Ansible Galaxy.
- Working with external collections.
- Managing project dependencies.
- Organizing environment-specific automation.

## References

- https://docs.ansible.com/
- https://galaxy.ansible.com/
