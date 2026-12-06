# Ansible for DevOps — Beginner to Production

A practical, project-based Ansible learning repository focused on Linux automation, reusable configuration management and production DevOps workflows.

## Table of contents

* [Learning objectives](#learning-objectives)
* [Lab architecture](#lab-architecture)
* [Repository structure](#repository-structure)
* [Learning roadmap](#learning-roadmap)
* [Practical projects](#practical-projects)
* [Production practices](#production-practices)
* [Resources](#resources)

## Learning objectives

Learn Ansible from fundamentals to production usage through hands-on labs, understand desired-state automation rather than memorizing commands, manage mixed Linux distributions, build reusable playbooks and roles, and integrate automation with cloud infrastructure and CI/CD.

Prerequisites: basic Linux CLI, SSH, networking and Git. No advanced programming knowledge required.

## Lab architecture

```mermaid
flowchart TD
 A\[CentOS Stream 9 control node] -->|SSH + sudo| B\[Ubuntu 24.04.3 LTS]
 A -->|SSH + sudo| C\[Kali Rolling]
 A -.->|Planned additional host| D\[CentOS Stream 9 managed node]
```

|Host|IP|Role|
|-|-|-|
|CentOS control|Existing control IP|Automation controller|
|Ubuntu|192.168.10.7|APT managed node|
|Kali|192.168.10.20|APT managed node|
|CentOS|192.168.10.30 (example)|DNF managed node, not yet verified|

VirtualBox bridged networking; SSH key authentication with dedicated automation user and sudo.

## Repository structure

```text
ansible-learning/
├── README.md
├── 01-ansible-fundamentals.md
├── 02-playbooks-and-yaml.md             # planned
├── 03-variables-facts-and-logic.md       # planned
├── 04-files-templates-and-handlers.md   # planned
├── 05-roles-and-collections.md          # planned
├── 06-advanced-production-ansible.md    # planned
└── projects/                           # planned
```

Only the parent README and Phase 1 notes currently exist. Future filenames are a proposed convention, not existing files.

## Learning roadmap

### Phase 1 — Fundamentals

[Read complete Phase 1 notes](01-ansible-fundamentals.md)

* Introduction, architecture, terminology, agentless operation and idempotency
* Installation, configuration discovery and SSH connectivity
* Static inventory, groups, parent/child groups and connection variables
* Privilege escalation, ad-hoc commands and host patterns
* Ping, command, shell, raw, script and debug
* APT, DNF and generic package management
* Services, systemd, files, permissions, copy, fetch, users and groups
* Facts, module documentation, troubleshooting and server onboarding

Outcome: manage Linux servers using ad-hoc automation. Additional CentOS validation remains optional and pending.

### Phase 2 — Playbooks and YAML

* YAML indentation, mappings, sequences, strings, booleans and quoting
* Playbook structure, plays, hosts, tasks, names and module arguments
* FQCN, become, gather\_facts and execution order
* Running playbooks, host limits, verbosity, syntax check, check and diff mode
* Idempotency, changed\_when, failed\_when, basic error handling
* Validation and ansible-lint introduction

Outcome: replace multiple ad-hoc commands with a repeatable server setup playbook.

### Phase 3 — Variables, Facts and Logic

* Variable types, lists, dictionaries and nested data
* Play, task, host and group variables; group\_vars and host\_vars
* Variable scope, precedence, extra vars and defaults
* Registered results, set\_fact, gathered facts and magic variables
* Conditionals, tests, loops, loop\_control and until/retries
* Filters, Jinja2 expressions and template fundamentals
* OS-aware APT/DNF tasks and package-name mappings

Outcome: build data-driven automation across mixed Linux environments.

### Phase 4 — Files, Templates and Handlers

* copy, fetch, file, stat, synchronize (collection and rsync requirements)
* lineinfile, blockinfile, replace and configuration validation
* Jinja2 templates, loops and conditionals in templates
* Handlers, notify, listen, handler execution and flush\_handlers
* Service configuration, backups and safe reloads

Outcome: deploy and update web server configuration with minimal unnecessary restarts.

### Phase 5 — Roles, Reusability and Collections

* Tags and selective execution
* Reusable task files, import\_tasks/include\_tasks and import\_playbook
* Role structure: tasks, handlers, defaults, vars, files, templates, meta
* Role dependencies, role variables, include\_role/import\_role
* Ansible Galaxy, collections, FQCN and requirements.yml
* Project organization, environment inventories and dependency pinning

Outcome: build modular, reusable automation for teams and environments.

### Phase 6 — Advanced and Production Ansible (Some of them)

* Ansible Vault, secret handling and no\_log
* Dynamic inventory and cloud inventory plugins
* Delegation, delegate\_to, local actions and run\_once
* Forks, strategies, serial, throttle and rolling deployments
* Async tasks, polling and long-running operations
* Blocks, rescue, always, error handling and recovery
* Environment management, dev/staging/production separation
* Debugging, linting, testing and CI/CD integration
* AWS EC2 provisioning and configuration using cloud collections
* Jenkins and GitHub Actions integration
* AWX / Red Hat Ansible Automation Platform: inventories, credentials, templates, RBAC and execution environments

Outcome: deliver controlled, tested automation in production-like workflows.

## Practical projects

|Project|Scope|
|-|-|
|Linux server automation|Users, packages, permissions and services|
|Web server automation|Nginx configuration using playbooks and handlers|
|Multi-OS automation|Ubuntu and CentOS with OS-aware logic|
|Docker automation|Install Docker and deploy containers|
|AWS automation|EC2 provisioning and configuration|
|CI/CD automation|Jenkins and GitHub Actions integration|

## Production practices

* Version-control automation; never commit SSH private keys, passwords or vault passwords.
* Use dedicated automation identities and approved privilege policies.
* Prefer idempotent modules to arbitrary shell commands.
* Pin and review dependencies; validate package and service names per OS.
* Test in development before staging and production; use check mode where supported.
* Limit blast radius with inventories, host limits and rolling deployment controls.
* Validate configuration before restarting services; maintain backups and recovery plans.
* Review changes through pull requests and CI checks.

## Resources

* [Official Ansible documentation](https://docs.ansible.com/ansible/latest/)
* [Ansible module index](https://docs.ansible.com/ansible/latest/collections/index_module.html)
* [Ansible Galaxy](https://galaxy.ansible.com/)
* [Ansible source code](https://github.com/ansible/ansible)

\---

Learning approach: understand the concept, execute the lab, verify results, document the behavior and reuse it in real DevOps projects.

