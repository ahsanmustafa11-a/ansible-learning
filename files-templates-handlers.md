# Phase 4 — Ansible Files, Templates and Handlers

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. File Module](#2-file-module)
- [3. Copy Module](#3-copy-module)
- [4. Fetch Module](#4-fetch-module)
- [5. Lineinfile Module](#5-lineinfile-module)
- [6. Blockinfile Module](#6-blockinfile-module)
- [7. Jinja2 Templates](#7-jinja2-templates)
- [8. Dynamic Configuration Files](#8-dynamic-configuration-files)
- [9. Handlers and Notifications](#9-handlers-and-notifications)
- [10. Configuration Validation](#10-configuration-validation)
- [11. Module Comparison](#11-module-comparison)
- [12. Production Best Practices](#12-production-best-practices)
- [13. Practical Tasks and Solutions](#13-practical-tasks-and-solutions)
- [14. Cheat Sheet](#14-cheat-sheet)

---

## 1. Introduction

Ansible provides several modules for managing files, directories, permissions and application configurations across managed nodes.

Instead of manually connecting to each server and modifying configuration files, DevOps engineers can automate these operations using Ansible playbooks.

### Common DevOps Use Cases

- Create application directories.
- Manage file permissions and ownership.
- Distribute configuration files.
- Retrieve server logs and configurations.
- Modify existing configuration settings.
- Generate dynamic configuration files.
- Restart or reload services when configurations change.
- Validate configurations before deployment.

### Configuration Management Workflow

```mermaid
flowchart TD
    A[Define Variables] --> B[Generate Configuration]
    B --> C[Validate Configuration]
    C --> D[Deploy Configuration]
    D --> E{Configuration Changed?}
    E -->|Yes| F[Notify Handler]
    F --> G[Restart or Reload Service]
    E -->|No| H[No Service Action Required]
```

---

## 2. File Module

The `ansible.builtin.file` module manages files, directories, permissions, ownership and symbolic links.

It does not manage the actual content of a file.

### Common Parameters

| Parameter | Description |
| --- | --- |
| `path` | Target file or directory |
| `state` | Desired filesystem state |
| `owner` | File owner |
| `group` | File group |
| `mode` | File permissions |
| `recurse` | Apply attributes recursively |
| `src` | Source path for a symbolic or hard link |

### File States

| State | Description |
| --- | --- |
| `directory` | Create a directory |
| `file` | Manage an existing file |
| `touch` | Create an empty file or update timestamps |
| `absent` | Remove a file or directory |
| `link` | Create a symbolic link |
| `hard` | Create a hard link |

### Create a Directory

```yaml
- name: Create application directory
  ansible.builtin.file:
    path: /opt/application
    state: directory
    owner: root
    group: root
    mode: '0755'
```

### Create an Empty File

```yaml
- name: Create configuration file
  ansible.builtin.file:
    path: /opt/application/app.conf
    state: touch
    mode: '0644'
    access_time: preserve
    modification_time: preserve
```

Preserving timestamps avoids unnecessary changes on repeated executions.

### Change File Permissions

```yaml
- name: Manage configuration permissions
  ansible.builtin.file:
    path: /opt/application/app.conf
    owner: root
    group: root
    mode: '0644'
    state: file
```

### Remove a File

```yaml
- name: Remove unused configuration
  ansible.builtin.file:
    path: /opt/application/old.conf
    state: absent
```

### Create a Symbolic Link

```yaml
- name: Create application symbolic link
  ansible.builtin.file:
    src: /opt/application
    path: /opt/current-app
    state: link
```

### Common Linux Permissions

| Permission | Description |
| --- | --- |
| `0644` | Owner read/write, others read |
| `0600` | Owner read/write only |
| `0755` | Owner full access, others read/execute |
| `0700` | Owner full access only |
| `0770` | Owner and group full access |
| `0400` | Owner read-only |

Always quote permission values in YAML.

### DevOps Usage

- Prepare deployment directories.
- Manage configuration permissions.
- Protect sensitive files.
- Manage symbolic links.
- Remove obsolete files.

---

## 3. Copy Module

The `ansible.builtin.copy` module copies files from the control node to managed nodes.

It can also create files using inline content.

### Common Parameters

| Parameter | Description |
| --- | --- |
| `src` | Source file or directory |
| `dest` | Destination path |
| `content` | Inline file content |
| `owner` | Destination file owner |
| `group` | Destination file group |
| `mode` | Destination permissions |
| `backup` | Back up an existing file before changing it |
| `remote_src` | Source already exists on the managed node |
| `force` | Control replacement of existing files |
| `validate` | Validate file content before replacement |

### Copy a Static File

```yaml
- name: Deploy application configuration
  ansible.builtin.copy:
    src: files/app.conf
    dest: /opt/application/app.conf
    owner: root
    group: root
    mode: '0644'
    backup: true
```

### Create a File Using Inline Content

```yaml
- name: Create application configuration
  ansible.builtin.copy:
    content: |
      APP_NAME=nginx
      APP_PORT=8080
      ENVIRONMENT=development
    dest: /opt/application/app.conf
    mode: '0644'
```

### Copy a File Within a Managed Node

```yaml
- name: Back up application configuration
  ansible.builtin.copy:
    src: /opt/application/app.conf
    dest: /opt/application/app.conf.bak
    remote_src: true
    mode: '0644'
```

By default, `copy` reads the source file from the control node.

With `remote_src: true`, the source file is read from the managed node.

### Copy Without Overwriting an Existing File

```yaml
- name: Deploy initial configuration
  ansible.builtin.copy:
    src: files/app.conf
    dest: /opt/application/app.conf
    force: false
    mode: '0644'
```

### Important Considerations

- The destination parent directory must exist when copying a single file.
- Use either `src` or `content`, not both.
- The module normally reports changes only when content or managed attributes differ.
- Use the `template` module when configuration content contains dynamic variables.

---

## 4. Fetch Module

The `ansible.builtin.fetch` module retrieves files from managed nodes to the control node.

It performs the opposite operation of the `copy` module.

### Common Parameters

| Parameter | Description |
| --- | --- |
| `src` | Source file on the managed node |
| `dest` | Destination on the control node |
| `flat` | Control destination directory structure |
| `fail_on_missing` | Fail when the source file is missing or unreadable |
| `validate_checksum` | Verify file integrity |

### Fetch a File

```yaml
- name: Retrieve operating system information
  ansible.builtin.fetch:
    src: /etc/os-release
    dest: ./collected/
    flat: false
```

Generated directory structure:

```text
collected/
├── ubuntu/
│   └── etc/
│       └── os-release
└── kali/
    └── etc/
        └── os-release
```

### Fetch Files Using Host-Specific Names

```yaml
- name: Retrieve application configuration
  ansible.builtin.fetch:
    src: /opt/application/app.conf
    dest: "./collected/{{ inventory_hostname }}-app.conf"
    flat: true
```

Generated files:

```text
collected/
├── ubuntu-app.conf
└── kali-app.conf
```

Using `inventory_hostname` prevents files from different servers from overwriting each other.

### Copy vs Fetch

```mermaid
flowchart LR
    A[Control Node] -->|copy| B[Managed Node]
    B -->|fetch| A
```

| Module | Source | Destination |
| --- | --- | --- |
| `copy` | Control node | Managed node |
| `fetch` | Managed node | Control node |

### DevOps Usage

- Collect application logs.
- Retrieve configuration files.
- Collect troubleshooting information.
- Retrieve reports and audit files.

---

## 5. Lineinfile Module

The `ansible.builtin.lineinfile` module adds, modifies or removes individual lines inside a file.

It is useful when only a specific configuration setting needs to be changed without replacing the complete file.

### Common Parameters

| Parameter | Description |
| --- | --- |
| `path` | Target file |
| `line` | Desired line content |
| `regexp` | Regular expression to identify a line |
| `state` | Present or absent |
| `create` | Create the file if missing |
| `backup` | Back up the file before changing it |
| `insertafter` | Insert after a matching line |
| `insertbefore` | Insert before a matching line |
| `validate` | Validate the modified file |

### Add a Line

```yaml
- name: Add application version
  ansible.builtin.lineinfile:
    path: /opt/application/app.conf
    line: 'APP_VERSION=1.0.0'
    state: present
```

If the exact line already exists, Ansible does not add it again.

### Modify an Existing Line

```yaml
- name: Update application port
  ansible.builtin.lineinfile:
    path: /opt/application/app.conf
    regexp: '^APP_PORT='
    line: 'APP_PORT=9090'
    state: present
    backup: true
```

Before:

```ini
APP_NAME=nginx
APP_PORT=8080
ENVIRONMENT=development
```

After:

```ini
APP_NAME=nginx
APP_PORT=9090
ENVIRONMENT=development
```

Only the matching configuration line is modified.

### Remove a Line

```yaml
- name: Remove debug configuration
  ansible.builtin.lineinfile:
    path: /opt/application/app.conf
    regexp: '^DEBUG='
    state: absent
```

### Insert After a Specific Line

```yaml
- name: Add log level
  ansible.builtin.lineinfile:
    path: /opt/application/app.conf
    insertafter: '^APP_NAME='
    line: 'LOG_LEVEL=info'
    state: present
```

### Insert Before a Specific Line

```yaml
- name: Add application version
  ansible.builtin.lineinfile:
    path: /opt/application/app.conf
    insertbefore: '^ENVIRONMENT='
    line: 'APP_VERSION=1.0.0'
    state: present
```

### Create a File if Missing

```yaml
- name: Create configuration with environment
  ansible.builtin.lineinfile:
    path: /opt/application/environment.conf
    line: 'ENVIRONMENT=development'
    create: true
    mode: '0644'
```

The parent directory must already exist.

### Use Variables with Lineinfile

```yaml
vars:
  app_port: 8080

tasks:
  - name: Configure application port
    ansible.builtin.lineinfile:
      path: /opt/application/app.conf
      regexp: '^APP_PORT='
      line: "APP_PORT={{ app_port }}"
```

### Basic Regular Expressions

| Expression | Description |
| --- | --- |
| `^APP_PORT=` | Line starts with APP_PORT= |
| `^DEBUG=` | Line starts with DEBUG= |
| `^#` | Line starts with a comment |
| `^$` | Empty line |
| `.*` | Zero or more characters |
| `\s*` | Zero or more whitespace characters |
| `$` | End of line |

### Important Considerations

- If multiple lines match `regexp`, the last matching line is normally replaced when using `state: present`.
- If no line matches, the desired line is inserted.
- With `state: absent`, matching lines are removed.
- Write regular expressions that match both the original and desired configuration.
- Use `backup: true` when modifying important files.
- Prefer dedicated modules when available.

### DevOps Usage

| Configuration File | Possible Usage |
| --- | --- |
| `/etc/hosts` | Manage hostname mappings |
| `/etc/ssh/sshd_config` | Manage individual SSH settings |
| `/etc/sysctl.conf` | Manage kernel settings |
| Application `.env` files | Manage environment variables |
| Application `.conf` files | Modify configuration settings |

Critical system configurations should be validated before applying changes.

---

## 6. Blockinfile Module

The `ansible.builtin.blockinfile` module adds, modifies or removes a block of multiple lines inside a file.

Ansible uses markers to identify and manage the block during subsequent executions.

### Common Parameters

| Parameter | Description |
| --- | --- |
| `path` | Target configuration file |
| `block` | Multiple lines of content |
| `marker` | Identifies the managed block |
| `state` | Present or absent |
| `create` | Create the file if missing |
| `backup` | Back up the file before changing it |
| `insertafter` | Insert after a matching line |
| `insertbefore` | Insert before a matching line |
| `validate` | Validate the modified file |

### Add a Configuration Block

```yaml
- name: Configure application logging
  ansible.builtin.blockinfile:
    path: /opt/application/app.conf
    block: |
      LOG_LEVEL=info
      LOG_DIRECTORY=/var/log/application
      LOG_ENABLED=true
    state: present
```

Generated configuration:

```ini
# BEGIN ANSIBLE MANAGED BLOCK
LOG_LEVEL=info
LOG_DIRECTORY=/var/log/application
LOG_ENABLED=true
# END ANSIBLE MANAGED BLOCK
```

### Custom Block Markers

```yaml
- name: Configure application monitoring
  ansible.builtin.blockinfile:
    path: /opt/application/app.conf
    marker: "# {mark} MONITORING CONFIGURATION"
    block: |
      MONITORING_ENABLED=true
      MONITORING_PORT=9100
```

Generated configuration:

```ini
# BEGIN MONITORING CONFIGURATION
MONITORING_ENABLED=true
MONITORING_PORT=9100
# END MONITORING CONFIGURATION
```

The `{mark}` placeholder is replaced with `BEGIN` and `END`.

Always retain this placeholder when defining custom markers.

### Manage Multiple Blocks

```yaml
- name: Configure logging
  ansible.builtin.blockinfile:
    path: /opt/application/app.conf
    marker: "# {mark} LOGGING CONFIGURATION"
    block: |
      LOG_LEVEL=info
      LOG_ENABLED=true

- name: Configure monitoring
  ansible.builtin.blockinfile:
    path: /opt/application/app.conf
    marker: "# {mark} MONITORING CONFIGURATION"
    block: |
      MONITORING_ENABLED=true
      MONITORING_PORT=9100
```

Use unique markers for each block in the same file.

Otherwise, one task may overwrite the block managed by another task.

### Remove a Managed Block

```yaml
- name: Remove monitoring configuration
  ansible.builtin.blockinfile:
    path: /opt/application/app.conf
    marker: "# {mark} MONITORING CONFIGURATION"
    state: absent
```

### Use Variables Inside a Block

```yaml
vars:
  log_level: info
  log_directory: /var/log/application

tasks:
  - name: Configure application logging
    ansible.builtin.blockinfile:
      path: /opt/application/app.conf
      marker: "# {mark} LOGGING CONFIGURATION"
      block: |
        LOG_LEVEL={{ log_level }}
        LOG_DIRECTORY={{ log_directory }}
```

### Lineinfile vs Blockinfile

| Feature | lineinfile | blockinfile |
| --- | --- | --- |
| Manage individual lines | Yes | No |
| Manage multiple related lines | No | Yes |
| Uses block markers | No | Yes |
| Modify existing settings | Yes | Within managed blocks |
| Supports variables | Yes | Yes |
| Supports backup | Yes | Yes |
| Supports validation | Yes | Yes |

### DevOps Usage

- Manage application configuration sections.
- Manage related environment variables.
- Maintain logging configurations.
- Maintain monitoring configurations.
- Add managed sections to existing files.

The marker syntax must be compatible with the target configuration file format.

---

## 7. Jinja2 Templates

Jinja2 is a templating engine used by Ansible to generate dynamic files using variables, conditions, loops and filters.

Ansible uses the `ansible.builtin.template` module to render Jinja2 templates and deploy the generated files to managed nodes.

Jinja2 template files commonly use the `.j2` extension.

### Why Use Templates?

Static configuration files contain fixed values.

Dynamic configuration files contain values that can change depending on the host, environment or runtime variables.

Instead of maintaining separate configuration files for every server, a single template can generate different configurations.

### Template Workflow

```mermaid
flowchart LR
    A[Ansible Variables] --> C[Jinja2 Rendering]
    B[Template File .j2] --> C
    C --> D[Generated Configuration]
    D --> E[Managed Node]
```

### Common Template Parameters

| Parameter | Description |
| --- | --- |
| `src` | Source Jinja2 template |
| `dest` | Destination file |
| `owner` | Destination owner |
| `group` | Destination group |
| `mode` | Destination permissions |
| `backup` | Back up an existing file before changing it |
| `validate` | Validate generated configuration |
| `force` | Control replacement of existing files |

### Basic Template

File: `templates/app.conf.j2`

```jinja2
APP_NAME={{ app_name }}
APP_PORT={{ app_port }}
ENVIRONMENT={{ environment }}
```

### Playbook Example

```yaml
---
- name: Deploy dynamic configuration
  hosts: servers
  become: true

  vars:
    app_name: nginx
    app_port: 8080
    environment: development

  tasks:
    - name: Generate application configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/application/app.conf
        owner: root
        group: root
        mode: '0644'
```

The destination directory must already exist.

### Generated Configuration

```ini
APP_NAME=nginx
APP_PORT=8080
ENVIRONMENT=development
```

The generated file contains the actual values rather than Jinja2 expressions.

### Jinja2 Syntax

| Syntax | Description |
| --- | --- |
| `{{ variable }}` | Display a variable |
| `{% if condition %}` | Conditional statement |
| `{% elif condition %}` | Additional condition |
| `{% else %}` | Alternative condition |
| `{% endif %}` | End conditional |
| `{% for item in items %}` | Start loop |
| `{% endfor %}` | End loop |
| `{# comment #}` | Template comment |
| `{{ variable \| filter }}` | Apply a filter |

### Jinja2 Variables

```jinja2
APP_NAME={{ app_name }}
APP_VERSION={{ app_version }}
APP_PORT={{ app_port }}
```

### Jinja2 Conditions

Template:

```jinja2
{% if debug_enabled | bool %}
DEBUG=true
LOG_LEVEL=debug
{% else %}
DEBUG=false
LOG_LEVEL=info
{% endif %}
```

Variables:

```yaml
debug_enabled: false
```

Generated configuration:

```ini
DEBUG=false
LOG_LEVEL=info
```

### Jinja2 Loops

Variables:

```yaml
allowed_hosts:
  - localhost
  - app.example.com
  - api.example.com
```

Template:

```jinja2
{% for host in allowed_hosts %}
ALLOWED_HOST={{ host }}
{% endfor %}
```

Generated configuration:

```ini
ALLOWED_HOST=localhost
ALLOWED_HOST=app.example.com
ALLOWED_HOST=api.example.com
```

This is an illustrative text format. Actual application configuration formats may require different list syntax.

### Jinja2 Filters

```jinja2
APP_NAME={{ app_name | upper }}
APP_PORT={{ app_port | default(8080) }}
APP_VERSION={{ app_version | default('1.0.0') }}
DEBUG={{ debug_enabled | default(false) | bool | lower }}
```

### Jinja2 Comments

```jinja2
{# This comment is not included in the generated file #}

# This comment appears in the generated file
APP_NAME={{ app_name }}
```

### Ansible Facts Inside Templates

```jinja2
HOSTNAME={{ inventory_hostname }}
OPERATING_SYSTEM={{ ansible_facts['distribution'] }}
MEMORY_MB={{ ansible_facts['memtotal_mb'] }}
```

System facts must be gathered before using them in a template.

### Copy vs Template

| Feature | copy | template |
| --- | --- | --- |
| Deploy static files | Yes | Yes |
| Render Jinja2 variables inside source files | No | Yes |
| Dynamic configuration | Not intended for this purpose | Yes |
| Supports conditions inside source files | No | Yes |
| Supports loops inside source files | No | Yes |
| Supports permissions | Yes | Yes |
| Supports backup | Yes | Yes |
| Supports validation | Yes | Yes |

Use `copy` for static files and `template` for dynamically generated configuration files.

---

## 8. Dynamic Configuration Files

Dynamic configuration files are generated using Ansible variables, inventory variables, facts and Jinja2 templates.

The same template can produce different configurations for different managed nodes.

### Host-Specific Configuration

File: `host_vars/ubuntu.yaml`

```yaml
app_port: 8080
environment: development
```

File: `host_vars/kali.yaml`

```yaml
app_port: 9090
environment: testing
```

### Common Template

File: `templates/app.conf.j2`

```jinja2
# Managed by Ansible

HOSTNAME={{ inventory_hostname }}
APP_PORT={{ app_port }}
ENVIRONMENT={{ environment }}
```

### Playbook Example

```yaml
---
- name: Deploy host-specific configuration
  hosts: servers
  become: true
  gather_facts: false

  tasks:
    - name: Generate host configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/application/app.conf
        mode: '0644'
```

### Generated Configuration on Ubuntu

```ini
# Managed by Ansible

HOSTNAME=ubuntu
APP_PORT=8080
ENVIRONMENT=development
```

### Generated Configuration on Kali

```ini
# Managed by Ansible

HOSTNAME=kali
APP_PORT=9090
ENVIRONMENT=testing
```

These files contain example application settings. They do not automatically configure actual network listeners or services.

### Runtime Configuration

Variables can also be passed during playbook execution.

```bash
ansible-playbook template.yaml -e '{"app_port":8000}'
```

The extra variable overrides the existing `app_port` value for targeted hosts.

### Common Variable Sources for Templates

| Variable Source | Purpose |
| --- | --- |
| `vars` | Play-specific configuration |
| `group_vars` | Shared environment configuration |
| `host_vars` | Host-specific configuration |
| `vars_files` | External application settings |
| Extra variables | Runtime configuration |
| Ansible facts | System information |
| Magic variables | Inventory and execution information |

### DevOps Usage

Templates are commonly used for:

- Nginx configuration files.
- Apache configuration files.
- Systemd service definitions.
- Application environment files.
- Monitoring agent configurations.
- Application configuration files.
- Docker Compose configuration files.

At scale, common configurations are generally maintained using group variables, dynamic inventory and reusable automation rather than individual configuration files for every server.

---

## 9. Handlers and Notifications

Handlers are special Ansible tasks that execute when notified by another task reporting a change.

They are commonly used to restart or reload services after configuration changes.

### Why Use Handlers?

Without handlers, a service may restart every time a playbook executes, even when its configuration has not changed.

Handlers help prevent unnecessary service restarts and maintain idempotency.

### Handler Workflow

```mermaid
flowchart TD
    A[Execute Configuration Task] --> B{Task Reports Changed?}
    B -->|Yes| C[Notify Handler]
    C --> D[Execute Handler]
    B -->|No| E[Handler Not Notified]
```

### Basic Handler Example

```yaml
---
- name: Configure Nginx
  hosts: servers
  become: true

  tasks:
    - name: Deploy Nginx configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        mode: '0644'
        validate: '/usr/sbin/nginx -t -c %s'
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

This example assumes Nginx is installed and running, and the source file is a complete, valid Nginx configuration.

### Important Keywords

| Keyword | Description |
| --- | --- |
| `handlers` | Defines handler tasks |
| `notify` | Notifies a handler when a task reports a change |
| `listen` | Defines a notification topic for handlers |
| `meta: flush_handlers` | Executes pending handlers immediately |
| `force_handlers` | Allows notified handlers to run despite certain task failures |

### Without a Handler

```yaml
tasks:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

The service restarts whenever this task executes successfully.

### With a Handler

```yaml
tasks:
  - name: Update Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: '/usr/sbin/nginx -t -c %s'
    notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

The handler is notified only when the configuration task reports a change.

### Multiple Tasks Notifying the Same Handler

```yaml
tasks:
  - name: Deploy main configuration
    ansible.builtin.copy:
      src: files/nginx.conf
      dest: /etc/nginx/nginx.conf
      validate: '/usr/sbin/nginx -t -c %s'
    notify: Reload Nginx

  - name: Deploy application configuration
    ansible.builtin.copy:
      src: files/application.conf
      dest: /etc/nginx/conf.d/application.conf
    notify: Reload Nginx

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

Even if both tasks report changes, the same handler normally executes only once per host at the next handler execution point.

The second file is an Nginx configuration fragment. It requires validation in the context of the complete Nginx configuration.

### Notify Multiple Handlers

```yaml
tasks:
  - name: Deploy application configuration
    ansible.builtin.template:
      src: templates/app.conf.j2
      dest: /opt/application/app.conf
    notify:
      - Display configuration update
      - Display deployment message

handlers:
  - name: Display configuration update
    ansible.builtin.debug:
      msg: "Application configuration changed"

  - name: Display deployment message
    ansible.builtin.debug:
      msg: "Configuration deployment completed"
```

Handlers execute in their definition order, not the order listed under `notify`.

### Handler Listen

The `listen` keyword allows handlers to subscribe to a common notification topic.

```yaml
tasks:
  - name: Deploy application configuration
    ansible.builtin.template:
      src: templates/app.conf.j2
      dest: /opt/application/app.conf
    notify: application configuration changed

handlers:
  - name: Display update message
    ansible.builtin.debug:
      msg: "Configuration updated"
    listen: application configuration changed

  - name: Display deployment message
    ansible.builtin.debug:
      msg: "Deployment completed"
    listen: application configuration changed
```

This is useful when multiple handlers need to respond to the same event.

### Handler Execution Timing

Handlers normally execute after the relevant play task section finishes.

To execute pending handlers immediately:

```yaml
tasks:
  - name: Deploy Nginx configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: '/usr/sbin/nginx -t -c %s'
    notify: Reload Nginx

  - name: Execute pending handlers
    ansible.builtin.meta: flush_handlers

  - name: Verify Nginx service
    ansible.builtin.command: systemctl is-active nginx
    changed_when: false

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

This is useful when subsequent tasks depend on the updated service configuration.

### Handlers and Task Failure

By default, if a later task fails on a host before its notified handlers execute, those pending handlers may not run on that host.

Ansible provides:

```yaml
force_handlers: true
```

This allows notified handlers to execute despite certain task failures.

Unreachable hosts and other errors may still prevent handler execution.

Do not enable forced handlers unnecessarily, especially when configuration validation has failed.

### Service States

| State | Description |
| --- | --- |
| `started` | Ensure the service is running |
| `stopped` | Ensure the service is stopped |
| `restarted` | Restart the service |
| `reloaded` | Reload the service configuration |

### Restart vs Reload

| Restart | Reload |
| --- | --- |
| Stops and starts the service | Requests configuration reload |
| May interrupt active connections | Often preserves active connections |
| Useful when reload is unsupported | Preferred when supported and appropriate |
| Can cause service downtime | Generally less disruptive |

Not every service supports reloading.

### Important Handler Rules

- Handlers require notification.
- Notification occurs when a task reports `changed`.
- Handler names must match the notification name or listen topic.
- Multiple notifications are normally deduplicated before execution.
- Handlers are host-specific.
- Handlers can use normal Ansible modules.
- Handlers do not automatically validate configurations.
- Use handlers for configuration-dependent actions rather than unconditional service restarts.

---

## 10. Configuration Validation

Configuration validation checks whether a configuration file is valid before replacing an existing file or restarting a service.

Invalid configurations can cause service failures and application downtime.

### Validation Workflow

```mermaid
flowchart TD
    A[Generate Temporary Configuration] --> B[Validate Configuration]
    B --> C{Validation Successful?}
    C -->|Yes| D[Replace Destination File]
    D --> E[Notify Handler if Changed]
    C -->|No| F[Fail Task]
    F --> G[Preserve Existing Destination File]
```

### Validate Parameter

The following modules support the `validate` parameter:

| Module | Validation Support |
| --- | --- |
| `copy` | Yes |
| `template` | Yes |
| `lineinfile` | Yes |
| `blockinfile` | Yes |

The validation command must include `%s`.

Ansible replaces `%s` with the path of a temporary candidate configuration file.

If validation fails, Ansible does not install that candidate file.

### Validate Nginx Configuration

```yaml
- name: Deploy validated Nginx configuration
  ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    mode: '0644'
    backup: true
    validate: '/usr/sbin/nginx -t -c %s'
  notify: Reload Nginx
```

The validation command checks the generated Nginx configuration before replacing the existing file.

This command is intended for a complete Nginx configuration, not an individual server block or configuration fragment.

### Validate SSH Configuration

```yaml
- name: Deploy validated SSH configuration
  ansible.builtin.copy:
    src: files/sshd_config
    dest: /etc/ssh/sshd_config
    mode: '0600'
    backup: true
    validate: '/usr/sbin/sshd -t -f %s'
```

This example assumes the SSH server and required runtime environment are available.

SSH configuration changes should be tested carefully to avoid losing remote access.

### Validate Sudoers Configuration

```yaml
- name: Deploy validated sudoers configuration
  ansible.builtin.copy:
    src: files/deploy-sudoers
    dest: /etc/sudoers.d/deploy
    owner: root
    group: root
    mode: '0440'
    validate: '/usr/sbin/visudo -cf %s'
```

The `visudo` command checks the candidate file for valid sudoers syntax.

### Validate Using the Command Module

```yaml
- name: Validate installed Nginx configuration
  ansible.builtin.command: /usr/sbin/nginx -t
  register: nginx_validation
  changed_when: false

- name: Display validation result
  ansible.builtin.debug:
    var: nginx_validation.stderr
```

The command module validates the configuration currently installed on the managed node.

Unlike the `validate` parameter, this does not automatically prevent an invalid file from being installed beforehand.

### Common Validation Commands

| Service | Validation Command |
| --- | --- |
| Nginx | `nginx -t` |
| Nginx candidate file | `nginx -t -c <file>` |
| SSH | `sshd -t` |
| SSH candidate file | `sshd -t -f <file>` |
| Apache on Debian | `apache2ctl configtest` |
| Apache on Red Hat | `httpd -t` |
| Sudoers | `visudo -cf <file>` |
| Systemd unit | `systemd-analyze verify <unit-file>` |

Executable paths and validation requirements can vary between operating systems.

### Validation vs Syntax Check

| Validation Type | Purpose |
| --- | --- |
| `ansible-playbook --syntax-check` | Check Ansible playbook syntax |
| `ansible-playbook --check` | Preview supported changes |
| `ansible-playbook --diff` | Display file content differences |
| Module `validate` parameter | Validate candidate configuration before installation |
| Service validation command | Validate application or service configuration |

A successful Ansible syntax check does not guarantee that an application configuration is valid.

### Important Considerations

- The validation command must exist on the managed node.
- Use `%s` when defining the module's validation command.
- Shell pipes and redirection are not supported directly by `validate`.
- Validation commands must match the target configuration format.
- Some configuration fragments require validation within the complete configuration.
- Syntax validation does not guarantee that an application will operate correctly.
- Perform service or application health checks after deployment.

---

## 11. Module Comparison

| Module | Purpose | Scope |
| --- | --- | --- |
| `file` | Manage directories, permissions and ownership | Filesystem attributes |
| `copy` | Deploy static files | Entire file |
| `fetch` | Retrieve remote files | Entire file |
| `template` | Generate dynamic configurations | Entire file |
| `lineinfile` | Modify individual configuration lines | Single line |
| `blockinfile` | Manage configuration sections | Multiple lines |
| `replace` | Replace matching text using regular expressions | Multiple occurrences |
| `stat` | Retrieve file information | File metadata |
| `service` | Manage service state | System service |

### Replace Module — Quick Overview

The `replace` module replaces matching text throughout a file using regular expressions.

```yaml
- name: Replace old application domain
  ansible.builtin.replace:
    path: /opt/application/app.conf
    regexp: 'old\.example\.com'
    replace: 'new.example.com'
    backup: true
```

Unlike `lineinfile`, the `replace` module can replace multiple matching occurrences.

### Stat Module — Quick Overview

The `stat` module retrieves information about a file or directory.

```yaml
- name: Check application configuration
  ansible.builtin.stat:
    path: /opt/application/app.conf
  register: config_file

- name: Display configuration status
  ansible.builtin.debug:
    msg: "Configuration file exists"
  when: config_file.stat.exists
```

### Module Selection

| Requirement | Recommended Module |
| --- | --- |
| Create a directory | `file` |
| Change permissions | `file` |
| Deploy an existing static file | `copy` |
| Create a file using inline content | `copy` |
| Retrieve a remote file | `fetch` |
| Generate configuration using variables | `template` |
| Modify a specific setting | `lineinfile` |
| Manage a configuration section | `blockinfile` |
| Replace multiple matching values | `replace` |
| Check whether a file exists | `stat` |
| Reload a service after configuration changes | Handler with `service` |

---

## 12. Production Best Practices

### Use Dedicated Modules

Prefer Ansible modules instead of shell commands when suitable modules exist.

Avoid:

```yaml
- name: Create directory
  ansible.builtin.shell: mkdir -p /opt/application
```

Prefer:

```yaml
- name: Create directory
  ansible.builtin.file:
    path: /opt/application
    state: directory
    mode: '0755'
```

### Use Templates for Dynamic Configurations

```yaml
- name: Deploy application configuration
  ansible.builtin.template:
    src: templates/app.conf.j2
    dest: /opt/application/app.conf
    mode: '0644'
```

### Use Handlers for Service Changes

```yaml
notify: Reload Nginx
```

Avoid restarting services unnecessarily during every playbook execution.

### Back Up Important Configurations

```yaml
backup: true
```

Backups are useful for recovery but do not provide automatic rollback.

Protect backups that contain sensitive configuration values.

### Validate Before Deployment

```yaml
validate: '/usr/sbin/nginx -t -c %s'
```

Prevent invalid candidate configurations from replacing existing files.

### Manage File Permissions

```yaml
owner: root
group: root
mode: '0644'
```

For files containing sensitive information:

```yaml
mode: '0600'
```

### Avoid Hardcoded Secrets

Do not store plaintext passwords, API tokens or private keys in Git repositories.

Use Ansible Vault or an appropriate secrets management system.

Disable diff output for sensitive configuration tasks when necessary.

```yaml
diff: false
```

### Test Before Applying Changes

```bash
ansible-playbook site.yaml --syntax-check

ansible-playbook site.yaml --check --diff

ansible-playbook site.yaml --limit ubuntu
```

Check mode is a preview and does not guarantee that normal execution will succeed.

### Maintain Idempotency

Repeated playbook execution should avoid unnecessary file changes and service restarts.

Avoid adding changing timestamps or other constantly changing values to templates unless required.

### Configuration Ownership

Avoid using `copy`, `template`, `lineinfile` and `blockinfile` to manage the same configuration content independently.

For example, deploying a complete file using `template` can overwrite changes previously made by `lineinfile`.

Choose one consistent configuration management approach.

### Version Control

Store the following in Git:

- Playbooks.
- Templates.
- Non-sensitive variable files.
- Static configuration files.
- Documentation.

Review configuration changes before applying them to production.

---

## 13. Practical Tasks and Solutions

The following exercises are independent, basic Ansible tasks.

They use existing managed nodes without requiring additional infrastructure or a complex deployment project.

### Lab Environment

| Machine | Operating System | Role |
| --- | --- | --- |
| Control Node | CentOS Stream 9 | Ansible controller |
| ubuntu | Ubuntu 24.04 LTS | Managed node |
| kali | Kali Linux | Managed node |

Inventory group:

```ini
[servers]
```

Use the existing working inventory and SSH configuration.

### Lab Preparation

```bash
cd /opt/ansible

mkdir -p 04-files-templates-handlers

cd 04-files-templates-handlers

cp ../03-variables/ansible.cfg .
cp ../03-variables/inventory.ini .

mkdir -p files templates

ansible all -m ping
```

### Directory Structure

```text
04-files-templates-handlers/
├── ansible.cfg
├── inventory.ini
├── files/
│   └── app.conf
├── templates/
│   ├── app.conf.j2
│   ├── host-info.conf.j2
│   └── nginx.conf.j2
├── setup.yaml
├── configure.yaml
├── remove-block.yaml
├── template.yaml
├── dynamic-config.yaml
├── handlers.yaml
└── validation.yaml
```

Additional directories such as `collected/` are created when required.

---

### Task 1 — File and Copy Modules

#### Requirements

- Create `/opt/phase4`.
- Create a static application configuration.
- Copy the configuration to both managed nodes.
- Set file permissions to `0644`.

#### Solution

File: `files/app.conf`

```ini
APP_NAME=nginx
APP_PORT=8080
ENVIRONMENT=development
DEBUG=true
```

File: `setup.yaml`

```yaml
---
- name: Prepare application configuration
  hosts: servers
  become: true
  gather_facts: false

  tasks:
    - name: Create application directory
      ansible.builtin.file:
        path: /opt/phase4
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Deploy static application configuration
      ansible.builtin.copy:
        src: files/app.conf
        dest: /opt/phase4/app.conf
        owner: root
        group: root
        mode: '0644'
```

#### Execution

```bash
ansible-playbook setup.yaml --syntax-check

ansible-playbook setup.yaml
```

#### Verification

```bash
ansible all -m command -a "ls -ld /opt/phase4"

ansible all -m command -a "cat /opt/phase4/app.conf"
```

Expected configuration:

```ini
APP_NAME=nginx
APP_PORT=8080
ENVIRONMENT=development
DEBUG=true
```

---

### Task 2 — Lineinfile, Blockinfile and Fetch

#### Requirements

- Change `APP_PORT` from 8080 to 9090.
- Change `ENVIRONMENT` to production.
- Remove the `DEBUG` configuration.
- Add `APP_VERSION=1.0.0`.
- Add a logging configuration block.
- Retrieve the configuration from both servers.
- Verify idempotency.

Complete Task 1 before executing this playbook.

#### Solution

File: `configure.yaml`

```yaml
---
- name: Modify application configuration
  hosts: servers
  become: true
  gather_facts: false

  tasks:
    - name: Change application port
      ansible.builtin.lineinfile:
        path: /opt/phase4/app.conf
        regexp: '^APP_PORT='
        line: 'APP_PORT=9090'
        state: present

    - name: Change application environment
      ansible.builtin.lineinfile:
        path: /opt/phase4/app.conf
        regexp: '^ENVIRONMENT='
        line: 'ENVIRONMENT=production'
        state: present

    - name: Remove debug configuration
      ansible.builtin.lineinfile:
        path: /opt/phase4/app.conf
        regexp: '^DEBUG='
        state: absent

    - name: Add application version
      ansible.builtin.lineinfile:
        path: /opt/phase4/app.conf
        regexp: '^APP_VERSION='
        line: 'APP_VERSION=1.0.0'
        state: present

    - name: Add logging configuration
      ansible.builtin.blockinfile:
        path: /opt/phase4/app.conf
        marker: "# {mark} LOGGING CONFIGURATION"
        block: |
          LOG_LEVEL=info
          LOG_ENABLED=true
        state: present

    - name: Retrieve application configuration
      ansible.builtin.fetch:
        src: /opt/phase4/app.conf
        dest: "./collected/{{ inventory_hostname }}-app.conf"
        flat: true
```

#### Execution

```bash
ansible-playbook configure.yaml --syntax-check

ansible-playbook configure.yaml --check --diff

ansible-playbook configure.yaml
```

#### Verification

```bash
ansible all -m command -a "cat /opt/phase4/app.conf"

ls -l collected/

cat collected/ubuntu-app.conf

cat collected/kali-app.conf
```

Expected configuration:

```ini
APP_NAME=nginx
APP_PORT=9090
ENVIRONMENT=production
APP_VERSION=1.0.0
# BEGIN LOGGING CONFIGURATION
LOG_LEVEL=info
LOG_ENABLED=true
# END LOGGING CONFIGURATION
```

Expected collected files:

```text
collected/
├── kali-app.conf
└── ubuntu-app.conf
```

#### Verify Idempotency

```bash
ansible-playbook configure.yaml
```

Expected recap when no external changes occur:

```text
kali   : ok=6 changed=0 unreachable=0 failed=0
ubuntu : ok=6 changed=0 unreachable=0 failed=0
```

Do not rerun `setup.yaml` before checking idempotency because it replaces the modified configuration with the original static file.

---

### Task 3 — Remove a Configuration Block

#### Requirements

Remove the logging configuration block created in Task 2.

#### Solution

File: `remove-block.yaml`

```yaml
---
- name: Remove logging configuration
  hosts: servers
  become: true
  gather_facts: false

  tasks:
    - name: Remove managed logging block
      ansible.builtin.blockinfile:
        path: /opt/phase4/app.conf
        marker: "# {mark} LOGGING CONFIGURATION"
        state: absent
```

#### Execution

```bash
ansible-playbook remove-block.yaml
```

#### Verification

```bash
ansible all -m command -a "cat /opt/phase4/app.conf"
```

Expected configuration:

```ini
APP_NAME=nginx
APP_PORT=9090
ENVIRONMENT=production
APP_VERSION=1.0.0
```

---

### Task 4 — Basic Jinja2 Template

#### Requirements

- Declare application variables.
- Create a Jinja2 template.
- Generate a dynamic configuration file.
- Override the application port using extra variables.

#### Solution

File: `templates/app.conf.j2`

```jinja2
# Managed by Ansible

APP_NAME={{ app_name }}
APP_PORT={{ app_port }}
APP_VERSION={{ app_version }}
ENVIRONMENT={{ environment }}
```

File: `template.yaml`

```yaml
---
- name: Deploy dynamic application configuration
  hosts: servers
  become: true
  gather_facts: false

  vars:
    app_name: nginx
    app_port: 8080
    app_version: "1.0.0"
    environment: development

  tasks:
    - name: Ensure application directory exists
      ansible.builtin.file:
        path: /opt/phase4
        state: directory
        mode: '0755'

    - name: Generate application configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/phase4/dynamic-app.conf
        owner: root
        group: root
        mode: '0644'
```

#### Execution

```bash
ansible-playbook template.yaml --syntax-check

ansible-playbook template.yaml
```

#### Verification

```bash
ansible all -m command -a "cat /opt/phase4/dynamic-app.conf"
```

Expected configuration:

```ini
# Managed by Ansible

APP_NAME=nginx
APP_PORT=8080
APP_VERSION=1.0.0
ENVIRONMENT=development
```

#### Override Variables

```bash
ansible-playbook template.yaml \
  -e '{"app_port":9090,"environment":"production"}'
```

Expected updated configuration:

```ini
# Managed by Ansible

APP_NAME=nginx
APP_PORT=9090
APP_VERSION=1.0.0
ENVIRONMENT=production
```

---

### Task 5 — Dynamic Configuration Using Facts

#### Requirements

- Generate a configuration containing the inventory hostname.
- Display operating system information.
- Display total memory.
- Use a Jinja2 conditional.
- Use a Jinja2 loop.

#### Solution

File: `templates/host-info.conf.j2`

```jinja2
# Managed by Ansible

HOSTNAME={{ inventory_hostname }}
OS={{ ansible_facts['distribution'] }}
OS_FAMILY={{ ansible_facts['os_family'] }}
MEMORY_MB={{ ansible_facts['memtotal_mb'] }}

{% if ansible_facts['os_family'] == "Debian" %}
PACKAGE_MANAGER=apt
{% else %}
PACKAGE_MANAGER={{ ansible_facts['pkg_mgr'] }}
{% endif %}

{% for package in packages %}
REQUIRED_PACKAGE={{ package }}
{% endfor %}
```

File: `dynamic-config.yaml`

```yaml
---
- name: Generate server-specific information
  hosts: servers
  become: true
  gather_facts: true

  vars:
    packages:
      - nginx
      - curl
      - git

  tasks:
    - name: Ensure application directory exists
      ansible.builtin.file:
        path: /opt/phase4
        state: directory
        mode: '0755'

    - name: Generate server information
      ansible.builtin.template:
        src: templates/host-info.conf.j2
        dest: /opt/phase4/host-info.conf
        mode: '0644'
```

#### Execution

```bash
ansible-playbook dynamic-config.yaml
```

#### Verification

```bash
ansible all -m command -a "cat /opt/phase4/host-info.conf"
```

Example output for Ubuntu:

```ini
# Managed by Ansible

HOSTNAME=ubuntu
OS=Ubuntu
OS_FAMILY=Debian
MEMORY_MB=2048

PACKAGE_MANAGER=apt

REQUIRED_PACKAGE=nginx
REQUIRED_PACKAGE=curl
REQUIRED_PACKAGE=git
```

Example output for Kali:

```ini
# Managed by Ansible

HOSTNAME=kali
OS=Kali
OS_FAMILY=Debian
MEMORY_MB=4096

PACKAGE_MANAGER=apt

REQUIRED_PACKAGE=nginx
REQUIRED_PACKAGE=curl
REQUIRED_PACKAGE=git
```

Memory values are illustrative. Actual values depend on the managed nodes.

This task generates an informational file and does not install the listed packages.

---

### Task 6 — Handlers and Notifications

#### Requirements

- Deploy a configuration file using a template.
- Notify a handler when the configuration changes.
- Verify that the handler does not execute when no changes occur.

Use a debug handler to understand handler behavior without restarting an actual service.

#### Solution

Reuse `templates/app.conf.j2` from Task 4.

File: `handlers.yaml`

```yaml
---
- name: Practice handlers and notifications
  hosts: servers
  become: true
  gather_facts: false

  vars:
    app_name: nginx
    app_port: 8080
    app_version: "1.0.0"
    environment: development

  tasks:
    - name: Ensure application directory exists
      ansible.builtin.file:
        path: /opt/phase4
        state: directory
        mode: '0755'

    - name: Deploy application configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/phase4/handler-app.conf
        mode: '0644'
      notify: Configuration changed

  handlers:
    - name: Configuration changed
      ansible.builtin.debug:
        msg: "Configuration changed on {{ inventory_hostname }}"
```

#### First Execution

```bash
ansible-playbook handlers.yaml
```

If the destination file does not exist or its content differs, the configuration task reports a change.

Expected handler output:

```text
RUNNING HANDLER [Configuration changed]

ok: [ubuntu] => {
    "msg": "Configuration changed on ubuntu"
}

ok: [kali] => {
    "msg": "Configuration changed on kali"
}
```

#### Second Execution

```bash
ansible-playbook handlers.yaml
```

Expected behavior:

- Configuration task reports `ok`.
- No configuration changes occur.
- Handler does not execute.

#### Change the Configuration

```bash
ansible-playbook handlers.yaml -e '{"app_port":9090}'
```

Expected behavior:

- Configuration task reports `changed`.
- Handler is notified.
- Handler executes.

Repeat the same command:

```bash
ansible-playbook handlers.yaml -e '{"app_port":9090}'
```

The handler should not execute again because the configuration is unchanged.

---

### Task 7 — Configuration Validation and Service Handler

#### Requirements

- Ensure Nginx is installed and running.
- Generate a valid Nginx configuration.
- Validate the configuration before deployment.
- Notify a service handler when the configuration changes.
- Verify the service status.
- Test invalid configuration handling.

This task uses an isolated lab Nginx configuration under `/opt/phase4`.

It does not replace the existing `/etc/nginx/nginx.conf`.

A debug handler is used for the isolated configuration because reloading the existing Nginx service would not apply this separate file.

#### Solution

File: `templates/nginx.conf.j2`

```jinja2
# Managed by Ansible

worker_processes {{ worker_processes }};

events {
    worker_connections 1024;
}

http {
    server {
        listen {{ nginx_port }};
        server_name localhost;

        location / {
            return 200 "Ansible configuration test";
        }
    }
}
```

File: `validation.yaml`

```yaml
---
- name: Practice Nginx configuration validation
  hosts: servers
  become: true
  gather_facts: false

  vars:
    worker_processes: 1
    nginx_port: 8081

  tasks:
    - name: Ensure Nginx is installed
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Ensure application directory exists
      ansible.builtin.file:
        path: /opt/phase4
        state: directory
        mode: '0755'

    - name: Deploy validated lab configuration
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /opt/phase4/nginx.conf
        owner: root
        group: root
        mode: '0644'
        backup: true
        validate: '/usr/sbin/nginx -t -c %s'
      notify: Configuration validated

    - name: Validate installed Nginx configuration
      ansible.builtin.command: /usr/sbin/nginx -t
      changed_when: false

    - name: Check Nginx service status
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display Nginx service status
      ansible.builtin.debug:
        msg: "Nginx is {{ nginx_status.stdout }}"

  handlers:
    - name: Configuration validated
      ansible.builtin.debug:
        msg: "Lab Nginx configuration validated and deployed"
```

#### Execution

```bash
ansible-playbook validation.yaml --syntax-check

ansible-playbook validation.yaml
```

#### Verification

```bash
ansible all -m command -a "cat /opt/phase4/nginx.conf"

ansible all -m command \
  -a "/usr/sbin/nginx -t -c /opt/phase4/nginx.conf"

ansible all -m command -a "systemctl is-active nginx"
```

The generated configuration is validated but is not used by the running Nginx service.

#### Test Invalid Configuration

Pass an invalid value for `worker_processes`:

```bash
ansible-playbook validation.yaml \
  -e "worker_processes=invalid" \
  --limit ubuntu
```

Expected behavior:

- Nginx configuration validation fails.
- The template task reports failure.
- The existing valid lab configuration is preserved.
- The handler is not notified by the failed template task.
- The active Nginx configuration remains unchanged.

#### Verify the Previous Configuration

```bash
ansible ubuntu -m command \
  -a "/usr/sbin/nginx -t -c /opt/phase4/nginx.conf"

ansible ubuntu -m command \
  -a "systemctl is-active nginx"
```

Restore normal execution:

```bash
ansible-playbook validation.yaml
```

#### Actual Service Handler Pattern

When managing the real Nginx configuration, the standard pattern is:

```yaml
tasks:
  - name: Deploy complete Nginx configuration
    ansible.builtin.template:
      src: templates/production-nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      owner: root
      group: root
      mode: '0644'
      backup: true
      validate: '/usr/sbin/nginx -t -c %s'
    notify: Reload Nginx

  - name: Apply pending configuration changes
    ansible.builtin.meta: flush_handlers

  - name: Verify Nginx service
    ansible.builtin.command: systemctl is-active nginx
    changed_when: false

handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

This is a reference pattern, not an additional required exercise.

It requires a complete production-compatible template, an installed and running Nginx service, and appropriate application health checks.

Do not replace the existing Nginx configuration with the minimal lab template without reviewing its impact.

---

## 14. Cheat Sheet

### File Management Modules

| Requirement | Module |
| --- | --- |
| Create directories | `file` |
| Create empty files | `file` |
| Manage permissions | `file` |
| Manage ownership | `file` |
| Remove files | `file` |
| Create symbolic links | `file` |
| Deploy static files | `copy` |
| Retrieve remote files | `fetch` |
| Generate dynamic files | `template` |
| Modify individual lines | `lineinfile` |
| Manage configuration blocks | `blockinfile` |
| Replace matching text | `replace` |
| Retrieve file information | `stat` |

### Common File Parameters

| Parameter | Purpose |
| --- | --- |
| `path` | Target filesystem path |
| `src` | Source file |
| `dest` | Destination file |
| `state` | Desired state |
| `owner` | File owner |
| `group` | File group |
| `mode` | File permissions |
| `backup` | Back up existing file |
| `create` | Create missing file |
| `remote_src` | Use remote source |
| `force` | Control file replacement |
| `flat` | Control fetched file structure |
| `validate` | Validate candidate configuration |

### Lineinfile Parameters

| Parameter | Purpose |
| --- | --- |
| `regexp` | Identify matching line |
| `line` | Desired line content |
| `state: present` | Ensure line exists |
| `state: absent` | Remove matching lines |
| `insertafter` | Insert after matching line |
| `insertbefore` | Insert before matching line |

### Blockinfile Parameters

| Parameter | Purpose |
| --- | --- |
| `block` | Define multiple lines |
| `marker` | Identify managed block |
| `state: present` | Ensure block exists |
| `state: absent` | Remove managed block |
| `{mark}` | BEGIN or END marker placeholder |

### Jinja2 Syntax

| Syntax | Purpose |
| --- | --- |
| `{{ variable }}` | Access variable |
| `{% if condition %}` | Conditional statement |
| `{% else %}` | Alternative condition |
| `{% endif %}` | End conditional |
| `{% for item in items %}` | Loop through values |
| `{% endfor %}` | End loop |
| `{# comment #}` | Template comment |
| `{{ variable \| default(value) }}` | Default value |
| `{{ variable \| upper }}` | Convert to uppercase |
| `{{ variable \| lower }}` | Convert to lowercase |
| `{{ variable \| bool }}` | Convert to boolean |
| `{{ variable \| int }}` | Convert to integer |
| `{{ items \| join(',') }}` | Join list values |

### Handler Keywords

| Keyword | Purpose |
| --- | --- |
| `handlers` | Define handler tasks |
| `notify` | Notify handler when task changes |
| `listen` | Subscribe to notification topic |
| `meta: flush_handlers` | Execute pending handlers |
| `force_handlers` | Run notified handlers despite certain failures |
| `state: restarted` | Restart service |
| `state: reloaded` | Reload service configuration |

### Validation Commands

| Requirement | Command |
| --- | --- |
| Validate Ansible syntax | `ansible-playbook site.yaml --syntax-check` |
| Preview changes | `ansible-playbook site.yaml --check` |
| Display file differences | `ansible-playbook site.yaml --diff` |
| Preview changes with differences | `ansible-playbook site.yaml --check --diff` |
| Validate Nginx | `nginx -t` |
| Validate SSH | `sshd -t` |
| Validate Apache on Debian | `apache2ctl configtest` |
| Validate Apache on Red Hat | `httpd -t` |
| Validate sudoers file | `visudo -cf <file>` |

### Essential Ad-hoc Commands

```bash
# Create directory
ansible all -b -m file \
  -a "path=/opt/application state=directory mode=0755"

# Copy file
ansible all -b -m copy \
  -a "src=files/app.conf dest=/opt/application/app.conf mode=0644"

# Fetch file
ansible all -m fetch \
  -a "src=/etc/os-release dest=./collected/ flat=false"

# Modify configuration line
ansible all -b -m lineinfile \
  -a "path=/opt/application/app.conf regexp=^APP_PORT= line=APP_PORT=9090"

# Check file information
ansible all -m stat \
  -a "path=/opt/application/app.conf"

# Display configuration
ansible all -m command \
  -a "cat /opt/application/app.conf"

# Validate Nginx configuration
ansible all -b -m command \
  -a "/usr/sbin/nginx -t"

# Check Nginx service
ansible all -m command \
  -a "systemctl is-active nginx"
```

### Essential Playbook Commands

```bash
# Validate syntax
ansible-playbook site.yaml --syntax-check

# Preview changes
ansible-playbook site.yaml --check --diff

# Execute playbook
ansible-playbook site.yaml

# Execute on a specific host
ansible-playbook site.yaml --limit ubuntu

# Override application port
ansible-playbook site.yaml -e '{"app_port":9090}'

# Execute with additional output
ansible-playbook site.yaml -vv
```

### Basic File Management Template

```yaml
---
- name: Manage application files
  hosts: servers
  become: true

  tasks:
    - name: Create application directory
      ansible.builtin.file:
        path: /opt/application
        state: directory
        mode: '0755'

    - name: Deploy application configuration
      ansible.builtin.copy:
        src: files/app.conf
        dest: /opt/application/app.conf
        mode: '0644'
```

### Basic Template Module Example

```yaml
---
- name: Deploy dynamic configuration
  hosts: servers
  become: true

  vars:
    app_name: nginx
    app_port: 8080

  tasks:
    - name: Generate configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/application/app.conf
        mode: '0644'
        backup: true
```

### Basic Handler Template

```yaml
---
- name: Configure application
  hosts: servers
  become: true

  tasks:
    - name: Deploy application configuration
      ansible.builtin.template:
        src: templates/app.conf.j2
        dest: /opt/application/app.conf
        mode: '0644'
      notify: Configuration changed

  handlers:
    - name: Configuration changed
      ansible.builtin.debug:
        msg: "Application configuration updated"
```

### Standard Configuration Management Pattern

```yaml
---
- name: Manage Nginx configuration
  hosts: servers
  become: true

  tasks:
    - name: Ensure Nginx is installed
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy validated configuration
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
        backup: true
        validate: '/usr/sbin/nginx -t -c %s'
      notify: Reload Nginx

    - name: Apply pending handlers
      ansible.builtin.meta: flush_handlers

    - name: Verify service status
      ansible.builtin.command: systemctl is-active nginx
      changed_when: false

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

This final reference pattern assumes the template contains a complete configuration suitable for the target environment.
