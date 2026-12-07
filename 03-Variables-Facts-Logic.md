# Phase 3 — Ansible Variables, Facts and Logic

## Table of Contents

- [1. Introduction to Variables](#1-introduction-to-variables)
- [2. Variable Data Types](#2-variable-data-types)
- [3. Variable Declaration and Scope](#3-variable-declaration-and-scope)
- [4. Inventory Variables](#4-inventory-variables)
- [5. Host Variables](#5-host-variables)
- [6. Group Variables](#6-group-variables)
- [7. External Variable Files](#7-external-variable-files)
- [8. Extra Variables](#8-extra-variables)
- [9. Variable Precedence](#9-variable-precedence)
- [10. Registered Variables](#10-registered-variables)
- [11. Ansible Facts](#11-ansible-facts)
- [12. Magic Variables](#12-magic-variables)
- [13. Conditionals](#13-conditionals)
- [14. Loops and Iteration](#14-loops-and-iteration)
- [15. Jinja2 Expressions and Filters](#15-jinja2-expressions-and-filters)
- [16. Undefined Variable Handling](#16-undefined-variable-handling)
- [17. Practical Tasks](#17-practical-tasks)
- [18. Cheat Sheet](#18-cheat-sheet)

---

## 1. Introduction to Variables

Variables are used to store and reuse values throughout Ansible playbooks.

Instead of hardcoding package names, application versions, usernames, ports and directory paths, variables allow these values to be defined separately and reused wherever required.

### Advantages

- Reduce hardcoded values.
- Improve playbook reusability.
- Simplify configuration management.
- Support different operating systems.
- Support environment-specific configurations.
- Allow runtime configuration through CI/CD pipelines.

### Without Variables

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true

  tasks:
    - name: Install web server
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start web server
      ansible.builtin.service:
        name: nginx
        state: started
```

### With Variables

```yaml
---
- name: Configure web servers
  hosts: servers
  become: true

  vars:
    package_name: nginx

  tasks:
    - name: Install web server
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

    - name: Start web server
      ansible.builtin.service:
        name: "{{ package_name }}"
        state: started
```

The variable is declared once and reused in multiple tasks.

### Common DevOps Use Cases

| Variable | Example |
| --- | --- |
| Package name | nginx |
| Application version | 1.0.0 |
| Application port | 8080 |
| Environment | development |
| Deployment user | deploy |
| Application directory | /opt/application |
| Service name | nginx |
| Container image tag | v1.2.0 |

---

## 2. Variable Data Types

Ansible variables support standard YAML data types.

| Data Type | Example |
| --- | --- |
| String | `app_name: nginx` |
| Integer | `app_port: 8080` |
| Boolean | `debug_enabled: true` |
| Float | `threshold: 1.5` |
| List | `packages: [nginx, curl, git]` |
| Dictionary | Collection of key-value pairs |
| Null | `app_domain: null` |

### String, Integer and Boolean

```yaml
vars:
  app_name: nginx
  app_port: 8080
  debug_enabled: true
  app_version: "1.0.0"
```

### List

A list stores multiple values under a single variable.

```yaml
vars:
  packages:
    - nginx
    - curl
    - git
    - tree
```

Access the complete list:

```yaml
- name: Display packages
  ansible.builtin.debug:
    var: packages
```

Access an individual item:

```yaml
- name: Display first package
  ansible.builtin.debug:
    msg: "{{ packages[0] }}"
```

List indexing starts from zero.

### Dictionary

A dictionary stores related values as key-value pairs.

```yaml
vars:
  application:
    name: nginx
    port: 8080
    environment: development
    debug: true
```

Access dictionary values:

```yaml
- name: Display application information
  ansible.builtin.debug:
    msg:
      - "Name: {{ application.name }}"
      - "Port: {{ application.port }}"
      - "Environment: {{ application.environment }}"
```

Alternative syntax:

```yaml
- name: Display application name
  ansible.builtin.debug:
    msg: "{{ application['name'] }}"
```

### Variable Naming Rules

| Valid | Invalid |
| --- | --- |
| `app_name` | `app-name` |
| `app_port` | `app.port` |
| `server1` | `1server` |
| `deployment_path` | `deployment path` |

Use descriptive variable names with underscores.

Avoid using reserved Ansible variable names.

Quote software versions to prevent unintended numeric conversion.

```yaml
app_version: "1.10"
```

---

## 3. Variable Declaration and Scope

Variable scope determines where a variable is available during playbook execution.

### Variable Sources

| Source | Scope |
| --- | --- |
| Play-level variables | Current play |
| Task-level variables | Current task |
| Block-level variables | Tasks within the block |
| Inventory host variables | Specific host |
| Inventory group variables | Hosts within a group |
| Host variable files | Specific host |
| Group variable files | Hosts within a group |
| External variable files | Play loading the file |
| Registered variables | Specific host during execution |
| Extra variables | Entire playbook execution |

### Play-Level Variables

Variables declared under `vars` are available throughout the current play.

```yaml
---
- name: Demonstrate play variables
  hosts: servers

  vars:
    environment: development

  tasks:
    - name: Display environment
      ansible.builtin.debug:
        var: environment
```

### Task-Level Variables

Task-level variables are available only within the task where they are declared.

```yaml
---
- name: Demonstrate task variables
  hosts: servers

  vars:
    environment: development

  tasks:
    - name: Display task environment
      vars:
        environment: production
      ansible.builtin.debug:
        var: environment

    - name: Display play environment
      ansible.builtin.debug:
        var: environment
```

Expected values:

| Task | Environment |
| --- | --- |
| Display task environment | production |
| Display play environment | development |

The task-level variable overrides the play-level variable only within that task.

### Block-Level Variables

Variables can also be defined for a group of tasks.

```yaml
tasks:
  - name: Application configuration
    vars:
      app_name: nginx

    block:
      - name: Display application
        ansible.builtin.debug:
          var: app_name

      - name: Display configuration message
        ansible.builtin.debug:
          msg: "Configuring {{ app_name }}"
```

---

## 4. Inventory Variables

Variables can be declared directly inside an Ansible inventory file.

Inventory variables are commonly used for connection settings and basic host or group configurations.

### Host-Level Inventory Variables

File: `inventory.ini`

```ini
[servers]
ubuntu ansible_host=192.168.10.7 app_port=8080
kali ansible_host=192.168.10.20 app_port=9090
```

Each host receives its own variable value.

### Group-Level Inventory Variables

File: `inventory.ini`

```ini
[servers]
ubuntu ansible_host=192.168.10.7
kali ansible_host=192.168.10.20

[servers:vars]
ansible_user=ansible
ansible_become=yes
ansible_become_method=sudo
app_name=nginx
environment=development
```

All hosts within the `servers` group receive the group variables.

### Access Inventory Variables

```yaml
---
- name: Display inventory variables
  hosts: servers
  gather_facts: false

  tasks:
    - name: Display application information
      ansible.builtin.debug:
        msg:
          - "Application: {{ app_name }}"
          - "Environment: {{ environment }}"
```

For better organization, application variables can be moved into `host_vars` and `group_vars`.

---

## 5. Host Variables

The `host_vars` directory stores variables specific to individual inventory hosts.

Ansible automatically loads matching host variable files.

### Directory Structure

```text
host_vars/
├── ubuntu.yaml
└── kali.yaml
```

The filename must match the inventory hostname, not necessarily the actual operating system hostname.

### File: `host_vars/ubuntu.yaml`

```yaml
---
app_port: 8080
app_directory: /opt/ubuntu-app
```

### File: `host_vars/kali.yaml`

```yaml
---
app_port: 9090
app_directory: /opt/kali-app
```

### Access Host Variables

```yaml
---
- name: Display host variables
  hosts: servers
  gather_facts: false

  tasks:
    - name: Display host configuration
      ansible.builtin.debug:
        msg:
          - "Host: {{ inventory_hostname }}"
          - "Port: {{ app_port }}"
          - "Directory: {{ app_directory }}"
```

Expected values:

| Variable | Ubuntu | Kali |
| --- | --- | --- |
| app_port | 8080 | 9090 |
| app_directory | /opt/ubuntu-app | /opt/kali-app |

### DevOps Usage

- Server-specific configurations.
- Individual application ports.
- Host-specific directory paths.
- Configuration exceptions for particular servers.

Host variables should generally be used for individual exceptions rather than duplicating common configurations for every server.

---

## 6. Group Variables

The `group_vars` directory stores variables shared by inventory groups.

Ansible automatically loads matching group variable files.

### Directory Structure

```text
group_vars/
├── all.yaml
├── servers.yaml
├── development.yaml
└── production.yaml
```

The filename must match an existing inventory group.

The `all.yaml` file applies to all inventory hosts.

### Example Inventory

```ini
[development]
ubuntu ansible_host=192.168.10.7

[production]
kali ansible_host=192.168.10.20

[servers:children]
development
production
```

Development and production are example group names used for learning purposes.

### File: `group_vars/all.yaml`

Common variables for all inventory hosts.

```yaml
---
app_name: nginx

required_packages:
  - nginx
  - curl
  - git
  - tree
```

### File: `group_vars/servers.yaml`

Variables shared by the servers group.

```yaml
---
deployment_user: deploy
deployment_group: devops
```

### File: `group_vars/development.yaml`

```yaml
---
environment: development
app_port: 8080
debug_enabled: true
```

### File: `group_vars/production.yaml`

```yaml
---
environment: production
app_port: 443
debug_enabled: false
```

### Access Group Variables

```yaml
---
- name: Display group variables
  hosts: servers
  gather_facts: false

  tasks:
    - name: Display environment configuration
      ansible.builtin.debug:
        msg:
          - "Application: {{ app_name }}"
          - "Environment: {{ environment }}"
          - "Port: {{ app_port }}"
          - "Debug: {{ debug_enabled }}"
```

These variables represent configuration values. Declaring `app_port` does not automatically configure an application to listen on that port.

### Group Variable Inheritance

```mermaid
flowchart TD
    A["group_vars/all.yaml"] --> B["group_vars/servers.yaml"]
    B --> C["group_vars/development.yaml"]
    B --> D["group_vars/production.yaml"]
    C --> E["Ubuntu"]
    D --> F["Kali"]
```

### Host Variables vs Group Variables

| Feature | host_vars | group_vars |
| --- | --- | --- |
| Scope | Individual host | Inventory group |
| Automatically loaded | Yes | Yes |
| Filename | Inventory hostname | Inventory group name |
| Common configuration | No | Yes |
| Host-specific configuration | Yes | No |
| Environment configuration | Possible | Preferred |
| Precedence | Generally higher | Generally lower |

### Production Usage

Group variables are commonly used to share configurations across multiple servers.

Large environments may use dynamic inventory, cloud metadata, reusable roles or centralized automation platforms instead of maintaining individual files for every server.

Terraform is commonly used for infrastructure provisioning, while Ansible can be used for operating system configuration and maintenance.

---

## 7. External Variable Files

The `vars_files` keyword loads variables from external YAML files.

Unlike `host_vars` and `group_vars`, ordinary external variable files are not automatically loaded.

### Directory Structure

```text
vars/
├── packages.yaml
└── application.yaml
```

### File: `vars/packages.yaml`

```yaml
---
required_packages:
  - nginx
  - curl
  - git
```

### File: `vars/application.yaml`

```yaml
---
app_name: nginx
app_version: "1.0.0"
app_directory: /opt/application
```

### Load External Variables

```yaml
---
- name: Load external variables
  hosts: servers
  become: true

  vars_files:
    - vars/packages.yaml
    - vars/application.yaml

  tasks:
    - name: Install required packages
      ansible.builtin.package:
        name: "{{ required_packages }}"
        state: present

    - name: Display application version
      ansible.builtin.debug:
        var: app_version
```

### Variable File Comparison

| Feature | host_vars | group_vars | vars_files |
| --- | --- | --- | --- |
| Automatically loaded | Yes | Yes | No |
| Host-specific | Yes | No | Not automatically |
| Group-specific | No | Yes | Not automatically |
| Explicit declaration | No | No | Yes |
| Custom filenames | Host-based | Group-based | Yes |

### Recommended Variable Organization

| Requirement | Variable Source |
| --- | --- |
| Common values for all hosts | group_vars/all.yaml |
| Shared server configuration | group_vars/servers.yaml |
| Environment-specific values | group_vars |
| Individual server exceptions | host_vars |
| Application-specific configuration | vars_files |
| Small play-specific values | vars |
| Runtime overrides | Extra variables |

---

## 8. Extra Variables

Extra variables allow values to be provided or overridden at runtime.

They are passed using the `-e` or `--extra-vars` option.

### Example Playbook

```yaml
---
- name: Display application version
  hosts: servers

  vars:
    app_version: "1.0.0"

  tasks:
    - name: Display version
      ansible.builtin.debug:
        var: app_version
```

### Pass a Single Variable

```bash
ansible-playbook site.yaml -e "app_version=2.0.0"
```

### Pass Multiple Variables

```bash
ansible-playbook site.yaml \
  -e "app_version=2.0.0 environment=production"
```

### Pass JSON Variables

JSON preserves data types such as integers, booleans and lists.

```bash
ansible-playbook site.yaml \
  -e '{"app_port":8080,"debug_enabled":false}'
```

### Pass a List

```bash
ansible-playbook site.yaml \
  -e '{"required_packages":["nginx","curl","git"]}'
```

### Load Variables from a File

```bash
ansible-playbook site.yaml -e @vars/application.yaml
```

### CI/CD Usage

Extra variables are useful for passing application versions, image tags and deployment parameters from CI/CD pipelines.

```bash
ansible-playbook deploy.yaml \
  -e "app_version=${BUILD_NUMBER}"
```

### Important Considerations

- Extra variables have the highest variable precedence.
- Values passed using `key=value` are generally strings.
- Use JSON or YAML files when specific data types are required.
- Avoid passing plaintext passwords and tokens through command-line arguments.

---

## 9. Variable Precedence

Variable precedence determines which value Ansible uses when the same variable is defined in multiple locations.

### Simplified Variable Precedence

The following order covers common variable sources used in daily DevOps operations.

| Priority | Variable Source |
| --- | --- |
| 1 - Highest | Extra variables (`-e`) |
| 2 | Task-level variables |
| 3 | Block-level variables |
| 4 | External variable files (`vars_files`) |
| 5 | Play-level variables |
| 6 | Host variables (`host_vars`) |
| 7 | Child group variables |
| 8 | Parent group variables |
| 9 | Common group variables (`group_vars/all.yaml`) |
| 10 - Lowest | Role defaults |

This is a simplified hierarchy, not the complete official Ansible variable precedence order.

The exact precedence can also depend on the variable source, inventory structure and loading location.

### Precedence Example

```yaml
# group_vars/all.yaml
app_port: 80
```

```yaml
# group_vars/production.yaml
app_port: 443
```

```yaml
# host_vars/kali.yaml
app_port: 9090
```

```yaml
# vars/application.yaml
app_port: 6000
```

### Playbook Example

```yaml
---
- name: Demonstrate variable precedence
  hosts: production
  gather_facts: false

  vars:
    app_port: 8080

  vars_files:
    - vars/application.yaml

  tasks:
    - name: Display effective application port
      ansible.builtin.debug:
        var: app_port

    - name: Display task-level port
      vars:
        app_port: 7000
      ansible.builtin.debug:
        var: app_port
```

Normal execution:

```bash
ansible-playbook precedence.yaml
```

Expected values:

```text
Task 1: 6000
Task 2: 7000
```

Execution with extra variables:

```bash
ansible-playbook precedence.yaml -e '{"app_port":3000}'
```

Expected values:

```text
Task 1: 3000
Task 2: 3000
```

### Variable Scope vs Variable Precedence

| Variable Scope | Variable Precedence |
| --- | --- |
| Determines where a variable is available | Determines which value is selected |
| Controls variable accessibility | Resolves conflicting definitions |
| Task variables are limited to a task | Task variables override play variables |
| Host variables apply to a specific host | Host variables override applicable group variables |

### Inspect Inventory Variables

```bash
# Display inventory groups
ansible-inventory --graph

# Display inventory groups with variables
ansible-inventory --graph --vars

# Display complete inventory
ansible-inventory --list

# Display variables associated with Ubuntu
ansible-inventory --host ubuntu

# Display variables associated with Kali
ansible-inventory --host kali
```

Inventory commands display inventory-related variables.

They do not display every variable defined inside a playbook.

Use the `debug` module to inspect effective values during playbook execution.

---

## 10. Registered Variables

The `register` keyword captures the execution result of an Ansible task and stores it in a variable.

Registered variables are commonly used for:

- Command output.
- Service status verification.
- Application health checks.
- Conditional execution.
- Error handling.
- Deployment verification.

### Basic Example

```yaml
---
- name: Check Nginx status
  hosts: servers
  gather_facts: false

  tasks:
    - name: Check Nginx service
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display complete result
      ansible.builtin.debug:
        var: nginx_status

    - name: Display service status
      ansible.builtin.debug:
        msg: "Nginx is {{ nginx_status.stdout }}"
```

### Common Registered Result Fields

| Field | Description |
| --- | --- |
| `stdout` | Standard command output |
| `stderr` | Standard error output |
| `rc` | Command return code |
| `stdout_lines` | Standard output as a list |
| `stderr_lines` | Standard error as a list |
| `changed` | Whether the task reported changes |
| `failed` | Whether the task failed |
| `msg` | Additional module message, when available |
| `skipped` | Whether the task was skipped, when available |

Available fields depend on the module being used.

### Access Specific Results

```yaml
- name: Display command results
  ansible.builtin.debug:
    msg:
      - "Output: {{ nginx_status.stdout }}"
      - "Return Code: {{ nginx_status.rc }}"
      - "Changed: {{ nginx_status.changed }}"
```

### Register with Error Handling

```yaml
- name: Search for optional configuration
  ansible.builtin.command: grep -q "DEBUG=true" /opt/devops/app.conf
  register: search_result
  changed_when: false
  failed_when: search_result.rc not in [0, 1]
```

The `grep` command returns:

| Return Code | Meaning |
| --- | --- |
| 0 | Matching text found |
| 1 | Matching text not found |
| 2 | Error occurred |

The `failed_when` condition allows expected non-zero return codes without ignoring genuine errors.

### Important Considerations

- Registered variables are host-specific.
- Each managed node maintains its own task result.
- Registering a task result does not automatically prevent task failure.
- Registered variables are normally available for subsequent tasks and plays during the current execution.
- Registered variables are not automatically stored permanently.

---

## 11. Ansible Facts

Ansible facts are system information collected from managed nodes.

Facts provide information about:

- Operating system.
- CPU architecture.
- Memory.
- Hostname.
- Network interfaces.
- IP addresses.
- Package manager.
- Service manager.
- Kernel version.

Ansible uses the `setup` module to collect facts.

### Gather Facts Using Ad-hoc Commands

```bash
# Display all facts
ansible all -m setup

# Display operating system family
ansible all -m setup -a "filter=ansible_os_family"

# Display distribution
ansible all -m setup -a "filter=ansible_distribution"

# Display distribution version
ansible all -m setup -a "filter=ansible_distribution_version"

# Display total memory
ansible all -m setup -a "filter=ansible_memtotal_mb"

# Display package manager
ansible all -m setup -a "filter=ansible_pkg_mgr"

# Display CPU information
ansible all -m setup -a "filter=ansible_processor_vcpus"
```

### Common Ansible Facts

| Fact | Description |
| --- | --- |
| `ansible_facts['distribution']` | Linux distribution |
| `ansible_facts['distribution_version']` | Distribution version |
| `ansible_facts['os_family']` | Operating system family |
| `ansible_facts['hostname']` | System hostname |
| `ansible_facts['architecture']` | CPU architecture |
| `ansible_facts['processor_vcpus']` | Logical CPU count |
| `ansible_facts['memtotal_mb']` | Total memory in MB |
| `ansible_facts['pkg_mgr']` | Package manager |
| `ansible_facts['service_mgr']` | Service manager |
| `ansible_facts['kernel']` | Kernel version |
| `ansible_facts['default_ipv4']['address']` | Default IPv4 address, when available |

### Access Facts in a Playbook

```yaml
---
- name: Display system information
  hosts: servers
  gather_facts: true

  tasks:
    - name: Display server facts
      ansible.builtin.debug:
        msg:
          - "OS: {{ ansible_facts['distribution'] }}"
          - "OS Family: {{ ansible_facts['os_family'] }}"
          - "RAM: {{ ansible_facts['memtotal_mb'] }} MB"
          - "CPU: {{ ansible_facts['processor_vcpus'] }}"
          - "Package Manager: {{ ansible_facts['pkg_mgr'] }}"
```

### Fact Gathering

```yaml
gather_facts: true
```

Enables automatic fact collection.

```yaml
gather_facts: false
```

Disables automatic fact collection.

| Setting | Behavior |
| --- | --- |
| `gather_facts: true` | Collect system information |
| `gather_facts: false` | Skip automatic fact collection |
| Not specified | Enabled by default under normal configuration |

Disable fact gathering when system information is not required.

### Common OS Facts

| Operating System | OS Family | Package Manager |
| --- | --- | --- |
| Ubuntu | Debian | apt |
| Debian | Debian | apt |
| Kali Linux | Debian | apt |
| CentOS Stream | RedHat | dnf |
| RHEL | RedHat | dnf |

Package manager facts may vary depending on the operating system and Ansible version.

### DevOps Usage

- Detect operating systems automatically.
- Select appropriate packages.
- Validate server resources.
- Execute OS-specific tasks.
- Collect infrastructure information.

---

## 12. Magic Variables

Magic variables are special variables automatically provided by Ansible.

They provide information about inventory, hosts and playbook execution.

Unlike system facts, magic variables do not require normal fact gathering.

### Common Magic Variables

| Magic Variable | Description |
| --- | --- |
| `inventory_hostname` | Hostname defined in inventory |
| `inventory_hostname_short` | Short inventory hostname |
| `groups` | All inventory groups and their hosts |
| `group_names` | Groups the current host belongs to |
| `hostvars` | Variables associated with inventory hosts |
| `ansible_play_hosts` | Active hosts in the current play |
| `ansible_play_batch` | Hosts in the current execution batch |
| `playbook_dir` | Directory containing the playbook |
| `inventory_dir` | Directory of the current host's inventory source |
| `ansible_version` | Ansible version information |

### Basic Example

```yaml
---
- name: Display inventory information
  hosts: servers
  gather_facts: false

  tasks:
    - name: Display magic variables
      ansible.builtin.debug:
        msg:
          - "Host: {{ inventory_hostname }}"
          - "Groups: {{ group_names }}"
          - "Servers: {{ groups['servers'] }}"
          - "Playbook Directory: {{ playbook_dir }}"
```

### Access Another Host's Variable

```yaml
- name: Display Ubuntu connection address
  ansible.builtin.debug:
    msg: "{{ hostvars['ubuntu']['ansible_host'] }}"
```

The specified host and variable must exist.

### Variables vs Facts vs Magic Variables

| Type | Source | Example |
| --- | --- | --- |
| Normal variable | Defined by engineer | app_port |
| Registered variable | Task execution result | nginx_status.stdout |
| Ansible fact | Managed node information | ansible_facts['os_family'] |
| Magic variable | Ansible internal information | inventory_hostname |

---

## 13. Conditionals

Conditionals allow tasks to execute only when a specified condition is satisfied.

Ansible uses the `when` keyword for conditional execution.

```mermaid
flowchart TD
    A[Evaluate Condition] --> B{Condition True?}
    B -->|Yes| C[Execute Task]
    B -->|No| D[Skip Task]
```

### Basic Conditional

```yaml
- name: Display development environment
  ansible.builtin.debug:
    msg: "This is a development server"
  when: environment == "development"
```

### OS-Based Conditional

```yaml
---
- name: Install OS-specific packages
  hosts: servers
  become: true
  gather_facts: true

  tasks:
    - name: Install DNS utilities on Debian
      ansible.builtin.apt:
        name: dnsutils
        state: present
      when: ansible_facts['os_family'] == "Debian"

    - name: Install DNS utilities on Red Hat
      ansible.builtin.dnf:
        name: bind-utils
        state: present
      when: ansible_facts['os_family'] == "RedHat"
```

Only the task matching the managed node's operating system family executes.

### Multiple Conditions — AND

```yaml
- name: Display supported server
  ansible.builtin.debug:
    msg: "Server meets requirements"
  when:
    - ansible_facts['os_family'] == "Debian"
    - ansible_facts['memtotal_mb'] >= 1024
```

Multiple conditions written as a YAML list use AND logic.

All conditions must be true.

### Multiple Conditions — OR

```yaml
- name: Display supported operating system
  ansible.builtin.debug:
    msg: "Supported operating system"
  when: ansible_facts['os_family'] == "Debian" or
        ansible_facts['os_family'] == "RedHat"
```

At least one condition must be true.

### Conditional with Registered Variables

```yaml
- name: Check Nginx status
  ansible.builtin.command: systemctl is-active nginx
  register: nginx_status
  changed_when: false
  failed_when: nginx_status.rc not in [0, 3]

- name: Display active service message
  ansible.builtin.debug:
    msg: "Nginx is running"
  when: nginx_status.stdout == "active"
```

### Boolean Conditions

```yaml
vars:
  debug_enabled: true

tasks:
  - name: Display debug message
    ansible.builtin.debug:
      msg: "Debug mode is enabled"
    when: debug_enabled | bool
```

### Common Conditional Operators

| Operator | Description |
| --- | --- |
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `and` | Both conditions must be true |
| `or` | At least one condition must be true |
| `not` | Reverse the condition |
| `in` | Value exists in a collection |
| `not in` | Value does not exist in a collection |
| `is defined` | Variable exists |
| `is undefined` | Variable does not exist |

### Conditional Syntax

Correct:

```yaml
when: app_port == 8080
```

Incorrect or unnecessary templating:

```yaml
when: "{{ app_port == 8080 }}"
```

The `when` keyword already evaluates a Jinja2 expression.

Do not wrap conditional expressions in `{{ }}`.

---

## 14. Loops and Iteration

Loops allow a task to execute repeatedly for multiple values.

Ansible uses the `loop` keyword for iteration.

The current loop value is automatically assigned to the `item` variable.

### Basic Loop

```yaml
- name: Display packages
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop:
    - nginx
    - curl
    - git
```

Expected values:

```text
nginx
curl
git
```

### Loop Using a Variable

```yaml
vars:
  packages:
    - nginx
    - curl
    - git

tasks:
  - name: Display packages
    ansible.builtin.debug:
      msg: "{{ item }}"
    loop: "{{ packages }}"
```

### Create Multiple Directories

```yaml
- name: Create application directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    mode: '0755'
  loop:
    - /opt/application
    - /opt/application/logs
    - /opt/application/config
```

### Loop with Dictionaries

```yaml
- name: Create multiple users
  ansible.builtin.user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    state: present
  loop:
    - name: deploy
      shell: /bin/bash

    - name: developer
      shell: /bin/bash

    - name: monitoring
      shell: /usr/sbin/nologin
```

Each loop item contains multiple related values.

### Loop with Conditional

```yaml
- name: Display enabled applications
  ansible.builtin.debug:
    msg: "{{ item.name }} is enabled"
  loop:
    - name: nginx
      enabled: true

    - name: apache
      enabled: false

  when: item.enabled
```

Only items satisfying the condition are processed.

### Package List vs Package Loop

Using a loop:

```yaml
- name: Install packages individually
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - git
```

Passing a list directly:

```yaml
- name: Install required packages
  ansible.builtin.package:
    name:
      - nginx
      - curl
      - git
    state: present
```

| Package List | Package Loop |
| --- | --- |
| Passes multiple packages together | Processes each package separately |
| Generally more efficient | May perform multiple transactions |
| Preferred for package installation | Useful for individual item processing |

Use loops when each item requires a separate operation.

### loop vs with_items

| Keyword | Usage |
| --- | --- |
| `loop` | Modern general-purpose loop syntax |
| `with_items` | Older iteration syntax commonly found in existing playbooks |

Prefer `loop` for new playbooks where appropriate.

---

## 15. Jinja2 Expressions and Filters

Ansible uses Jinja2 to access variables, evaluate expressions and transform values.

### Basic Jinja2 Syntax

| Syntax | Description |
| --- | --- |
| `{{ variable }}` | Access a variable |
| `{{ packages[0] }}` | Access a list item |
| `{{ application.name }}` | Access a dictionary value |
| `{{ variable \| filter }}` | Apply a filter |

### Basic Variable Expression

```yaml
vars:
  app_name: nginx

tasks:
  - name: Display application name
    ansible.builtin.debug:
      msg: "Application: {{ app_name }}"
```

### Essential Jinja2 Filters

| Filter | Example | Result |
| --- | --- | --- |
| default | `{{ port \| default(80) }}` | 80 if undefined |
| upper | `{{ 'nginx' \| upper }}` | NGINX |
| lower | `{{ 'NGINX' \| lower }}` | nginx |
| length | `{{ packages \| length }}` | Number of items |
| int | `{{ '8080' \| int }}` | Integer 8080 |
| string | `{{ 8080 \| string }}` | String 8080 |
| bool | `{{ 'true' \| bool }}` | Boolean true |
| join | `{{ packages \| join(', ') }}` | Comma-separated string |
| trim | `{{ ' nginx ' \| trim }}` | nginx |
| unique | `{{ packages \| unique }}` | Remove duplicate values |
| sort | `{{ packages \| sort }}` | Sort values |

### String Filters

```yaml
vars:
  app_name: nginx

tasks:
  - name: Display uppercase application name
    ansible.builtin.debug:
      msg: "{{ app_name | upper }}"
```

Expected output:

```text
NGINX
```

### List Filters

```yaml
vars:
  packages:
    - nginx
    - curl
    - git

tasks:
  - name: Display package information
    ansible.builtin.debug:
      msg:
        - "Total packages: {{ packages | length }}"
        - "Packages: {{ packages | join(', ') }}"
```

Expected output:

```text
Total packages: 3
Packages: nginx, curl, git
```

### Data Type Conversion

```yaml
- name: Check application port
  ansible.builtin.debug:
    msg: "Application port is 8080"
  when: app_port | int == 8080
```

Type conversion is useful when variables are passed through command-line arguments.

### Boolean Conversion

```yaml
- name: Display debug message
  ansible.builtin.debug:
    msg: "Debug mode is enabled"
  when: debug_enabled | bool
```

### Combining Filters

```yaml
- name: Display application name
  ansible.builtin.debug:
    msg: "{{ app_name | default('nginx') | upper }}"
```

Filters are evaluated from left to right.

---

## 16. Undefined Variable Handling

An undefined variable error occurs when a playbook references a variable that Ansible cannot find.

### Example Error

```text
fatal: [ubuntu]: FAILED! => {
    "msg": "'debug_enabled' is undefined"
}
```

### Common Causes

| Cause | Description |
| --- | --- |
| Missing variable | Variable was never declared |
| Typing mistake | Variable name does not match |
| Incorrect group name | group_vars filename does not match inventory group |
| Incorrect host name | host_vars filename does not match inventory hostname |
| Incorrect scope | Variable is not available in the current play or task |
| Missing vars_files | External variable file was not loaded |

### Using the default Filter

The `default` filter provides a fallback value when a variable is undefined.

```yaml
- name: Display debug configuration
  ansible.builtin.debug:
    msg: "Debug: {{ debug_enabled | default(false) }}"
```

If `debug_enabled` is undefined, the value becomes `false`.

### Default Application Port

```yaml
- name: Display application port
  ansible.builtin.debug:
    msg: "Port: {{ app_port | default(8080) }}"
```

### Default Empty List

```yaml
- name: Display optional packages
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop: "{{ optional_packages | default([]) }}"
```

If the variable is undefined, the loop receives an empty list.

### Check Whether a Variable Exists

```yaml
- name: Display application version
  ansible.builtin.debug:
    var: app_version
  when: app_version is defined
```

### Check for an Undefined Variable

```yaml
- name: Display missing variable message
  ansible.builtin.debug:
    msg: "Application version is not defined"
  when: app_version is undefined
```

### Validate Required Variables

Use the `assert` module when a variable is mandatory.

```yaml
- name: Validate required application variable
  ansible.builtin.assert:
    that:
      - app_version is defined
    fail_msg: "Application version must be provided"
```

### Troubleshooting Commands

```bash
# Verify inventory groups
ansible-inventory --graph

# Verify inventory variables
ansible-inventory --graph --vars

# Inspect individual host variables
ansible-inventory --host ubuntu

# Check whether a variable is available
ansible all -m debug -a "var=debug_enabled"

# Inspect group variable files
cat group_vars/development.yaml
cat group_vars/production.yaml

# Validate playbook syntax
ansible-playbook site.yaml --syntax-check
```

### Recommended Approach

- Correct missing required variables.
- Verify inventory group membership.
- Verify variable filenames and spelling.
- Use default values only for genuinely optional configurations.
- Do not hide incorrect configurations using unnecessary fallback values.

---

## 17. Practical Tasks

The following exercises are independent, basic Ansible tasks.

They use the existing Ubuntu and Kali managed nodes without requiring additional infrastructure or a complex project.

### Lab Environment

| Machine | Operating System | Role |
| --- | --- | --- |
| Control Node | CentOS Stream 9 | Ansible execution |
| ubuntu | Ubuntu 24.04 LTS | Managed node |
| kali | Kali Linux | Managed node |

### Project Structure

```text
03-variables/
├── ansible.cfg
├── inventory.ini
├── group_vars/
│   ├── all.yaml
│   ├── servers.yaml
│   ├── development.yaml
│   └── production.yaml
├── host_vars/
│   ├── ubuntu.yaml
│   └── kali.yaml
├── vars/
│   └── application.yaml
├── site.yaml
├── precedence.yaml
└── practice.yaml
```

### Task 1 — Basic Variables

Requirements:

- Declare a package name variable.
- Declare a list of packages.
- Declare an application dictionary.
- Display the variables using the debug module.

Use the following values:

| Variable | Value |
| --- | --- |
| package_name | nginx |
| packages | nginx, curl, git |
| application.name | nginx |
| application.port | 8080 |

Expected result:

Ansible displays the declared variables on both managed nodes.

### Task 2 — Variable Files and Precedence

Requirements:

- Define a common variable in `group_vars/all.yaml`.
- Define a host-specific variable in `host_vars/ubuntu.yaml`.
- Define the same variable inside a playbook.
- Override the variable using extra variables.

Example variable:

```yaml
app_port: 8080
```

Execute:

```bash
ansible-playbook precedence.yaml

ansible-playbook precedence.yaml -e '{"app_port":9090}'
```

Expected result:

The extra variable overrides the other variable definitions.

### Task 3 — Facts and Magic Variables

Requirements:

- Display the inventory hostname.
- Display the operating system distribution.
- Display the operating system family.
- Display total memory.
- Display the package manager.

Required variables:

```yaml
inventory_hostname
ansible_facts['distribution']
ansible_facts['os_family']
ansible_facts['memtotal_mb']
ansible_facts['pkg_mgr']
```

Expected result:

Each managed node displays its own system and inventory information.

### Task 4 — Registered Variables

Requirements:

- Execute the `hostname` command.
- Store the command result using `register`.
- Display the command output.
- Display the return code.
- Use `changed_when: false`.

Expected result:

Each managed node displays its hostname and a successful return code.

### Task 5 — Conditionals

Requirements:

- Gather system facts.
- Display a message only on Debian-based systems.
- Display another message only on Red Hat-based systems.

Expected result:

Ubuntu and Kali execute the Debian-specific task and skip the Red Hat-specific task.

### Task 6 — Loops

Requirements:

Create the following directories using a single task and a loop:

```text
/opt/devops
/opt/devops/logs
/opt/devops/config
```

Use the `ansible.builtin.file` module with:

```yaml
state: directory
mode: '0755'
```

Expected result:

All three directories are created on both managed nodes.

### Task 7 — Jinja2 Filters

Requirements:

- Convert an application name to uppercase.
- Display the number of packages in a list.
- Display packages as a comma-separated string.
- Provide a default value for an undefined variable.

Required filters:

```text
upper
length
join
default
```

### Combined Basic Practice

File: `practice.yaml`

```yaml
---
- name: Practice Ansible variables facts and logic
  hosts: servers
  become: true
  gather_facts: true

  vars:
    app_name: nginx

    packages:
      - nginx
      - curl
      - git
      - tree

    directories:
      - /opt/devops
      - /opt/devops/logs
      - /opt/devops/config

  tasks:
    - name: Display server information
      ansible.builtin.debug:
        msg:
          - "Host: {{ inventory_hostname }}"
          - "OS: {{ ansible_facts['distribution'] }}"
          - "RAM: {{ ansible_facts['memtotal_mb'] }} MB"
          - "Package Manager: {{ ansible_facts['pkg_mgr'] }}"

    - name: Install required packages
      ansible.builtin.package:
        name: "{{ packages }}"
        state: present

    - name: Display Debian-based servers
      ansible.builtin.debug:
        msg: "This is a Debian-based server"
      when: ansible_facts['os_family'] == "Debian"

    - name: Display Red Hat-based servers
      ansible.builtin.debug:
        msg: "This is a Red Hat-based server"
      when: ansible_facts['os_family'] == "RedHat"

    - name: Create application directories
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        mode: '0755'
      loop: "{{ directories }}"

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: "{{ app_name }}"
        state: started
        enabled: true

    - name: Check Nginx service status
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display service status
      ansible.builtin.debug:
        msg: "Nginx is {{ nginx_status.stdout | upper }}"

    - name: Display application information
      ansible.builtin.debug:
        msg:
          - "Application: {{ app_name | upper }}"
          - "Version: {{ app_version | default('1.0.0') }}"
          - "Total Packages: {{ packages | length }}"
          - "Packages: {{ packages | join(', ') }}"
          - "Debug: {{ debug_enabled | default(false) }}"
```

### Execute the Playbook

```bash
# Validate syntax
ansible-playbook practice.yaml --syntax-check

# Display targeted hosts
ansible-playbook practice.yaml --list-hosts

# Execute playbook
ansible-playbook practice.yaml

# Override application version
ansible-playbook practice.yaml -e "app_version=2.0.0"

# Execute again to verify idempotency
ansible-playbook practice.yaml -e "app_version=2.0.0"
```

### Verify Results

```bash
# Verify application directories
ansible all -m command -a "ls -ld /opt/devops /opt/devops/logs /opt/devops/config"

# Verify Nginx service
ansible all -m command -a "systemctl is-active nginx"

# Verify Nginx startup configuration
ansible all -m command -a "systemctl is-enabled nginx"

# Verify installed packages
ansible all -m command -a "which nginx curl git tree"
```

Expected result:

- Required packages are installed.
- Application directories exist.
- Nginx is running and enabled.
- System facts are displayed.
- Conditional tasks execute according to the operating system.
- Registered variables display command results.
- Jinja2 filters transform variable values.
- Repeated execution should report no unnecessary changes.

---

## 18. Cheat Sheet

### Variable Management

| Requirement | Syntax or Location |
| --- | --- |
| Declare variables | `vars:` |
| Access variables | `{{ variable }}` |
| Access list item | `{{ packages[0] }}` |
| Access dictionary value | `{{ application.name }}` |
| Common variables | `group_vars/all.yaml` |
| Group variables | `group_vars/<group>.yaml` |
| Host variables | `host_vars/<hostname>.yaml` |
| Load external variables | `vars_files:` |
| Runtime variables | `-e` |
| Capture task result | `register:` |
| Display variable | `ansible.builtin.debug` |
| Highest variable precedence | Extra variables |
| Lowest variable precedence | Role defaults |

### Facts and Magic Variables

| Requirement | Variable |
| --- | --- |
| Gather system facts | `gather_facts: true` |
| Disable fact gathering | `gather_facts: false` |
| Operating system | `ansible_facts['distribution']` |
| Operating system family | `ansible_facts['os_family']` |
| Memory | `ansible_facts['memtotal_mb']` |
| CPU | `ansible_facts['processor_vcpus']` |
| Package manager | `ansible_facts['pkg_mgr']` |
| System hostname | `ansible_facts['hostname']` |
| Inventory hostname | `inventory_hostname` |
| Current host groups | `group_names` |
| All inventory groups | `groups` |
| Access host variables | `hostvars` |
| Playbook directory | `playbook_dir` |

### Registered Variables

| Field | Purpose |
| --- | --- |
| `result.stdout` | Command output |
| `result.stderr` | Error output |
| `result.rc` | Return code |
| `result.stdout_lines` | Output as a list |
| `result.changed` | Task change status |
| `result.failed` | Task failure status |

### Conditionals and Loops

| Requirement | Syntax |
| --- | --- |
| Conditional execution | `when:` |
| Equal | `==` |
| Not equal | `!=` |
| Multiple AND conditions | YAML list or `and` |
| OR condition | `or` |
| Check variable existence | `is defined` |
| Check undefined variable | `is undefined` |
| Repeat task | `loop:` |
| Current loop value | `item` |
| Loop through variable list | `loop: "{{ packages }}"` |
| Access dictionary loop item | `{{ item.name }}` |

### Essential Jinja2 Filters

| Filter | Purpose |
| --- | --- |
| `default()` | Provide fallback value |
| `upper` | Convert to uppercase |
| `lower` | Convert to lowercase |
| `length` | Count items |
| `int` | Convert to integer |
| `string` | Convert to string |
| `bool` | Convert to boolean |
| `join()` | Combine list values |
| `trim` | Remove surrounding whitespace |
| `unique` | Remove duplicate values |
| `sort` | Sort values |

### Essential Commands

```bash
# Display inventory groups
ansible-inventory --graph

# Display inventory groups and variables
ansible-inventory --graph --vars

# Display complete inventory
ansible-inventory --list

# Display host variables
ansible-inventory --host ubuntu

# Display a specific variable
ansible all -m debug -a "var=app_port"

# Gather all facts
ansible all -m setup

# Gather operating system facts
ansible all -m setup -a "filter=ansible_os_family"

# Gather distribution information
ansible all -m setup -a "filter=ansible_distribution"

# Gather memory information
ansible all -m setup -a "filter=ansible_memtotal_mb"

# Gather package manager information
ansible all -m setup -a "filter=ansible_pkg_mgr"

# Execute playbook
ansible-playbook site.yaml

# Validate syntax
ansible-playbook site.yaml --syntax-check

# Override a variable
ansible-playbook site.yaml -e "app_version=2.0.0"

# Pass multiple variables
ansible-playbook site.yaml -e "app_version=2.0.0 environment=development"

# Pass typed variables
ansible-playbook site.yaml -e '{"app_port":8080,"debug_enabled":false}'

# Load extra variables from a file
ansible-playbook site.yaml -e @vars/application.yaml
```

### Basic Variable Template

```yaml
---
- name: Demonstrate variables
  hosts: servers
  gather_facts: false

  vars:
    app_name: nginx

    packages:
      - nginx
      - curl
      - git

  tasks:
    - name: Display application
      ansible.builtin.debug:
        var: app_name

    - name: Display packages
      ansible.builtin.debug:
        msg: "{{ item }}"
      loop: "{{ packages }}"
```

### Basic Facts and Conditional Template

```yaml
---
- name: Demonstrate facts and conditionals
  hosts: servers
  gather_facts: true

  tasks:
    - name: Display operating system
      ansible.builtin.debug:
        var: ansible_facts['distribution']

    - name: Display Debian-based servers
      ansible.builtin.debug:
        msg: "Debian-based server"
      when: ansible_facts['os_family'] == "Debian"
```

### Basic Registered Variable Template

```yaml
---
- name: Demonstrate registered variables
  hosts: servers
  gather_facts: false

  tasks:
    - name: Check hostname
      ansible.builtin.command: hostname
      register: hostname_result
      changed_when: false

    - name: Display hostname
      ansible.builtin.debug:
        var: hostname_result.stdout
```

### Basic Undefined Variable Template

```yaml
---
- name: Handle optional variables
  hosts: servers
  gather_facts: false

  tasks:
    - name: Display application configuration
      ansible.builtin.debug:
        msg:
          - "Version: {{ app_version | default('1.0.0') }}"
          - "Port: {{ app_port | default(8080) }}"
          - "Debug: {{ debug_enabled | default(false) }}"
```
