# Phase 06 — Production Ansible and DevOps Integration

## Overview

**Level:** Intermediate / Production-oriented  
**Objective:** Use Ansible securely and reliably alongside CI/CD, Terraform and cloud infrastructure.

This is the final core Ansible phase for a DevOps engineer. Focus on practical automation rather than advanced Ansible specialization. All examples are independent unless stated otherwise. Use dummy credentials and your existing lab; cloud and AWX installation are optional.

## Table of Contents

| Section | Topics | Depth |
|---|---|---|
| [6.1 Vault and Secrets Management](#61-vault-and-secrets-management) | File and variable encryption, password files, no_log | Hands-on |
| [6.2 Execution Control and Error Handling](#62-execution-control-and-error-handling) | Failure handling, delegation, batching, forks, strategies, retries | Hands-on |
| [6.3 Dynamic Inventory and Cloud Automation](#63-dynamic-inventory-and-cloud-automation) | AWS, Azure, plugins, authentication, tags | Basic / overview |
| [6.4 CI/CD and Terraform Integration](#64-cicd-and-terraform-integration) | Lint, validation, four CI/CD platforms, Terraform outputs | Practical |
| [6.5 AWX and Production Practices](#65-awx-and-production-practices) | Controller, templates, RBAC, scheduling, execution environments | Overview |
| [6.6 Practical Tasks and Solutions](#66-practical-tasks-and-solutions) | Small independent exercises | Hands-on |

## Lab Environment

| Component | Configuration |
|---|---|
| Controller | CentOS Stream 9 |
| Managed nodes | Ubuntu and Kali Linux |
| Inventory group | servers |
| Connection | SSH, existing ansible user |
| Privilege escalation | sudo when needed |
| Version control | Git / GitHub |

Use your existing `inventory.ini` and `ansible.cfg`. Do not replace working SSH settings. Check installed versions with `ansible --version` and `ansible-galaxy collection list`. If a CentOS managed node is added, use `ansible.builtin.package` for portable package installation where appropriate.

---

## 6.1 Vault and Secrets Management

### 6.1.1 Introduction to Ansible Vault

Ansible Vault encrypts files and variables containing confidential information, such as passwords, tokens and application configuration. Traditional Vault files use AES-256 encryption. It protects data at rest; decrypted data may still be exposed in logs or destination files.

| Feature | Ansible Vault | HashiCorp Vault |
|---|---|---|
| Purpose | Encrypt automation data | Central secrets management |
| Architecture | Encrypted files/variables | Service |
| Dynamic credentials | No | Supported |
| Separate service | No | Yes |

AWS Secrets Manager and Azure Key Vault are also commonly used for centrally managed secrets. Prefer short-lived cloud identities over static access keys where possible.

### 6.1.2 Encrypting and Decrypting Files

Create an encrypted file directly:

```bash
ansible-vault create secrets.yml
```

Enter a Vault password, then add dummy values in the editor:

```yaml
---
db_user: demo_user
db_password: DemoOnly123
```

Alternatively, create the same YAML as a plaintext file and encrypt it:

```bash
ansible-vault encrypt secrets.yml
head -n 1 secrets.yml
```

The header identifies Vault-encrypted content. The ciphertext differs between encryptions. To permanently return a file to plaintext:

```bash
ansible-vault decrypt secrets.yml
ansible-vault encrypt secrets.yml
```

Avoid decrypting real secret files unnecessarily.

### 6.1.3 Viewing, Editing and Rekeying

| Command | Purpose |
|---|---|
| `ansible-vault view secrets.yml` | Read decrypted contents without changing the saved file |
| `ansible-vault edit secrets.yml` | Edit and save encrypted contents |
| `ansible-vault rekey secrets.yml` | Change the file's encryption password |

Rekeying changes the Vault password, not the application password inside the file. Avoid displaying real credentials in shared terminals or CI logs.

### 6.1.4 Encrypting Individual Variables

Use this command to encrypt only one value:

```bash
ansible-vault encrypt_string --prompt --name 'api_token'
```

Enter a dummy token and the Vault password. Copy the complete generated YAML into `variables.yml`, alongside ordinary variables. Example shape (not runnable until the ciphertext is replaced):

```yaml
---
app_name: demo
api_token: !vault |
  REPLACE_WITH_COMPLETE_GENERATED_VAULT_CONTENT
```

Use the same Vault password as `secrets.yml` for the basic lab. Individual encrypted values must be encrypted again to change their encryption password; file `rekey` is for whole-file encryption.

### 6.1.5 Using Vault in Playbooks

`vault-demo.yml`:

```yaml
---
- name: Verify encrypted variables
  hosts: servers
  gather_facts: false
  vars_files:
    - secrets.yml
    - variables.yml
  tasks:
    - name: Verify that secrets are available
      ansible.builtin.assert:
        that:
          - db_password | length > 0
          - api_token | length > 0
      no_log: true
    - name: Report success
      ansible.builtin.debug:
        msg: Secrets verified
```

```bash
ansible-playbook vault-demo.yml --ask-vault-pass
```

The Vault password is separate from SSH, sudo and application passwords.

### 6.1.6 Vault Password Files

For noninteractive automation, supply a protected password file. Add the ignore rules before creating it.

`.gitignore` (merge with existing rules):

```gitignore
.vault_pass
*.vault_pass
.env
*.pem
*.key
*.retry
.venv/
.terraform/
*.tfstate
*.tfstate.*
```

```bash
umask 077
touch .vault_pass
chmod 600 .vault_pass
vi .vault_pass
```

Enter the Vault password on one line. Execute:

```bash
ansible-playbook vault-demo.yml --vault-password-file .vault_pass
```

Optionally add to the existing `[defaults]` section of `ansible.cfg`:

```ini
[defaults]
vault_password_file = .vault_pass
```

The password file is plaintext. Never commit it. In a Git repository, verify with `git check-ignore .vault_pass` and `git ls-files .vault_pass` (the second command should print nothing). Ignore rules do not remove previously tracked files or secrets from history. In CI use protected credentials and remove temporary password files on exit.

### 6.1.7 no_log for Sensitive Tasks

Suppress sensitive task output and restrict deployed file permissions:

```yaml
- name: Deploy dummy database settings
  ansible.builtin.copy:
    content: |
      DB_USER={{ db_user }}
      DB_PASSWORD={{ db_password }}
    dest: /tmp/ansible-phase6-db.conf
    owner: root
    group: root
    mode: '0600'
  become: true
  no_log: true
  diff: false
```

Insert this task inside a play that loads `secrets.yml`. `no_log` is not a substitute for secret storage or access controls. Do not debug secret variables or sensitive registered results. The destination file is still plaintext.

---

## 6.2 Execution Control and Error Handling

The following task snippets belong under `tasks:` unless a complete play is shown. Use the existing `servers` group. Intentional failures are for the lab only.

### 6.2.1 ignore_errors

Continues execution after an ordinary task failure. Does not handle unreachable hosts or every kind of error. Avoid it for critical deployment steps.

```yaml
- name: Demonstrate a noncritical failure
  ansible.builtin.command: /bin/false
  changed_when: false
  ignore_errors: true
- name: Continue after ignored failure
  ansible.builtin.debug:
    msg: Continuing
```

### 6.2.2 failed_when

Defines a custom failure condition using the task result.

```yaml
- name: Check a demo command result
  ansible.builtin.command: /bin/echo healthy
  register: health_result
  changed_when: false
  failed_when: health_result.rc != 0 or 'healthy' not in health_result.stdout
```

Production use: fail deployment when a health check reports an invalid state. A YAML list of conditions is combined with AND; use an explicit `or` expression when any condition should trigger failure.

### 6.2.3 changed_when

Controls whether a task reports a change; this also affects handler notification. It does not undo any actual changes.

```yaml
- name: Read server uptime
  ansible.builtin.command: uptime
  register: uptime_result
  changed_when: false
```

Use it for read-only commands or to report changes accurately for custom commands.

### 6.2.4 block, rescue, always

Group related tasks, handle ordinary failures, and run final tasks after the block.

```yaml
- name: Demonstrate failure recovery
  block:
    - name: Simulate deployment failure
      ansible.builtin.command: /bin/false
      changed_when: false
  rescue:
    - name: Report recovery action
      ansible.builtin.debug:
        msg: Recovery would run here
  always:
    - name: Report completion
      ansible.builtin.debug:
        msg: Block finished
```

`rescue` runs on a failed task; `always` is used for cleanup/reporting. Invalid task definitions and unreachable hosts are not normal block failures. An actual rollback must be implemented explicitly. If rescue succeeds, the original failure is treated as rescued; use `ansible.builtin.fail` after recovery when the deployment must still fail.

### 6.2.5 delegate_to

Executes a task on another host instead of the current managed host.

```yaml
- name: Read controller hostname
  ansible.builtin.command: hostname
  delegate_to: localhost
  become: false
  changed_when: false
  register: controller_name
```

Production use: load balancer API operations, controller-side checks and external API calls. Delegation does not automatically serialize concurrent tasks.

### 6.2.6 run_once

Runs a task once per current host batch (with the default linear strategy). Combine with delegation for a controller-side operation.

```yaml
- name: Run controller check once per batch
  ansible.builtin.command: hostname
  delegate_to: localhost
  run_once: true
  become: false
  changed_when: false
```

With `serial`, `run_once` repeats for each batch. If execution must be once for the entire deployment, a separate play targeting `localhost` is often clearer. Avoid relying on `run_once` with the `free` strategy.

### 6.2.7 Rolling Execution with serial

Processes hosts in batches rather than updating every server at once.

`rolling.yml`:

```yaml
---
- name: Rolling configuration update
  hosts: servers
  serial: 1
  any_errors_fatal: true
  tasks:
    - name: Update harmless deployment marker
      ansible.builtin.copy:
        content: "release=v2\n"
        dest: /tmp/ansible-phase6-release
        mode: '0644'
    - name: Verify deployment marker
      ansible.builtin.command: cat /tmp/ansible-phase6-release
      register: release_check
      changed_when: false
      failed_when: release_check.stdout != 'release=v2'
      when: not ansible_check_mode
```

```bash
ansible-playbook rolling.yml
```

`serial: 1` processes one server at a time; `serial: 25%` processes a percentage per batch. `any_errors_fatal: true` helps stop the play on an unhandled failure. Rolling execution alone does not guarantee zero downtime: production needs load balancer draining, health checks, sufficient capacity and a recovery plan.

### 6.2.8 Parallel Execution and Forks

Forks limit the number of concurrent Ansible worker processes. The usual default is five; check effective configuration.

```bash
ansible-playbook rolling.yml --forks 10
ansible-config dump | grep DEFAULT_FORKS
```

Or in `ansible.cfg`:

```ini
[defaults]
forks = 10
```

`forks` controls concurrency, while `serial` controls batch size. With only two lab hosts, increasing forks above two offers little benefit. `serial: 1` still limits the play to one host at a time.

### 6.2.9 Execution Strategies

| Strategy | Behavior |
|---|---|
| linear | Hosts in a batch complete the current task before advancing |
| free | Each host advances independently as its tasks finish |

```yaml
---
- name: Demonstrate independent host execution
  hosts: servers
  strategy: free
  tasks:
    - name: Display host
      ansible.builtin.debug:
        msg: "Processing {{ inventory_hostname }}"
```

Use `linear` for coordinated deployment steps; use `free` when hosts can safely progress independently.

### 6.2.10 Retry Mechanism — until, retries, delay

Repeats a task until a condition succeeds or retries are exhausted.

```yaml
- name: Wait for a demo health check
  ansible.builtin.command: /bin/echo ready
  register: health
  changed_when: false
  until: health.stdout == 'ready'
  retries: 3
  delay: 2
```

Production use: wait for application health, API readiness or temporary service availability. `retries` specifies retry attempts and `delay` is in seconds. For actual HTTP checks, use `ansible.builtin.uri` and test its status or response; do not replace meaningful health checks with a command that always succeeds.

---

## 6.3 Dynamic Inventory and Cloud Automation

### 6.3.1 Static vs Dynamic Inventory

| Static | Dynamic |
|---|---|
| Manually maintained host list | Hosts discovered from external sources |
| Good for small stable labs | Good for changing cloud infrastructure |
| INI or YAML | Inventory plugin configuration (or executable script) |

### 6.3.2 Inventory Plugins

Inventory plugins can query cloud APIs to obtain hosts and host variables. Install required collections and controller-side SDKs. Inventory discovery and SSH connectivity are separate: a discovered VM is not necessarily reachable.

```bash
ansible-doc -t inventory -l
ansible-doc -t inventory amazon.aws.aws_ec2
ansible-doc -t inventory azure.azcollection.azure_rm
```

The last two commands require the corresponding collections.

### 6.3.3 AWS EC2 Dynamic Inventory

Install in an appropriate Python environment on the controller:

```bash
ansible-galaxy collection install amazon.aws
python -m pip install boto3 botocore
```

Check the installed collection's supported Python and SDK versions. Authenticate through an approved AWS profile, assumed role or workload identity with read-only discovery permissions.

`development.aws_ec2.yml` (example region and tags):

```yaml
---
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  instance-state-name: running
  tag:Environment: development
hostnames:
  - instance-id
compose:
  ansible_host: private_ip_address
keyed_groups:
  - key: tags.Environment
    prefix: env
```

```bash
ansible-inventory -i development.aws_ec2.yml --graph
ansible-inventory -i development.aws_ec2.yml --list
```

This selects running EC2 instances tagged `Environment=development`. The controller needs a network path to their private IPs and approved SSH access. No instances are created by inventory discovery.

### 6.3.4 Azure Dynamic Inventory

```bash
ansible-galaxy collection install azure.azcollection
```

Install the collection's Python requirements from its `requirements.txt` in the same Python environment as Ansible. The path depends on the installation location; use `ansible-galaxy collection list` to locate it. Install Azure CLI separately if using CLI authentication.

```bash
az login
az account set --subscription YOUR_SUBSCRIPTION_ID
```

`development.azure_rm.yml`:

```yaml
---
plugin: azure.azcollection.azure_rm
auth_source: cli
include_vm_resource_groups:
  - rg-development
include_host_filters:
  - "tags.Environment | default('') == 'development'"
keyed_groups:
  - key: tags.Environment | default('untagged')
    prefix: env
```

```bash
ansible-inventory -i development.azure_rm.yml --graph
ansible-inventory -i development.azure_rm.yml --list
```

Replace the subscription, resource group and tag with real authorized values only if performing optional cloud discovery. Azure's plugin may select public IPs by default; configure private connectivity and host expressions as required by your environment.

### 6.3.5 Cloud Authentication

| AWS | Azure |
|---|---|
| IAM roles / temporary credentials | Managed identity / workload federation |
| AWS CLI profiles for local work | Azure CLI session for local work |
| Least-privilege IAM policy | Least-privilege Azure RBAC |

Do not commit cloud access keys, client secrets or credential files. Use protected identities and environment-specific permissions.

### 6.3.6 Filtering and Grouping Hosts

Cloud tags such as `Environment`, `Application` and `Role` allow dynamic targeting. Filter at discovery time, group hosts, and inspect the target list before running automation.

```bash
ansible-playbook -i development.aws_ec2.yml verify.yml \
  --limit env_development --list-hosts
```

This assumes a playbook targeting `all` or the matching group. A static `servers` group will not automatically exist in cloud inventory.

### 6.3.7 AWS and Azure Collections

| Collection | Example | Purpose |
|---|---|---|
| amazon.aws | amazon.aws.ec2_instance | Manage EC2 instances |
| community.aws | Collection modules | Additional AWS automation |
| azure.azcollection | azure.azcollection.azure_rm_virtualmachine | Manage Azure VMs |

Terraform is often used for infrastructure lifecycle management; Ansible is used to configure systems and automate operational tasks. Both can provision resources. Avoid managing the same infrastructure resource with competing tools without a clear ownership model.

---

## 6.4 CI/CD and Terraform Integration

### 6.4.1 Ansible Lint

Ansible Lint checks automation code for rule violations, risky patterns and maintainability issues. It complements rather than replaces runtime testing.

Install in a compatible isolated Python environment (choose a Python version supported by the selected lint and core releases):

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ansible-core ansible-lint
ansible-lint --version
ansible-lint verify.yml
```

Use tested, pinned dependency versions for production. Do not change the system Python just to install a newer lint release.

### 6.4.2 Syntax Validation

```bash
ansible-playbook -i inventory.ini verify.yml --syntax-check
ansible-playbook -i inventory.ini verify.yml --list-hosts
ansible-playbook -i inventory.ini verify.yml --list-tasks
```

Syntax checks parse the playbook but do not guarantee a working connection, correct behavior or successful deployment.

### 6.4.3 Check Mode and Diff Mode

```bash
ansible-playbook -i inventory.ini verify.yml --check
ansible-playbook -i inventory.ini rolling.yml --check --diff
```

Check mode predicts changes for modules that support it. Commands may be skipped, so a downstream condition can fail if it assumes a registered result exists. Adapt check-mode behavior when needed. Diff mode can reveal secret values; disable it for sensitive tasks.

### Common CI validation example

For the four pipeline examples below, use this standalone, lint-friendly playbook at repository root. Each pipeline validates code only, without deployment or access to cloud servers. The examples assume a compatible runner with internet/package access; production should use pinned runtime images and dependencies. Do not expose credentials to untrusted pull requests or merge requests.

`verify.yml`:

```yaml
---
- name: Verify automation
  hosts: all
  gather_facts: false
  tasks:
    - name: Display verification message
      ansible.builtin.debug:
        msg: Automation validated
```

### 6.4.4 GitHub Actions

`.github/workflows/ansible.yml`:

```yaml
name: Ansible validation
on: [push, pull_request]
permissions:
  contents: read
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install tools
        run: python -m pip install ansible-core ansible-lint
      - name: Validate
        run: |
          ansible-playbook -i localhost, verify.yml --syntax-check
          ansible-lint verify.yml
```

For production, pin action revisions to reviewed commit SHAs and use a protected deployment environment. The example action versions are illustrative, not a claim of latest releases.

### 6.4.5 GitLab CI/CD

`.gitlab-ci.yml`:

```yaml
stages:
  - validate
validate_ansible:
  stage: validate
  image: python:3.12
  script:
    - python -m pip install ansible-core ansible-lint
    - ansible-playbook -i localhost, verify.yml --syntax-check
    - ansible-lint verify.yml
```

Use protected runners and variables for deployment jobs. A merge request validation job should not receive production secrets.

### 6.4.6 Jenkins

`Jenkinsfile` (Linux agent with Python 3.12, venv and Git installed; configure the agent label accordingly):

```groovy
pipeline {
    agent { label 'linux-python' }
    stages {
        stage('Validate Ansible') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install ansible-core ansible-lint
                    .venv/bin/ansible-playbook -i localhost, verify.yml --syntax-check
                    PATH="$PWD/.venv/bin:$PATH" .venv/bin/ansible-lint verify.yml
                '''
            }
        }
    }
}
```

Configure a pipeline-from-SCM or multibranch pipeline so the repository is checked out. Use Jenkins Credentials for approved deployment jobs, not hardcoded passwords.

### 6.4.7 Azure DevOps Pipelines

`azure-pipelines.yml`:

```yaml
trigger:
  - main
pool:
  vmImage: ubuntu-latest
steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.12'
  - script: python -m pip install ansible-core ansible-lint
    displayName: Install tools
  - script: |
      ansible-playbook -i localhost, verify.yml --syntax-check
      ansible-lint verify.yml
    displayName: Validate Ansible
```

Configure branch policies for PR validation (especially with Azure Repos). Use protected variable groups, service connections and environment approvals for deployment.

### Deployment stage pattern (all CI systems)

A real deployment requires a trusted runner with network access, approved inventory, SSH credentials, verified SSH host keys, tested dependencies and any Vault password. For the lab, no CI runner needs access to your private VirtualBox network.

The following shell fragment is for an authorized deployment job only, after validation and approval. The job must inject `ANSIBLE_VAULT_PASSWORD` from its secret store and configure SSH securely before execution. Do not enable shell tracing.

```bash
set -eu
umask 077
vault_file=$(mktemp)
trap 'rm -f "$vault_file"' EXIT
printf '%s\n' "$ANSIBLE_VAULT_PASSWORD" > "$vault_file"
ansible-playbook -i inventory.ini vault-demo.yml \
  --vault-password-file "$vault_file" --list-hosts
ansible-playbook -i inventory.ini vault-demo.yml \
  --vault-password-file "$vault_file"
```

Here `vault-demo.yml` must exist along with the encrypted variable files from Section 6.1. Replace the demo playbook with your reviewed deployment playbook when appropriate. Prefer an isolated runner and never print secrets.

### 6.4.8 Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Infrastructure provisioning and lifecycle | System configuration and operational automation |
| HCL and state | YAML playbooks and inventory |
| VPC, VM, load balancer, managed services | Packages, configuration, services, agent deployment |
| plan/apply lifecycle | Playbook execution and task-level idempotency |

### 6.4.9 Terraform Outputs as Ansible Inventory

No cloud resources are needed for the following demonstration. Assume Terraform exposes a map of server names and IP addresses.

`outputs.tf` (example only; assumes `aws_instance.app` uses `for_each`):

```hcl
output "server_ips" {
  value = { for name, vm in aws_instance.app : name => vm.private_ip }
}
```

After an existing approved Terraform deployment:

```bash
terraform output -json server_ips > server_ips.json
```

For local practice, create `server_ips.json` manually instead using your current inventory IPs. Add `server_ips.json` and `generated.yml` to `.gitignore` if they contain private environment details. These values are placeholders, not real lab addresses:

```json
{"ubuntu": "192.0.2.10", "kali": "192.0.2.11"}
```

Generate a static Ansible YAML inventory in JSON-compatible syntax using Python (no additional library needed).

`generate_inventory.py`:

```python
import json

with open('server_ips.json', encoding='utf-8') as source:
    servers = json.load(source)

inventory = {
    'all': {
        'children': {
            'servers': {
                'hosts': {
                    name: {'ansible_host': ip}
                    for name, ip in servers.items()
                },
                'vars': {'ansible_user': 'ansible'},
            }
        }
    }
}
with open('generated.yml', 'w', encoding='utf-8') as target:
    json.dump(inventory, target, indent=2)
    target.write('\n')
```

```bash
python3 generate_inventory.py
ansible-inventory -i generated.yml --graph
ansible-playbook -i generated.yml verify.yml --list-hosts
```

Only test SSH after replacing example IPs with authorized reachable addresses. Never export sensitive Terraform outputs unnecessarily; JSON output can reveal them in plaintext. Do not commit Terraform state or generated inventory containing private information.

### 6.4.10 Infrastructure Provisioning and Configuration Workflow

```text
Git repository
    |
CI: lint and validate
    |
Terraform plan -> review/approval -> apply
    |
Dynamic inventory or Terraform outputs
    |
Ansible target verification -> configure servers
    |
Application/service health checks -> monitoring
```

Use pipeline stages and approvals rather than automatically provisioning or configuring production on every code change. Terraform owns infrastructure lifecycle and Ansible owns the agreed configuration tasks.

---

## 6.5 AWX and Production Practices

### 6.5.1 AWX

AWX is an open-source automation management project providing a web UI, API and centralized execution of Ansible jobs.

### 6.5.2 Ansible Tower

Ansible Tower is the older Red Hat product name. Automation controller replaced Tower as part of Ansible Automation Platform 2.

### 6.5.3 Red Hat Ansible Automation Platform (AAP)

AAP is Red Hat's commercial enterprise automation platform. Automation controller is a component of the broader platform, alongside other automation services and content management capabilities.

| Tool | Typical purpose |
|---|---|
| Ansible CLI | Run automation directly from a terminal or runner |
| AWX | Open-source centralized automation management |
| Automation controller / AAP | Supported enterprise automation management and platform capabilities |

### 6.5.4 Projects, Inventories and Credentials

| Component | Purpose |
|---|---|
| Project | Playbook code, often synchronized from Git |
| Inventory | Target hosts and groups |
| Credentials | Managed SSH, cloud and Vault credentials |

### 6.5.5 Job Templates

A job template combines a project, playbook, inventory, credentials and execution environment into a reusable job definition. A workflow template can coordinate multiple jobs.

### 6.5.6 Scheduling Automation Jobs

Run approved automation at planned times, such as patch windows or compliance checks. Scheduling does not replace change approval, maintenance planning or failure monitoring.

### 6.5.7 Role-Based Access Control (RBAC)

Grant permissions based on responsibilities. For example, an operator may launch an approved job without being allowed to edit production credentials or inventory.

### 6.5.8 Execution Environments

Container images package the Ansible runtime, collections and Python/system dependencies so automation runs in a consistent environment. They are different from the managed target machines.

### 6.5.9 Production Security and Best Practices

| Practice | Why |
|---|---|
| Git and code review | Traceable changes |
| Separate inventories | Avoid accidental production targeting |
| Least privilege and SSH host verification | Secure access |
| Vault / external secret managers | Protect credentials |
| Pin tested versions | Reproducibility |
| Idempotent modules and meaningful task names | Safe maintenance and diagnosis |
| Syntax, lint, test environment, check mode | Reduce deployment errors |
| Rolling updates, health checks, rollback | Control deployment risk |
| Protected CI/CD and approvals | Authorized execution |
| Audit logs and monitoring | Trace failures without leaking secrets |

### 6.5.10 Daily DevOps Automation Scenarios

| Scenario | Suitable Ansible approach |
|---|---|
| New Linux VMs | Common roles after Terraform provisioning |
| Package updates | Environment inventory, serial, approval |
| Application configuration | Templates, handlers and Vault |
| Monitoring agent setup | Reusable roles; deploy exporters or log agents |
| Incident diagnostics | Read-only modules and controlled ad-hoc commands |
| Service rollout | Health checks, retries and recovery |
| Scheduled compliance checks | Approved controller job templates |

AWX workflow example (conceptual): Git project -> inventory -> credentials -> execution environment -> job template -> launch/schedule -> job results. No AWX installation is required for this phase.

---

## 6.6 Practical Tasks and Solutions

Keep these exercises separate from theory. Use dummy secrets and harmless files. From your lab repository create `06-production-ansible/` and reuse your working inventory and configuration. Run each section from the appropriate folder. File paths below refer to that section's working directory unless stated otherwise.

### Task 1 — Vault and Secret Protection

**Objective:** Encrypt a file, encrypt an individual variable, run a playbook and avoid exposing secrets.

**Solution:**

1. Add the `.gitignore` rules from 6.1.6.
2. Run `ansible-vault create secrets.yml` and enter the dummy YAML from 6.1.2.
3. Use `ansible-vault edit secrets.yml`, `view`, and (with dummy data only) `decrypt` followed by `encrypt`. Use `rekey` to practice password changes.
4. Run `ansible-vault encrypt_string --prompt --name 'api_token'` with the current Vault password. Save the full generated variable to `variables.yml`.
5. Create `vault-demo.yml` from 6.1.5 and optionally add the secure copy task from 6.1.7.
6. Create `.vault_pass` from 6.1.6 with the current password.

```bash
ansible-playbook -i inventory.ini vault-demo.yml --ask-vault-pass
ansible-playbook -i inventory.ini vault-demo.yml --vault-password-file .vault_pass
ls -l .vault_pass
git check-ignore .vault_pass
```

If the optional copy task was used, verify permissions and clean up without displaying credentials:

```bash
ansible servers -i inventory.ini -b -m ansible.builtin.command \
  -a 'ls -l /tmp/ansible-phase6-db.conf'
ansible servers -i inventory.ini -b -m ansible.builtin.file \
  -a 'path=/tmp/ansible-phase6-db.conf state=absent'
```

Expected: both hosts pass secret assertions, passwords are not printed, and the ignored password file has permission 600.

### Task 2 — Error Handling and Execution Control

**Objective:** Practice ignored failures, custom failure/change conditions, blocks, delegation and retries.

`execution.yml`:

```yaml
---
- name: Practice execution control
  hosts: servers
  tasks:
    - name: Ignore a simulated noncritical failure
      ansible.builtin.command: /bin/false
      changed_when: false
      ignore_errors: true
    - name: Check a successful command
      ansible.builtin.command: /bin/echo healthy
      register: result
      changed_when: false
      failed_when: result.rc != 0 or result.stdout != 'healthy'
    - name: Simulate recovery
      block:
        - name: Simulate failed deployment
          ansible.builtin.command: /bin/false
          changed_when: false
      rescue:
        - name: Recover from failure
          ansible.builtin.debug:
            msg: Recovery completed
      always:
        - name: Report status
          ansible.builtin.debug:
            msg: Block finished
    - name: Check controller once
      ansible.builtin.command: hostname
      delegate_to: localhost
      run_once: true
      become: false
      changed_when: false
    - name: Retry a demo health check
      ansible.builtin.command: /bin/echo ready
      register: health
      changed_when: false
      until: health.stdout == 'ready'
      retries: 3
      delay: 2
```

```bash
ansible-playbook -i inventory.ini execution.yml --syntax-check
ansible-playbook -i inventory.ini execution.yml
```

Expected: intentional ignored/rescued failures appear, the play continues, and the controller check runs once. To see retries, temporarily use `until: health.stdout == 'not-ready'` in the last task; expect final failure, then restore the original condition. The intentional `ignore_errors` example is for learning and may trigger lint rules.

### Task 3 — Rolling Execution and Forks

**Objective:** Process Ubuntu and Kali one at a time and compare strategies.

**Solution:** Use `rolling.yml` from 6.2.7 and the free-strategy play from 6.2.9 (save as `free.yml`).

```bash
ansible-playbook -i inventory.ini rolling.yml --forks 5
ansible-playbook -i inventory.ini free.yml --forks 2
ansible-playbook -i inventory.ini rolling.yml
```

Expected: `serial: 1` creates a batch for each host. A repeated rolling play reports no change for the marker when content is unchanged. The free play allows independent progression; actual concurrency may not be noticeable with two hosts.

### Task 4 — Dynamic Inventory (No Cloud Resources Required)

**Objective:** Understand plugin configuration and verify inventory structure.

**Solution:** Install or inspect the collections from 6.3; create the two sample plugin files. Read their documentation with `ansible-doc -t inventory`. Use `ansible-inventory -i inventory.ini --graph` for your local lab. If approved existing cloud resources and credentials are available, run the corresponding `--graph` and `--list` commands from 6.3.3 or 6.3.4; otherwise skip live discovery.

Expected: understand plugin names, file naming, filtering, grouping and credential requirements. Do not provision VMs just for this task.

### Task 5 — Lint and CI/CD Validation

**Objective:** Validate a simple playbook locally and in a CI platform.

**Solution:** Create `verify.yml` from 6.4.3, install compatible lint tools as in 6.4.1, and run:

```bash
ansible-playbook -i inventory.ini verify.yml --syntax-check
ansible-lint verify.yml
ansible-playbook -i inventory.ini verify.yml --check
```

Use the GitHub Actions YAML from 6.4.4 in your GitHub repository. The GitLab, Jenkins and Azure DevOps examples are alternatives for review; you do not need accounts on all four services. No secret or SSH connection is required for the validation workflow.

Expected: the validation job completes successfully after compatible dependencies install. Investigate lint warnings instead of disabling rules globally.

### Task 6 — Terraform and Ansible Integration

**Objective:** Convert Terraform-style outputs into an inventory without creating infrastructure.

**Solution:** Create `server_ips.json` with your actual existing lab IPs (or use the documentation-only example IPs), and `generate_inventory.py` from 6.4.9.

```bash
python3 generate_inventory.py
ansible-inventory -i generated.yml --graph
ansible-playbook -i generated.yml verify.yml --list-hosts
```

Only with actual authorized lab addresses and working SSH settings:

```bash
ansible servers -i generated.yml -m ansible.builtin.ping
```

Expected: the generated `servers` group contains Ubuntu and Kali. Cloud provisioning is not required.

### Task 7 — AWX Overview

**Objective:** Understand how an automation job is created without installing AWX.

**Solution:** Document a sample job template in your notes:

| Setting | Example |
|---|---|
| Project | Ansible learning repository |
| Playbook | verify.yml |
| Inventory | Development servers |
| Credential | Approved SSH credential |
| Execution environment | Compatible Ansible runtime image |
| Schedule | Optional approved maintenance window |
| RBAC | Operator can launch; administrator manages credentials |

Expected: explain how a job template runs a Git-managed playbook and how permissions and credentials are controlled.

---

## Useful Commands

```bash
ansible --version
ansible-config dump --only-changed
ansible-inventory -i inventory.ini --graph
ansible-playbook -i inventory.ini verify.yml --syntax-check
ansible-playbook -i inventory.ini verify.yml --list-hosts
ansible-playbook -i inventory.ini verify.yml --check
ansible-playbook -i inventory.ini verify.yml --limit ubuntu
ansible-galaxy collection list
ansible-lint verify.yml
ansible-vault --help
```

## Completion Checklist

- [ ] Encrypt files and individual variables; use Vault securely.
- [ ] Handle failures with ignore_errors, failed_when and block/rescue/always.
- [ ] Control change reporting and retry temporary failures.
- [ ] Understand delegation, run_once, serial, forks and strategies.
- [ ] Understand AWS/Azure dynamic inventory and cloud authentication.
- [ ] Validate and lint automation code.
- [ ] Understand CI/CD integration across GitHub, GitLab, Jenkins and Azure DevOps.
- [ ] Generate inventory from Terraform-style outputs.
- [ ] Explain AWX, automation controller, templates, scheduling and RBAC.
- [ ] Apply production security, rollout and troubleshooting practices.

## References

- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [Error handling](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_error_handling.html)
- [Execution strategies](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html)
- [Delegation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_delegation.html)
- [AWS EC2 inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)
- [Azure inventory](https://docs.ansible.com/ansible/latest/collections/azure/azcollection/azure_rm_inventory.html)
- [Ansible Lint](https://docs.ansible.com/projects/lint/)
- [Terraform output](https://developer.hashicorp.com/terraform/cli/commands/output)
- [AWX documentation](https://ansible.readthedocs.io/projects/awx/en/latest/)
- [Red Hat Ansible Automation Platform](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/)

## Phase 6 Outcome

After studying the examples and completing the exercises, you should be able to use Ansible in a secure, controlled DevOps workflow and explain its relationship to Terraform, CI/CD and centralized automation. This is the end of the core Ansible roadmap, not a certification or a claim of production mastery.

**Validation note:** These examples are learning configurations, not an execution-tested production deployment. Cloud and CI configurations require environment-specific credentials, network access, runner setup and compatible dependency versions.
