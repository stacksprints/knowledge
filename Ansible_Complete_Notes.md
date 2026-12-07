# Ansible Complete Notes — Beginner to Advanced

---

## Table of Contents

1. [Introduction to Ansible](#1-introduction-to-ansible)
2. [Installation and Setup](#2-installation-and-setup)
3. [Ansible Architecture](#3-ansible-architecture)
4. [Inventory](#4-inventory)
5. [Ad-Hoc Commands](#5-ad-hoc-commands)
6. [Playbooks](#6-playbooks)
7. [Variables](#7-variables)
8. [Facts and Magic Variables](#8-facts-and-magic-variables)
9. [Conditionals](#9-conditionals)
10. [Loops](#10-loops)
11. [Handlers](#11-handlers)
12. [Templates (Jinja2)](#12-templates-jinja2)
13. [Roles](#13-roles)
14. [Ansible Vault](#14-ansible-vault)
15. [Ansible Modules](#15-ansible-modules)
16. [Collections](#16-collections)
17. [Dynamic Inventory](#17-dynamic-inventory)
18. [Error Handling and Debugging](#18-error-handling-and-debugging)
19. [Tags](#19-tags)
20. [Ansible Galaxy](#20-ansible-galaxy)
21. [Advanced Topics](#21-advanced-topics)
22. [Best Practices](#22-best-practices)
23. [Sample Use Cases and Scenarios](#23-sample-use-cases-and-scenarios)
24. [Questions and Answers](#24-questions-and-answers)

---

## 1. Introduction to Ansible

### What is Ansible?

Ansible is an open-source **IT automation tool** developed by Red Hat. It automates:
- Configuration management
- Application deployment
- Task automation
- Orchestration
- Provisioning

### Key Features

| Feature | Description |
|---|---|
| **Agentless** | No agent needed on managed nodes; uses SSH/WinRM |
| **Idempotent** | Running playbooks multiple times produces the same result |
| **Declarative** | You describe the desired state, Ansible handles the how |
| **Human-readable** | Uses YAML syntax |
| **Push-based** | Control node pushes configuration to managed nodes |
| **Extensible** | Thousands of modules and community collections |

### Ansible vs Other Tools

| Tool | Architecture | Language | Agent |
|---|---|---|---|
| Ansible | Push-based | YAML | Agentless (SSH) |
| Puppet | Pull-based | Ruby/DSL | Agent required |
| Chef | Pull-based | Ruby/DSL | Agent required |
| SaltStack | Push/Pull | YAML | Agent optional |
| Terraform | Declarative | HCL | Agentless (API) |

### When to Use Ansible

- Automate repetitive server configuration tasks
- Deploy applications across multiple servers
- Enforce consistent configurations across environments
- Orchestrate multi-tier deployments (web → app → DB)
- Manage cloud resources (AWS, Azure, GCP)
- Compliance and security hardening

---

## 2. Installation and Setup

### Control Node Requirements

- Linux/macOS (Windows WSL2 also works)
- Python 3.8+
- SSH access to managed nodes

### Installing Ansible

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

# RHEL/CentOS/Fedora
sudo dnf install -y ansible

# macOS
brew install ansible

# pip (universal)
pip3 install ansible

# Verify installation
ansible --version
```

### Setting Up SSH Key Authentication

```bash
# Generate SSH key pair on control node
ssh-keygen -t rsa -b 4096 -C "ansible@control"

# Copy public key to managed nodes
ssh-copy-id -i ~/.ssh/id_rsa.pub user@managed-node-ip

# Test connection
ssh user@managed-node-ip

# Test via Ansible ping
ansible all -i "managed-node-ip," -m ping -u user
```

### Ansible Configuration File (ansible.cfg)

```ini
# /etc/ansible/ansible.cfg  OR  ./ansible.cfg (project-level takes priority)

[defaults]
inventory           = ./inventory
remote_user         = ansible
private_key_file    = ~/.ssh/id_rsa
host_key_checking   = False
forks               = 10
timeout             = 30
log_path            = ./ansible.log
retry_files_enabled = False

[privilege_escalation]
become              = True
become_method       = sudo
become_user         = root
become_ask_pass     = False

[ssh_connection]
ssh_args            = -o ControlMaster=auto -o ControlPersist=60s
pipelining          = True
```

> **Priority Order:** Environment variable > Command-line option > Project `ansible.cfg` > `~/.ansible.cfg` > `/etc/ansible/ansible.cfg`

---

## 3. Ansible Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Control Node                        │
│                                                     │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │Inventory │  │Playbooks │  │  ansible.cfg       │  │
│  │  Files   │  │  (YAML)  │  │  Configuration     │  │
│  └──────────┘  └──────────┘  └───────────────────┘  │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │          Ansible Engine (Python)             │   │
│  │  Modules | Plugins | API | Roles | Galaxy    │   │
│  └──────────────────────────────────────────────┘   │
└───────────────────────┬─────────────────────────────┘
                        │ SSH / WinRM
          ┌─────────────┼─────────────┐
          │             │             │
    ┌─────▼────┐  ┌─────▼────┐  ┌────▼─────┐
    │ Node 1   │  │ Node 2   │  │ Node 3   │
    │(Linux)   │  │(Linux)   │  │(Windows) │
    └──────────┘  └──────────┘  └──────────┘
         Managed Nodes
```

### Key Components

| Component | Description |
|---|---|
| **Control Node** | The machine where Ansible is installed and playbooks are executed |
| **Managed Nodes** | Target servers that Ansible manages (no agent needed) |
| **Inventory** | List of managed nodes (static or dynamic) |
| **Playbook** | YAML file defining automation tasks |
| **Module** | Reusable unit of code that performs a specific task |
| **Task** | A single action using a module |
| **Play** | A set of tasks targeting a group of hosts |
| **Role** | Reusable, structured collection of tasks/files/templates |
| **Plugin** | Extends core Ansible functionality |
| **Collection** | Distributable package of modules, plugins, roles |

---

## 4. Inventory

### Static Inventory (INI format)

```ini
# inventory/hosts

# Standalone hosts
192.168.1.10
web01.example.com

# Group: webservers
[webservers]
web01.example.com
web02.example.com ansible_port=2222
web03 ansible_host=192.168.1.13

# Group: dbservers
[dbservers]
db01.example.com
db02.example.com

# Group: appservers
[appservers]
app01.example.com

# Parent group (group of groups)
[production:children]
webservers
dbservers
appservers

# Group variables
[webservers:vars]
http_port=80
ansible_user=webadmin

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### Static Inventory (YAML format)

```yaml
# inventory/hosts.yml
all:
  vars:
    ansible_python_interpreter: /usr/bin/python3
  children:
    webservers:
      hosts:
        web01.example.com:
          http_port: 80
        web02.example.com:
          http_port: 8080
      vars:
        ansible_user: webadmin
    dbservers:
      hosts:
        db01.example.com:
        db02.example.com:
      vars:
        ansible_user: dbadmin
    production:
      children:
        webservers:
        dbservers:
```

### Host Variables and Group Variables

```
inventory/
├── hosts
├── host_vars/
│   ├── web01.example.com.yml    # Variables specific to web01
│   └── db01.example.com.yml
└── group_vars/
    ├── all.yml                  # Variables for all hosts
    ├── webservers.yml           # Variables for webservers group
    └── dbservers.yml
```

```yaml
# group_vars/webservers.yml
nginx_version: "1.24"
max_connections: 1000
ssl_enabled: true

# host_vars/web01.example.com.yml
nginx_worker_processes: 4
server_role: primary
```

### Inventory Patterns

```bash
# All hosts
ansible all -m ping

# Specific group
ansible webservers -m ping

# Multiple groups
ansible webservers:dbservers -m ping

# Hosts in webservers but NOT dbservers
ansible webservers:!dbservers -m ping

# Hosts in both groups (intersection)
ansible webservers:&staging -m ping

# Wildcard
ansible web* -m ping

# Specific host
ansible web01.example.com -m ping

# Range
ansible web[01:05] -m ping
```

---

## 5. Ad-Hoc Commands

Ad-hoc commands are one-liner Ansible commands for quick tasks without writing a playbook.

### Syntax

```bash
ansible <pattern> -i <inventory> -m <module> -a "<arguments>" [options]
```

### Common Ad-Hoc Commands

```bash
# Ping all hosts
ansible all -m ping

# Run shell command
ansible webservers -m shell -a "uptime"
ansible webservers -m command -a "df -h"

# Copy a file
ansible webservers -m copy -a "src=/tmp/file.txt dest=/tmp/file.txt"

# Install a package
ansible webservers -m apt -a "name=nginx state=present" -b
ansible webservers -m yum -a "name=httpd state=present" -b

# Start a service
ansible webservers -m service -a "name=nginx state=started enabled=yes" -b

# Create a user
ansible all -m user -a "name=devops state=present shell=/bin/bash" -b

# Remove a user
ansible all -m user -a "name=devops state=absent remove=yes" -b

# Gather facts
ansible webservers -m setup

# Gather specific facts
ansible webservers -m setup -a "filter=ansible_distribution*"

# Transfer and execute a script
ansible webservers -m script -a "/path/to/script.sh"

# Reboot servers
ansible webservers -m reboot -b

# Check disk usage
ansible all -m shell -a "df -h" -b

# Create a directory
ansible all -m file -a "path=/opt/app state=directory mode=0755 owner=app" -b

# Fetch a file from remote
ansible web01 -m fetch -a "src=/etc/nginx/nginx.conf dest=/tmp/configs/ flat=yes"

# Check uptime
ansible all -m command -a "uptime"

# Get OS info
ansible all -m setup -a "filter=ansible_distribution,ansible_distribution_version"
```

### Ad-Hoc Options

```
-i    Specify inventory file
-m    Module name
-a    Module arguments
-b    Become (sudo)
-u    Remote user
-k    Ask for SSH password
-K    Ask for sudo password
-f    Forks (parallel processes)
-v    Verbose (-vvvv for max verbosity)
--check  Dry-run mode
--diff   Show diffs
```

---

## 6. Playbooks

### Playbook Structure

```yaml
---
# Playbook: site.yml

- name: Configure Web Servers           # Play name
  hosts: webservers                     # Target hosts/groups
  become: true                          # Privilege escalation
  gather_facts: true                    # Collect system facts
  vars:                                 # Play-level variables
    http_port: 80
    app_name: myapp

  pre_tasks:                            # Run before roles
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

  tasks:                                # Main tasks
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Deploy index.html
      template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html
        owner: www-data
        mode: '0644'
      notify: Restart Nginx             # Trigger handler

  post_tasks:                           # Run after roles
    - name: Verify Nginx is running
      uri:
        url: "http://localhost:{{ http_port }}"
        status_code: 200

  handlers:                             # Run when notified
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

### Running a Playbook

```bash
# Basic run
ansible-playbook site.yml

# With custom inventory
ansible-playbook -i inventory/prod site.yml

# Dry-run (check mode)
ansible-playbook site.yml --check

# Show diffs
ansible-playbook site.yml --diff

# Limit to specific hosts
ansible-playbook site.yml --limit webservers
ansible-playbook site.yml --limit web01.example.com

# Run specific tags
ansible-playbook site.yml --tags "install,configure"

# Skip specific tags
ansible-playbook site.yml --skip-tags "deploy"

# Pass extra variables
ansible-playbook site.yml -e "version=2.0 env=production"
ansible-playbook site.yml -e "@vars/extra.yml"

# Verbose output
ansible-playbook site.yml -v     # Basic
ansible-playbook site.yml -vvvv  # Maximum

# Step through tasks
ansible-playbook site.yml --step

# Start at a specific task
ansible-playbook site.yml --start-at-task "Deploy index.html"
```

### Multi-Play Playbook

```yaml
---
- name: Configure Load Balancer
  hosts: loadbalancers
  become: true
  tasks:
    - name: Install HAProxy
      apt:
        name: haproxy
        state: present

- name: Configure Web Servers
  hosts: webservers
  become: true
  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present

- name: Configure Database Servers
  hosts: dbservers
  become: true
  tasks:
    - name: Install MySQL
      apt:
        name: mysql-server
        state: present
```

### YAML Syntax Essentials

```yaml
# String
name: "hello world"
name: hello world

# Integer
port: 8080

# Boolean
enabled: true
enabled: yes   # also valid

# List
packages:
  - nginx
  - curl
  - git

# Inline list
packages: [nginx, curl, git]

# Dictionary
database:
  host: localhost
  port: 5432
  name: mydb

# Multiline string (literal block)
script: |
  #!/bin/bash
  echo "Hello"
  echo "World"

# Multiline string (folded)
description: >
  This is a very long
  description that gets folded
  into a single line.
```

---

## 7. Variables

### Variable Types and Scope

```
Priority (highest to lowest):
1. Extra vars (-e flag)
2. Task vars (only for that task)
3. Block vars
4. Role and include vars
5. Set_facts / registered vars
6. Play vars_files
7. Play vars_prompt
8. Play vars
9. Host facts / cached set_facts
10. Playbook host_vars/*
11. Playbook group_vars/*
12. Inventory host_vars/*
13. Inventory group_vars/*
14. Inventory vars
15. Role defaults
```

### Defining Variables

```yaml
# In a playbook (play vars)
- name: Configure App
  hosts: webservers
  vars:
    app_port: 8080
    app_name: myapp
    db_host: db01.example.com

  vars_files:
    - vars/common.yml
    - vars/production.yml

  vars_prompt:
    - name: admin_password
      prompt: "Enter admin password"
      private: yes          # Input hidden
      confirm: yes          # Confirm re-entry
```

```yaml
# vars/common.yml
app_version: "1.5.0"
max_retries: 3
timeout: 30

supported_distros:
  - Ubuntu
  - CentOS
  - Debian

database:
  host: localhost
  port: 5432
  name: appdb
```

### Accessing Variables

```yaml
tasks:
  - name: Print variable
    debug:
      msg: "App is {{ app_name }} on port {{ app_port }}"

  - name: Access nested variable
    debug:
      msg: "DB host is {{ database.host }} or {{ database['host'] }}"

  - name: Access list item
    debug:
      msg: "First distro: {{ supported_distros[0] }}"
```

### Registered Variables

```yaml
tasks:
  - name: Get disk usage
    command: df -h /
    register: disk_usage

  - name: Print disk usage output
    debug:
      var: disk_usage.stdout

  - name: Print return code
    debug:
      msg: "Return code: {{ disk_usage.rc }}"

  - name: Check if service is active
    command: systemctl is-active nginx
    register: nginx_status
    ignore_errors: yes

  - name: Print nginx status
    debug:
      msg: "Nginx is {{ 'running' if nginx_status.rc == 0 else 'stopped' }}"
```

### set_fact Module

```yaml
tasks:
  - name: Get hostname
    command: hostname
    register: host_output

  - name: Set a fact from register
    set_fact:
      short_hostname: "{{ host_output.stdout }}"
      is_production: "{{ 'prod' in inventory_hostname }}"

  - name: Use the fact
    debug:
      msg: "Host: {{ short_hostname }}, Production: {{ is_production }}"
```

### Variable Filters (Jinja2)

```yaml
tasks:
  - name: Jinja2 filters examples
    debug:
      msg: |
        Upper: {{ app_name | upper }}
        Lower: {{ app_name | lower }}
        Default: {{ undefined_var | default('fallback_value') }}
        Join: {{ packages | join(', ') }}
        Length: {{ packages | length }}
        First: {{ packages | first }}
        Last: {{ packages | last }}
        Min: {{ [3,1,2] | min }}
        Max: {{ [3,1,2] | max }}
        Sorted: {{ packages | sort }}
        Unique: {{ [1,1,2,3,3] | unique }}
        Replace: {{ 'hello world' | replace('world', 'ansible') }}
        Trim: {{ '  spaces  ' | trim }}
        Int: {{ '42' | int }}
        Float: {{ '3.14' | float }}
        Bool: {{ 'yes' | bool }}
        Regex replace: {{ 'hello123' | regex_replace('[0-9]+', '') }}
        To JSON: {{ my_dict | to_json }}
        To YAML: {{ my_dict | to_yaml }}
        From JSON: {{ json_string | from_json }}
        Base64 encode: {{ 'password' | b64encode }}
        Base64 decode: {{ encoded | b64decode }}
        Hash: {{ 'password' | password_hash('sha512') }}
        Combine dicts: {{ dict1 | combine(dict2) }}
        Mandatory: {{ required_var | mandatory }}
```

---

## 8. Facts and Magic Variables

### Gathering Facts

```yaml
- name: Show system facts
  hosts: all
  gather_facts: yes     # Default: yes
  tasks:
    - name: Print OS info
      debug:
        msg: >
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
          Kernel: {{ ansible_kernel }}
          Architecture: {{ ansible_architecture }}
          Hostname: {{ ansible_hostname }}
          FQDN: {{ ansible_fqdn }}
          IP: {{ ansible_default_ipv4.address }}
          Memory: {{ ansible_memtotal_mb }} MB
          CPUs: {{ ansible_processor_vcpus }}
          Disk: {{ ansible_devices }}
```

### Useful Ansible Facts

```yaml
ansible_hostname              # Short hostname
ansible_fqdn                  # Fully qualified domain name
ansible_distribution          # Ubuntu, CentOS, Debian, etc.
ansible_distribution_version  # 20.04, 8, etc.
ansible_distribution_release  # focal, buster, etc.
ansible_os_family             # Debian, RedHat, etc.
ansible_kernel                # Linux kernel version
ansible_architecture          # x86_64, aarch64, etc.
ansible_default_ipv4.address  # Primary IPv4 address
ansible_all_ipv4_addresses    # All IPv4 addresses (list)
ansible_interfaces            # All network interfaces
ansible_eth0.ipv4.address     # Specific interface IP
ansible_memtotal_mb           # Total RAM in MB
ansible_memfree_mb            # Free RAM in MB
ansible_processor_vcpus       # Number of vCPUs
ansible_processor_count       # Physical CPU count
ansible_devices               # Block devices
ansible_mounts                # Mounted filesystems
ansible_env                   # Environment variables
ansible_user_id               # Current user
ansible_python_version        # Python version
ansible_date_time             # Date and time facts
ansible_virtualization_type   # kvm, vmware, docker, etc.
ansible_service_mgr           # systemd, upstart, etc.
ansible_pkg_mgr               # apt, yum, dnf, etc.
```

### Disabling Fact Gathering

```yaml
# Disable fact gathering (faster for large inventories)
- name: Quick task
  hosts: all
  gather_facts: no
  tasks:
    - name: Run command
      command: echo "hello"
```

### Custom Facts (Local Facts)

```bash
# On managed node, create /etc/ansible/facts.d/custom.fact
# File must be executable and output JSON or INI
```

```bash
#!/bin/bash
# /etc/ansible/facts.d/custom.fact
cat <<EOF
{
  "role": "webserver",
  "environment": "production",
  "team": "platform"
}
EOF
```

```yaml
# Access custom facts
- debug:
    msg: "Role: {{ ansible_local.custom.role }}"
```

### Magic Variables

```yaml
inventory_hostname          # Current host's name in inventory
inventory_hostname_short    # Short hostname
groups                      # All groups and their hosts dict
group_names                 # Groups the current host belongs to
hostvars                    # Variables for all hosts
hostvars[inventory_hostname]  # Variables for current host
hostvars['web01']['ansible_host']  # Specific host variable
play_hosts                  # Active hosts in current play
ansible_play_batch          # Hosts in current batch
ansible_play_hosts          # All hosts in play
ansible_playbook_python     # Python executable path
ansible_version             # Ansible version
ansible_check_mode          # True if --check flag used
ansible_diff_mode           # True if --diff flag used
ansible_verbosity           # Verbosity level (0-4)
```

```yaml
# Example: Use hostvars to reference another host's variable
- name: Configure app with DB host
  template:
    src: app.conf.j2
    dest: /etc/app/app.conf
  vars:
    db_ip: "{{ hostvars['db01.example.com']['ansible_default_ipv4']['address'] }}"
```

---

## 9. Conditionals

### when Clause

```yaml
tasks:
  # Simple condition
  - name: Install Apache on Debian
    apt:
      name: apache2
      state: present
    when: ansible_os_family == "Debian"

  # Condition with RedHat
  - name: Install httpd on RedHat
    yum:
      name: httpd
      state: present
    when: ansible_os_family == "RedHat"

  # Multiple conditions (AND)
  - name: Install on Ubuntu 20+
    apt:
      name: nginx
      state: present
    when:
      - ansible_distribution == "Ubuntu"
      - ansible_distribution_major_version | int >= 20

  # OR condition
  - name: Install on Debian or Ubuntu
    apt:
      name: nginx
      state: present
    when: ansible_distribution == "Debian" or ansible_distribution == "Ubuntu"

  # Using 'in'
  - name: Install on supported distros
    package:
      name: curl
      state: present
    when: ansible_distribution in ["Ubuntu", "Debian", "CentOS"]

  # Check registered variable
  - name: Check if file exists
    stat:
      path: /etc/nginx/nginx.conf
    register: nginx_conf

  - name: Backup existing config
    copy:
      src: /etc/nginx/nginx.conf
      dest: /etc/nginx/nginx.conf.bak
      remote_src: yes
    when: nginx_conf.stat.exists

  # Check return code
  - name: Check if user exists
    command: id myuser
    register: user_check
    ignore_errors: yes

  - name: Create user if not exists
    user:
      name: myuser
      state: present
    when: user_check.rc != 0

  # Using defined/undefined
  - name: Use variable if defined
    debug:
      msg: "Port is {{ custom_port }}"
    when: custom_port is defined

  - name: Use default if undefined
    debug:
      msg: "Port is 80"
    when: custom_port is not defined

  # String matching
  - name: Run in production only
    command: /opt/scripts/deploy.sh
    when: env is match("prod.*")

  # Check mode bypass
  - name: Task that should not run in check mode
    command: /opt/scripts/irreversible.sh
    when: not ansible_check_mode
```

---

## 10. Loops

### loop (Modern — Ansible 2.5+)

```yaml
tasks:
  # Loop over a list
  - name: Install multiple packages
    apt:
      name: "{{ item }}"
      state: present
    loop:
      - nginx
      - curl
      - git
      - vim

  # Loop over a list variable
  - name: Create users
    user:
      name: "{{ item }}"
      state: present
      shell: /bin/bash
    loop: "{{ app_users }}"

  # Loop over list of dicts
  - name: Create users with attributes
    user:
      name: "{{ item.name }}"
      uid: "{{ item.uid }}"
      groups: "{{ item.groups }}"
      state: present
    loop:
      - { name: alice, uid: 1001, groups: "wheel,docker" }
      - { name: bob,   uid: 1002, groups: "docker" }
      - { name: carol, uid: 1003, groups: "wheel" }

  # Loop with index
  - name: Print items with index
    debug:
      msg: "Item {{ ansible_loop.index }}: {{ item }}"
    loop:
      - apple
      - banana
      - cherry
    loop_control:
      index_var: idx          # Custom index variable
      label: "{{ item }}"     # Cleaner output label

  # Loop with pause
  - name: Deploy with pause between
    command: "deploy.sh {{ item }}"
    loop: "{{ servers }}"
    loop_control:
      pause: 5   # Pause 5 seconds between iterations

  # Nested loops (with subelements)
  - name: Add SSH keys for users
    authorized_key:
      user: "{{ item.0.name }}"
      key: "{{ item.1 }}"
    with_subelements:
      - "{{ users }}"
      - ssh_keys
```

### with_* (Legacy — Still Valid)

```yaml
tasks:
  # with_items
  - name: Install packages (legacy)
    apt:
      name: "{{ item }}"
      state: present
    with_items:
      - nginx
      - curl

  # with_dict
  - name: Print dict items
    debug:
      msg: "Key: {{ item.key }}, Value: {{ item.value }}"
    with_dict:
      name: "Alice"
      role: "admin"

  # with_fileglob
  - name: Copy all config files
    copy:
      src: "{{ item }}"
      dest: /etc/app/
    with_fileglob:
      - "files/configs/*.conf"

  # with_sequence
  - name: Create numbered directories
    file:
      path: "/opt/data/dir{{ item }}"
      state: directory
    with_sequence: start=1 end=5

  # with_together (zip two lists)
  - name: Set file permissions
    file:
      path: "{{ item.0 }}"
      owner: "{{ item.1 }}"
    with_together:
      - ['/opt/app', '/opt/db', '/opt/logs']
      - ['appuser', 'dbuser', 'loguser']

  # with_nested (cross product)
  - name: Grant DB access
    mysql_user:
      name: "{{ item.0 }}"
      priv: "{{ item.1 }}.*:ALL"
    with_nested:
      - ['alice', 'bob']
      - ['db1', 'db2']

  # with_first_found
  - name: Use first available template
    template:
      src: "{{ item }}"
      dest: /etc/app/config
    with_first_found:
      - "templates/{{ ansible_distribution }}.conf.j2"
      - "templates/default.conf.j2"

  # with_random_choice
  - name: Pick a random server
    debug:
      msg: "{{ item }}"
    with_random_choice:
      - "server1"
      - "server2"
      - "server3"
```

---

## 11. Handlers

### What are Handlers?

Handlers are tasks that run only when **notified** by another task. They run at the end of a play (after all tasks), and only once, regardless of how many times they're notified.

```yaml
tasks:
  - name: Install Nginx
    apt:
      name: nginx
      state: present
    notify: Start Nginx

  - name: Deploy Nginx config
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify:
      - Validate Nginx Config
      - Reload Nginx

  - name: Deploy SSL certificate
    copy:
      src: cert.pem
      dest: /etc/nginx/ssl/cert.pem
    notify: Reload Nginx

handlers:
  - name: Start Nginx
    service:
      name: nginx
      state: started
      enabled: yes

  - name: Validate Nginx Config
    command: nginx -t
    changed_when: false

  - name: Reload Nginx
    service:
      name: nginx
      state: reloaded

  - name: Restart Nginx
    service:
      name: nginx
      state: restarted
```

### Handler Behavior

```yaml
# Force handlers to run immediately (not at end of play)
tasks:
  - name: Deploy config
    template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify: Restart App

  - name: Flush handlers NOW
    meta: flush_handlers

  - name: Run health check (after restart)
    uri:
      url: http://localhost:8080/health
      status_code: 200

handlers:
  - name: Restart App
    service:
      name: myapp
      state: restarted
```

```yaml
# Listen to topics (multiple handlers responding to one notify)
tasks:
  - name: Update config
    template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify: app config changed

handlers:
  - name: Restart App
    service:
      name: myapp
      state: restarted
    listen: app config changed

  - name: Send Slack Notification
    uri:
      url: "{{ slack_webhook }}"
      method: POST
      body: '{"text":"App config changed, restarted"}'
    listen: app config changed
```

---

## 12. Templates (Jinja2)

### Basic Template

```jinja2
{# templates/nginx.conf.j2 #}

user www-data;
worker_processes {{ nginx_worker_processes | default(4) }};
pid /run/nginx.pid;

events {
    worker_connections {{ nginx_worker_connections | default(1024) }};
}

http {
    server {
        listen {{ http_port | default(80) }};
        server_name {{ ansible_fqdn }};

        {# Conditional block #}
        {% if ssl_enabled %}
        listen 443 ssl;
        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;
        {% endif %}

        location / {
            root /var/www/html;
            index index.html;
        }
    }

    {# Upstream block from list #}
    upstream backend {
        {% for server in backend_servers %}
        server {{ server.host }}:{{ server.port }} weight={{ server.weight | default(1) }};
        {% endfor %}
    }
}
```

### Jinja2 Control Structures

```jinja2
{# IF / ELIF / ELSE #}
{% if env == 'production' %}
log_level = ERROR
{% elif env == 'staging' %}
log_level = WARNING
{% else %}
log_level = DEBUG
{% endif %}

{# FOR loop #}
{% for user in admin_users %}
{{ user.name }}  {{ user.email }}
{% endfor %}

{# FOR with conditions #}
{% for host in groups['webservers'] %}
{% if hostvars[host]['ansible_default_ipv4']['address'] is defined %}
server {{ hostvars[host]['ansible_default_ipv4']['address'] }};
{% endif %}
{% endfor %}

{# FOR with loop variables #}
{% for item in items %}
Item {{ loop.index }}: {{ item }}       {# 1-based index #}
Item {{ loop.index0 }}: {{ item }}      {# 0-based index #}
{% if loop.first %}First item!{% endif %}
{% if loop.last %}Last item!{% endif %}
{% if not loop.last %},{% endif %}
{% endfor %}

{# Whitespace control with - #}
{%- for item in items -%}
{{ item }}
{%- endfor -%}

{# Comments #}
{# This is a Jinja2 comment — not rendered #}

{# Set variable in template #}
{% set max_conn = worker_processes * 1024 %}
max_connections = {{ max_conn }}
```

### Using template Module

```yaml
tasks:
  - name: Generate Nginx config
    template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      owner: root
      group: root
      mode: '0644'
      backup: yes              # Keep backup of previous version
      validate: "nginx -t -c %s"  # Validate before deploying
    notify: Reload Nginx
```

---

## 13. Roles

### Why Roles?

Roles provide a **standardized structure** for organizing playbooks into reusable components. They promote:
- Code reusability
- Separation of concerns
- Shareable via Ansible Galaxy

### Role Directory Structure

```
roles/
└── webserver/
    ├── defaults/
    │   └── main.yml        # Default variables (lowest priority)
    ├── vars/
    │   └── main.yml        # Role variables (higher priority)
    ├── tasks/
    │   ├── main.yml        # Main tasks (entry point)
    │   ├── install.yml     # Install tasks
    │   └── configure.yml   # Configuration tasks
    ├── handlers/
    │   └── main.yml        # Handlers
    ├── templates/
    │   └── nginx.conf.j2   # Jinja2 templates
    ├── files/
    │   └── index.html      # Static files
    ├── meta/
    │   └── main.yml        # Role metadata and dependencies
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    └── README.md
```

### Creating a Role

```bash
# Create role structure automatically
ansible-galaxy role init roles/webserver
```

### Role Files Example

```yaml
# roles/webserver/defaults/main.yml
nginx_port: 80
nginx_worker_processes: auto
nginx_document_root: /var/www/html
nginx_user: www-data
ssl_enabled: false
```

```yaml
# roles/webserver/tasks/main.yml
---
- name: Include install tasks
  import_tasks: install.yml

- name: Include configure tasks
  import_tasks: configure.yml
  tags: configure
```

```yaml
# roles/webserver/tasks/install.yml
---
- name: Install Nginx
  package:
    name: nginx
    state: present

- name: Ensure Nginx is started
  service:
    name: nginx
    state: started
    enabled: yes
```

```yaml
# roles/webserver/tasks/configure.yml
---
- name: Deploy Nginx configuration
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: '0644'
    validate: "nginx -t -c %s"
  notify: Reload Nginx

- name: Create document root
  file:
    path: "{{ nginx_document_root }}"
    state: directory
    owner: "{{ nginx_user }}"
    mode: '0755'
```

```yaml
# roles/webserver/handlers/main.yml
---
- name: Reload Nginx
  service:
    name: nginx
    state: reloaded

- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

```yaml
# roles/webserver/meta/main.yml
---
galaxy_info:
  author: yourname
  description: Configure Nginx webserver
  license: MIT
  min_ansible_version: "2.10"
  platforms:
    - name: Ubuntu
      versions:
        - focal
        - jammy
  galaxy_tags:
    - nginx
    - webserver

dependencies:
  - role: common          # This role depends on 'common'
  - role: ssl_certs
    vars:
      ssl_domain: "{{ app_domain }}"
```

### Using Roles in Playbooks

```yaml
---
- name: Configure webservers
  hosts: webservers
  become: true
  roles:
    - common
    - webserver
    - { role: firewall, firewall_port: 80 }

# Alternative with import_role and include_role
- name: Configure webservers
  hosts: webservers
  tasks:
    - name: Apply common role
      import_role:
        name: common

    - name: Conditionally apply webserver role
      include_role:
        name: webserver
      when: install_nginx | bool
```

### import_role vs include_role

| Feature | import_role | include_role |
|---|---|---|
| **Processing** | Static (pre-processing) | Dynamic (at runtime) |
| **Conditionals** | Applied to all tasks | Applied to include only |
| **Loops** | Cannot use loops | Can use loops |
| **Tags** | Tags apply to all tasks | Tags apply to include task |
| **Use case** | Standard role inclusion | Dynamic/conditional roles |

---

## 14. Ansible Vault

### What is Vault?

Ansible Vault encrypts sensitive data (passwords, keys, secrets) in YAML files using AES-256 encryption.

### Encrypting Files

```bash
# Encrypt an entire file
ansible-vault encrypt secrets.yml

# Decrypt a file
ansible-vault decrypt secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# View encrypted file content
ansible-vault view secrets.yml

# Re-key (change vault password)
ansible-vault rekey secrets.yml

# Create new encrypted file
ansible-vault create secrets.yml

# Encrypt a single string
ansible-vault encrypt_string 'mypassword' --name 'db_password'
```

### Encrypted String Inline

```yaml
# vars/secrets.yml (generated with encrypt_string)
db_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  38623131313933393834393566393932373932393462...
  ...

api_key: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  61353734373138356663303232376163356561633663...
  ...
```

### Running Playbooks with Vault

```bash
# Prompt for vault password
ansible-playbook site.yml --ask-vault-pass

# Use password file
ansible-vault encrypt secrets.yml --vault-password-file ~/.vault_pass

ansible-playbook site.yml --vault-password-file ~/.vault_pass

# Set environment variable
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass
ansible-playbook site.yml

# Multiple vault IDs (Ansible 2.4+)
ansible-vault encrypt secrets.yml --vault-id prod@~/.vault_prod
ansible-vault encrypt dev_secrets.yml --vault-id dev@~/.vault_dev

ansible-playbook site.yml \
  --vault-id prod@~/.vault_prod \
  --vault-id dev@~/.vault_dev
```

### Best Practice: Separate Encrypted Files

```
vars/
├── main.yml        # Non-sensitive vars (plain text)
└── secrets.yml     # Sensitive vars (encrypted)
```

```yaml
# playbook.yml
- hosts: all
  vars_files:
    - vars/main.yml
    - vars/secrets.yml
```

---

## 15. Ansible Modules

### Core Modules by Category

#### File Management

```yaml
# file — Manage files and directories
- file:
    path: /opt/app
    state: directory          # directory | file | link | absent | touch
    owner: appuser
    group: appgroup
    mode: '0755'
    recurse: yes              # Apply recursively

# copy — Copy files
- copy:
    src: files/app.conf       # Local file
    dest: /etc/app/app.conf
    owner: root
    mode: '0644'
    backup: yes

# template — Render Jinja2 template
- template:
    src: templates/app.conf.j2
    dest: /etc/app/app.conf

# fetch — Fetch file from remote
- fetch:
    src: /var/log/app.log
    dest: logs/{{ inventory_hostname }}/
    flat: no

# lineinfile — Manage single lines in files
- lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin'
    line: 'PermitRootLogin no'
    state: present
    backup: yes

# blockinfile — Manage blocks in files
- blockinfile:
    path: /etc/hosts
    block: |
      192.168.1.10 web01
      192.168.1.11 web02
    marker: "# {mark} ANSIBLE MANAGED BLOCK"

# replace — Replace pattern in file
- replace:
    path: /etc/app.conf
    regexp: 'OLD_VALUE'
    replace: 'NEW_VALUE'

# stat — Get file info
- stat:
    path: /etc/nginx/nginx.conf
  register: conf_stat

# find — Find files
- find:
    paths: /var/log
    patterns: "*.log"
    age: "7d"               # Older than 7 days
    recurse: yes
  register: old_logs

# archive — Create archive
- archive:
    path: /opt/app
    dest: /tmp/app-backup.tar.gz
    format: gz

# unarchive — Extract archive
- unarchive:
    src: /tmp/app.tar.gz      # Local source
    dest: /opt/
    remote_src: no            # yes = source on remote
```

#### Package Management

```yaml
# apt — Debian/Ubuntu
- apt:
    name:
      - nginx
      - curl
      - python3-pip
    state: present            # present | absent | latest | build-dep
    update_cache: yes
    cache_valid_time: 3600

# yum — CentOS/RHEL 7
- yum:
    name: httpd
    state: present

# dnf — RHEL 8+ / Fedora
- dnf:
    name: httpd
    state: latest

# package — OS-agnostic
- package:
    name: curl
    state: present

# pip — Python packages
- pip:
    name:
      - flask
      - gunicorn
    state: present
    virtualenv: /opt/app/venv
    virtualenv_python: python3

# yum_repository — Add repo
- yum_repository:
    name: epel
    description: EPEL YUM repo
    baseurl: https://download.fedoraproject.org/pub/epel/$releasever/$basearch/
    gpgkey: https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-8
    enabled: yes
    gpgcheck: yes
```

#### Service Management

```yaml
# service — Manage services
- service:
    name: nginx
    state: started            # started | stopped | restarted | reloaded
    enabled: yes              # Start on boot

# systemd — Advanced service management
- systemd:
    name: myapp
    state: started
    enabled: yes
    daemon_reload: yes        # Reload systemd daemon
    masked: no

# Create a systemd service file
- copy:
    dest: /etc/systemd/system/myapp.service
    content: |
      [Unit]
      Description=My Application
      After=network.target

      [Service]
      Type=simple
      User=appuser
      ExecStart=/opt/app/bin/app
      Restart=always

      [Install]
      WantedBy=multi-user.target
  notify:
    - Reload systemd
    - Restart myapp
```

#### User and Group Management

```yaml
# user — Manage users
- user:
    name: devops
    uid: 1500
    comment: "DevOps User"
    shell: /bin/bash
    home: /home/devops
    groups:
      - sudo
      - docker
    append: yes               # Add to groups (don't replace)
    state: present
    create_home: yes
    password: "{{ user_password | password_hash('sha512') }}"
    update_password: on_create  # always | on_create

# group — Manage groups
- group:
    name: devops
    gid: 1500
    state: present

# authorized_key — Manage SSH keys
- authorized_key:
    user: devops
    state: present
    key: "{{ lookup('file', '~/.ssh/devops.pub') }}"
    exclusive: no             # Don't remove other keys
```

#### Network and System

```yaml
# hostname — Set hostname
- hostname:
    name: web01.example.com

# timezone — Set timezone
- timezone:
    name: America/New_York

# cron — Manage cron jobs
- cron:
    name: "Backup database"
    minute: "0"
    hour: "2"
    day: "*"
    month: "*"
    weekday: "*"
    job: "/opt/scripts/backup_db.sh >> /var/log/backup.log 2>&1"
    user: dbadmin
    state: present

# sysctl — Manage kernel parameters
- sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    sysctl_set: yes
    state: present
    reload: yes

# mount — Manage mounts
- mount:
    path: /mnt/data
    src: /dev/sdb1
    fstype: ext4
    opts: defaults
    state: mounted            # mounted | unmounted | present | absent

# firewalld — Firewall management
- firewalld:
    service: http
    permanent: yes
    state: enabled
    immediate: yes

- firewalld:
    port: 8080/tcp
    permanent: yes
    state: enabled

# ufw — Ubuntu Firewall
- ufw:
    rule: allow
    port: '80'
    proto: tcp
    state: enabled
```

#### Command Execution

```yaml
# command — Execute command (no shell features)
- command: /usr/bin/myapp --config /etc/myapp.conf
  args:
    chdir: /opt/myapp         # Change directory before running
    creates: /opt/myapp/data  # Skip if this file exists
    removes: /tmp/lockfile    # Skip if this file doesn't exist

# shell — Execute via shell (supports pipes, redirects, etc.)
- shell: "ps aux | grep nginx | grep -v grep | awk '{print $2}'"
  register: nginx_pids

# raw — Execute raw SSH command (no Python needed)
- raw: apt-get install -y python3
  when: ansible_os_family == "Debian"

# script — Run local script on remote
- script: scripts/setup.sh
  args:
    chdir: /opt/
    creates: /opt/app/.initialized

# expect — Interact with programs expecting input
- expect:
    command: passwd devops
    responses:
      'New password': "{{ user_password }}"
      'Retype new password': "{{ user_password }}"
```

#### Web and API

```yaml
# uri — Interact with HTTP APIs
- uri:
    url: https://api.example.com/health
    method: GET
    status_code: 200
    headers:
      Authorization: "Bearer {{ api_token }}"
      Content-Type: application/json
  register: api_response

- uri:
    url: https://api.example.com/deploy
    method: POST
    body_format: json
    body:
      app: myapp
      version: "{{ app_version }}"
    status_code: [200, 201]
    validate_certs: yes
    timeout: 30

# get_url — Download files
- get_url:
    url: https://download.example.com/app-1.0.tar.gz
    dest: /tmp/app.tar.gz
    mode: '0644'
    checksum: sha256:abc123...
    timeout: 60
```

#### Database Modules

```yaml
# mysql_db
- mysql_db:
    name: appdb
    state: present
    login_user: root
    login_password: "{{ mysql_root_password }}"

# mysql_user
- mysql_user:
    name: appuser
    password: "{{ app_db_password }}"
    priv: "appdb.*:ALL"
    host: localhost
    state: present

# postgresql_db
- postgresql_db:
    name: appdb
    owner: appuser
    state: present
  become_user: postgres

# postgresql_user
- postgresql_user:
    db: appdb
    name: appuser
    password: "{{ pg_password }}"
    priv: "ALL"
    state: present
  become_user: postgres
```

#### Cloud Modules (AWS Example)

```yaml
# aws ec2 instance
- ec2_instance:
    name: "web-server-{{ env }}"
    instance_type: t3.micro
    image_id: ami-0abcdef1234567890
    region: us-east-1
    key_name: my-key-pair
    security_groups:
      - web-sg
    vpc_subnet_id: subnet-12345
    tags:
      Environment: "{{ env }}"
      Team: platform
    state: running

# s3 bucket
- s3_bucket:
    name: my-app-bucket
    state: present
    region: us-east-1
    versioning: yes
    tags:
      Environment: production
```

### Useful Utility Modules

```yaml
# debug — Print messages/variables
- debug:
    msg: "Server is {{ ansible_fqdn }}"
- debug:
    var: my_variable

# pause — Wait for input or time
- pause:
    seconds: 30
- pause:
    prompt: "Press Enter to continue, Ctrl+C to abort"

# wait_for — Wait for condition
- wait_for:
    host: "{{ inventory_hostname }}"
    port: 80
    timeout: 60
    state: started

- wait_for:
    path: /tmp/app.ready
    timeout: 120

- wait_for:
    host: localhost
    port: 5432
    delay: 5
    timeout: 60
    state: drained            # Port becomes unavailable

# assert — Validate conditions
- assert:
    that:
      - ansible_memtotal_mb >= 2048
      - ansible_processor_vcpus >= 2
    fail_msg: "Server does not meet minimum requirements"
    success_msg: "Server meets requirements"

# fail — Intentionally fail
- fail:
    msg: "Deployment aborted: environment not set"
  when: env is not defined

# meta — Control playbook flow
- meta: flush_handlers          # Run pending handlers now
- meta: clear_facts             # Clear gathered facts
- meta: refresh_inventory       # Reload inventory
- meta: end_play                # End current play
- meta: end_host                # Skip remaining tasks for host
- meta: reset_connection        # Reset SSH connection

# include_tasks / import_tasks
- import_tasks: tasks/setup.yml
- include_tasks: "tasks/{{ ansible_os_family }}.yml"

# include_vars
- include_vars: "vars/{{ env }}.yml"
- include_vars:
    dir: vars/
    extensions: [yml, yaml]
```

---

## 16. Collections

### What are Collections?

Collections are a packaging format for Ansible content (modules, plugins, roles, playbooks). They enable distribution via **Ansible Galaxy** or **Automation Hub**.

### Installing Collections

```bash
# Install from Galaxy
ansible-galaxy collection install community.general
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install azure.azcollection
ansible-galaxy collection install kubernetes.core

# Install specific version
ansible-galaxy collection install community.general:==5.0.0

# Install from requirements.yml
ansible-galaxy collection install -r requirements.yml

# Install to custom path
ansible-galaxy collection install community.general -p ./collections
```

### requirements.yml

```yaml
# requirements.yml
collections:
  - name: community.general
    version: ">=5.0.0"
  - name: amazon.aws
    version: ">=3.0.0"
  - name: azure.azcollection
  - name: kubernetes.core
  - name: community.docker
    source: https://galaxy.ansible.com

roles:
  - name: geerlingguy.nginx
  - name: geerlingguy.mysql
    version: ">=3.0"
```

### Using Collection Modules

```yaml
# Using fully qualified collection name (FQCN)
- name: Create EC2 instance
  amazon.aws.ec2_instance:
    name: my-instance
    instance_type: t3.micro
    image_id: ami-12345

# Using community.general modules
- name: Manage GitHub release
  community.general.github_release:
    user: myorg
    repo: myapp
    tag: v1.0.0
    state: present
    token: "{{ github_token }}"

# Kubernetes
- name: Create namespace
  kubernetes.core.k8s:
    name: production
    api_version: v1
    kind: Namespace
    state: present
```

### Configuring Collection Path

```ini
# ansible.cfg
[defaults]
collections_paths = ./collections:~/.ansible/collections:/usr/share/ansible/collections
```

---

## 17. Dynamic Inventory

### Why Dynamic Inventory?

Static inventory doesn't work well for cloud environments where servers come and go. Dynamic inventory queries the cloud API at runtime.

### AWS Dynamic Inventory

```bash
# Install required collection
ansible-galaxy collection install amazon.aws

# Inventory file: aws_ec2.yml
```

```yaml
# inventory/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
  - us-west-2
filters:
  instance-state-name: running
  tag:Environment: production
keyed_groups:
  - key: tags.Role
    prefix: role
  - key: placement.region
    prefix: region
  - key: instance_type
    prefix: type
hostnames:
  - tag:Name
  - dns-name
  - private-ip-address
compose:
  ansible_host: private_ip_address
  ansible_user: "'ec2-user'"
```

```bash
# Test dynamic inventory
ansible-inventory -i inventory/aws_ec2.yml --list
ansible-inventory -i inventory/aws_ec2.yml --graph
```

### Custom Dynamic Inventory Script

```python
#!/usr/bin/env python3
# inventory/dynamic_inventory.py

import json
import sys
import requests

def get_inventory():
    # Query your CMDB/API
    response = requests.get("https://cmdb.example.com/api/hosts")
    hosts = response.json()

    inventory = {
        "_meta": {
            "hostvars": {}
        },
        "all": {
            "hosts": [],
            "children": ["webservers", "dbservers"]
        },
        "webservers": {
            "hosts": [],
            "vars": {
                "ansible_user": "webadmin"
            }
        },
        "dbservers": {
            "hosts": [],
            "vars": {
                "ansible_user": "dbadmin"
            }
        }
    }

    for host in hosts:
        hostname = host["hostname"]
        inventory["all"]["hosts"].append(hostname)
        if host["role"] == "web":
            inventory["webservers"]["hosts"].append(hostname)
        elif host["role"] == "db":
            inventory["dbservers"]["hosts"].append(hostname)

        inventory["_meta"]["hostvars"][hostname] = {
            "ansible_host": host["ip"],
            "environment": host["environment"]
        }

    return inventory

if __name__ == "__main__":
    if len(sys.argv) == 2 and sys.argv[1] == "--list":
        print(json.dumps(get_inventory(), indent=2))
    elif len(sys.argv) == 3 and sys.argv[1] == "--host":
        # Return vars for specific host
        print(json.dumps({}))
    else:
        print(json.dumps({}))
```

```bash
chmod +x inventory/dynamic_inventory.py
ansible -i inventory/dynamic_inventory.py all --list-hosts
```

---

## 18. Error Handling and Debugging

### ignore_errors

```yaml
tasks:
  - name: Try to stop service (may not exist)
    service:
      name: oldapp
      state: stopped
    ignore_errors: yes       # Continue even if task fails

  - name: This always runs
    debug:
      msg: "Continuing regardless"
```

### failed_when

```yaml
tasks:
  - name: Check application health
    uri:
      url: http://localhost:8080/health
    register: health_check
    failed_when:
      - health_check.status != 200
      - "'healthy' not in health_check.json.status"

  - name: Run script and check output
    command: /opt/scripts/check.sh
    register: result
    failed_when:
      - result.rc != 0
      - "'WARNING' not in result.stdout"
```

### changed_when

```yaml
tasks:
  - name: Check current version
    command: myapp --version
    register: version_output
    changed_when: false       # This never marks as changed

  - name: Apply configuration
    command: myapp configure --file /etc/myapp.conf
    register: configure_result
    changed_when: "'Configuration updated' in configure_result.stdout"
```

### block / rescue / always

```yaml
tasks:
  - block:
      - name: Deploy application
        command: /opt/scripts/deploy.sh

      - name: Run smoke tests
        command: /opt/scripts/smoke_test.sh

      - name: Update load balancer
        uri:
          url: "{{ lb_api }}/register"
          method: POST
          body_format: json
          body:
            host: "{{ inventory_hostname }}"

    rescue:
      - name: Rollback on failure
        command: /opt/scripts/rollback.sh

      - name: Send failure notification
        uri:
          url: "{{ slack_webhook }}"
          method: POST
          body_format: json
          body:
            text: "Deployment failed on {{ inventory_hostname }}"

    always:
      - name: Clean up temp files
        file:
          path: /tmp/deploy_temp
          state: absent

      - name: Record deployment attempt
        lineinfile:
          path: /var/log/deployments.log
          line: "{{ ansible_date_time.iso8601 }} - Deployment attempted"
          create: yes
```

### Debugging

```bash
# Verbose levels
ansible-playbook site.yml -v      # Task output
ansible-playbook site.yml -vv     # More detail
ansible-playbook site.yml -vvv    # Connection details
ansible-playbook site.yml -vvvv   # Maximum (SSH level)

# Check mode (dry run)
ansible-playbook site.yml --check

# Diff mode
ansible-playbook site.yml --diff

# Step through tasks
ansible-playbook site.yml --step

# Start at specific task
ansible-playbook site.yml --start-at-task "Deploy config"
```

```yaml
# debug module
- debug:
    msg: "Variable value: {{ my_var }}"
    verbosity: 1              # Only show at -v and above

- debug:
    var: hostvars[inventory_hostname]

# ansible.builtin.debug breakpoint
- name: Interactive debugger
  debug:
    msg: "Check variables here"
  debugger: on_failed         # on_failed | on_unreachable | on_skipped | always
```

### Retry and Until

```yaml
tasks:
  - name: Wait for app to become ready
    uri:
      url: http://localhost:8080/health
      status_code: 200
    register: result
    until: result.status == 200
    retries: 10               # Retry up to 10 times
    delay: 5                  # Wait 5 seconds between retries

  - name: Wait for DB connection
    command: mysql -u root -p{{ db_password }} -e "SELECT 1"
    register: db_check
    until: db_check.rc == 0
    retries: 5
    delay: 10
    ignore_errors: yes
```

### any_errors_fatal and max_fail_percentage

```yaml
- name: Critical deployment
  hosts: webservers
  any_errors_fatal: true      # Stop entire play if ANY host fails
  tasks:
    - name: Deploy app
      command: /opt/deploy.sh

- name: Rolling deployment
  hosts: webservers
  max_fail_percentage: 20     # Abort if more than 20% of hosts fail
  tasks:
    - name: Deploy app
      command: /opt/deploy.sh
```

---

## 19. Tags

### Adding Tags

```yaml
tasks:
  - name: Install Nginx
    apt:
      name: nginx
      state: present
    tags:
      - install
      - nginx
      - packages

  - name: Configure Nginx
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    tags:
      - configure
      - nginx

  - name: Deploy application code
    git:
      repo: https://github.com/org/app.git
      dest: /opt/app
    tags:
      - deploy
      - app

# Tag a block of tasks
- block:
    - name: Install app
      apt:
        name: myapp
        state: present
    - name: Configure app
      template:
        src: app.conf.j2
        dest: /etc/app.conf
  tags: app

# Special tags
- name: Always run this
  debug:
    msg: "This always runs"
  tags: always              # always tag: runs even with --tags

- name: Never run unless explicitly requested
  command: /opt/scripts/risky.sh
  tags: never               # never tag: only runs with --tags never
```

### Running with Tags

```bash
# Run only tasks with specific tags
ansible-playbook site.yml --tags "install,configure"

# Skip tasks with specific tags
ansible-playbook site.yml --skip-tags "deploy"

# List available tags
ansible-playbook site.yml --list-tags

# List tasks that would run
ansible-playbook site.yml --tags install --list-tasks
```

---

## 20. Ansible Galaxy

### Galaxy Overview

Ansible Galaxy is a community hub for sharing Ansible content (roles and collections).

```bash
# Search for roles
ansible-galaxy search nginx --author geerlingguy

# Install a role
ansible-galaxy role install geerlingguy.nginx

# Install specific version
ansible-galaxy role install geerlingguy.nginx,3.0.0

# Install from requirements.yml
ansible-galaxy install -r requirements.yml

# List installed roles
ansible-galaxy role list

# Remove a role
ansible-galaxy role remove geerlingguy.nginx

# Initialize a new role
ansible-galaxy role init roles/my_role

# Install collection
ansible-galaxy collection install community.general

# Show collection info
ansible-galaxy collection list
```

### requirements.yml (Combined)

```yaml
# requirements.yml
---
roles:
  - name: geerlingguy.nginx
    version: "3.1.0"
  - name: geerlingguy.mysql
    version: ">=3.0"
  - name: dev-sec.os-hardening

collections:
  - name: community.general
    version: ">=5.0.0"
  - name: amazon.aws
    version: ">=3.0.0"
  - name: community.docker
  - name: kubernetes.core
```

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

---

## 21. Advanced Topics

### Delegation and Local Actions

```yaml
tasks:
  # Run task on a different host
  - name: Update load balancer on lb01
    command: haproxy-cli "disable server backend/{{ inventory_hostname }}"
    delegate_to: lb01.example.com

  # Run task locally (on control node)
  - name: Add DNS record locally
    command: dig +short {{ inventory_hostname }}
    delegate_to: localhost

  # local_action shorthand
  - name: Wait for SSH
    local_action:
      module: wait_for
      host: "{{ inventory_hostname }}"
      port: 22
      timeout: 300

  # Delegate facts
  - name: Get primary DB from config
    command: get_primary_db.sh
    delegate_to: db01
    delegate_facts: true     # Store facts for db01, not current host
```

### Run Once

```yaml
tasks:
  - name: Run DB migration (only once, not per host)
    command: /opt/app/manage.py migrate
    run_once: true
    delegate_to: app01.example.com
```

### Serial (Rolling Updates)

```yaml
- name: Rolling deployment
  hosts: webservers
  serial: 2               # Process 2 hosts at a time

# Or percentage
- name: Rolling deployment
  hosts: webservers
  serial: "30%"           # Process 30% at a time

# Progressive batches
- name: Canary deployment
  hosts: webservers
  serial:
    - 1                   # First: 1 host
    - 5                   # Then: 5 hosts
    - "50%"               # Then: 50% of remaining
    - "100%"              # Then: all remaining
```

### Pre/Post Tasks with Delegation (Zero-downtime deployment)

```yaml
- name: Zero-downtime rolling deploy
  hosts: webservers
  serial: 1

  pre_tasks:
    - name: Remove from load balancer
      uri:
        url: "http://{{ lb_host }}/api/remove"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
      delegate_to: localhost

    - name: Wait for connections to drain
      pause:
        seconds: 30

  tasks:
    - name: Deploy new version
      git:
        repo: https://github.com/org/app.git
        dest: /opt/app
        version: "{{ app_version }}"

    - name: Restart application
      service:
        name: myapp
        state: restarted

  post_tasks:
    - name: Verify app health
      uri:
        url: "http://{{ inventory_hostname }}:8080/health"
        status_code: 200

    - name: Add back to load balancer
      uri:
        url: "http://{{ lb_host }}/api/add"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
      delegate_to: localhost
```

### Async Tasks

```yaml
tasks:
  # Start async task (fire and forget)
  - name: Start long-running backup
    command: /opt/scripts/backup.sh
    async: 3600              # Max runtime: 1 hour
    poll: 0                  # Don't wait (fire and forget)
    register: backup_job

  # Start async and poll
  - name: Run database optimization
    command: /opt/scripts/optimize_db.sh
    async: 3600
    poll: 30                 # Check every 30 seconds
    register: optimize_job

  # Check async status later
  - name: Check backup job status
    async_status:
      jid: "{{ backup_job.ansible_job_id }}"
    register: job_result
    until: job_result.finished
    retries: 60
    delay: 60
```

### Strategies

```yaml
- name: Playbook with strategy
  hosts: all
  strategy: free            # Default: linear
  # free: Each host proceeds independently (don't wait for others)
  # linear: All hosts complete each task before next (default)
  # host_pinned: Like free but pins tasks to hosts
  tasks:
    - name: Task 1
      command: sleep 5
    - name: Task 2
      command: echo "done"
```

### Lookups

```yaml
tasks:
  # Read local file
  - debug:
      msg: "{{ lookup('file', '/etc/motd') }}"

  # Read environment variable
  - debug:
      msg: "HOME: {{ lookup('env', 'HOME') }}"

  # DNS lookup
  - debug:
      msg: "{{ lookup('dig', 'example.com') }}"

  # Generate password
  - debug:
      msg: "{{ lookup('password', '/tmp/pass length=16 chars=ascii_letters,digits') }}"

  # Read template inline
  - debug:
      msg: "{{ lookup('template', 'templates/greeting.j2') }}"

  # Read CSV
  - debug:
      msg: "{{ lookup('csvfile', 'web01 file=hosts.csv col=1 delimiter=,') }}"

  # Pipe (run command locally and get output)
  - debug:
      msg: "{{ lookup('pipe', 'date +%Y%m%d') }}"

  # URL lookup
  - debug:
      msg: "{{ lookup('url', 'https://api.example.com/version') }}"

  # List of files
  - copy:
      src: "{{ item }}"
      dest: /etc/app/
    with_fileglob:
      - "{{ lookup('fileglob', 'files/*.conf') }}"
```

### Plugins

```
Plugin Types:
- action      — Modify task behavior (copy, template, etc.)
- become      — Privilege escalation (sudo, su, pbrun)
- cache       — Cache fact data (jsonfile, redis, memcached)
- callback    — Customize output (json, yaml, minimal, profile_tasks)
- connection  — Transport plugins (ssh, local, docker, winrm)
- filter      — Jinja2 custom filters
- inventory   — Dynamic inventory sources
- lookup      — Fetch data from external sources
- strategy    — Execution strategy (linear, free)
- test        — Jinja2 custom tests
- vars        — Load variables (host_group_vars, etc.)
```

```ini
# ansible.cfg — Enable callback plugins
[defaults]
callback_whitelist = profile_tasks, timer, json

# Use JSON output
[defaults]
stdout_callback = json
```

### Custom Filter Plugin

```python
# filter_plugins/custom_filters.py

def to_snake_case(value):
    """Convert CamelCase to snake_case"""
    import re
    s1 = re.sub('(.)([A-Z][a-z]+)', r'\1_\2', value)
    return re.sub('([a-z0-9])([A-Z])', r'\1_\2', s1).lower()

def mask_password(value, visible=2):
    """Mask all but last N characters of a string"""
    if len(value) <= visible:
        return '*' * len(value)
    return '*' * (len(value) - visible) + value[-visible:]

class FilterModule(object):
    def filters(self):
        return {
            'to_snake_case': to_snake_case,
            'mask_password': mask_password,
        }
```

```yaml
# Usage
- debug:
    msg: "{{ 'MyAppName' | to_snake_case }}"      # my_app_name
    msg: "{{ 'mysecret123' | mask_password(3) }}" # ********123
```

### Ansible AWX / Automation Controller

AWX is the open-source upstream of Red Hat Ansible Automation Platform.

Key features:
- Web UI for managing playbooks
- RBAC (Role-Based Access Control)
- Job scheduling
- Workflow orchestration
- Credential management
- Real-time job output
- REST API

---

## 22. Best Practices

### Directory Structure

```
project/
├── ansible.cfg                 # Project-level config
├── site.yml                    # Master playbook
├── webservers.yml              # Per-group playbooks
├── dbservers.yml
├── inventory/
│   ├── production/
│   │   ├── hosts               # Production inventory
│   │   ├── group_vars/
│   │   │   ├── all.yml
│   │   │   └── webservers.yml
│   │   └── host_vars/
│   │       └── web01.yml
│   └── staging/
│       ├── hosts
│       └── group_vars/
│           └── all.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   └── database/
├── group_vars/
│   └── all/
│       ├── main.yml            # Non-sensitive vars
│       └── vault.yml           # Vault-encrypted vars
├── host_vars/
├── library/                    # Custom modules
├── filter_plugins/             # Custom filters
├── callback_plugins/           # Custom callbacks
└── files/
```

### Naming Conventions

```yaml
# Good task names — descriptive, action-oriented
- name: Install Nginx web server
- name: Create application user 'appuser'
- name: Deploy Nginx configuration from template
- name: Ensure Nginx service is running and enabled

# Bad task names
- name: nginx
- name: task1
- name: do the thing
```

### Variable Naming

```yaml
# Use underscores, not dashes
app_port: 8080            # Good
app-port: 8080            # Bad (causes issues)

# Prefix role variables with role name
nginx_port: 80            # Good (inside nginx role)
port: 80                  # Bad (may conflict)

# Boolean: use explicit true/false
ssl_enabled: true         # Good
ssl_enabled: yes          # Also valid but less clear

# Sensitive data: always use vault
db_password: !vault |     # Good
  $ANSIBLE_VAULT;1.1;AES256
  ...

db_password: plaintext    # Bad — never commit plain secrets
```

### Task Best Practices

```yaml
tasks:
  # Use FQCN for modules in newer playbooks
  - ansible.builtin.package:
      name: nginx
      state: present

  # Always specify state explicitly
  - apt:
      name: nginx
      state: present    # Don't rely on default

  # Use package module for cross-distro support
  - package:
      name: curl
      state: present

  # Validate templates before deploying
  - template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: "nginx -t -c %s"

  # Specify file modes as strings (not integers)
  - file:
      path: /etc/app/secret.key
      mode: '0600'      # String — Good
      # mode: 0600      # Can cause issues in YAML

  # Use changed_when to control idempotency
  - command: myapp --configure
    changed_when: "'already configured' not in result.stdout"
    register: result
```

### Security Best Practices

```yaml
# 1. Never store plaintext secrets in playbooks or vars
#    Use ansible-vault or external secrets manager

# 2. Use least privilege
- name: Run task as specific user
  become_user: appuser
  command: /opt/app/deploy.sh

# 3. Validate SSL certificates
- uri:
    url: https://api.example.com
    validate_certs: yes    # Default but be explicit

# 4. Use no_log for sensitive tasks
- name: Set database password
  mysql_user:
    name: appuser
    password: "{{ db_password }}"
  no_log: true              # Suppress sensitive output

# 5. Manage SSH key properly
- authorized_key:
    user: deploy
    key: "{{ lookup('file', 'keys/deploy.pub') }}"
    exclusive: yes          # Remove other keys
    state: present

# 6. Disable root login
- lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin'
    line: 'PermitRootLogin no'

# 7. Use specific package versions in production
- apt:
    name: "nginx={{ nginx_version }}"
    state: present
```

### Idempotency

```yaml
# Good — idempotent (can run multiple times safely)
- file:
    path: /opt/app
    state: directory

- lineinfile:
    path: /etc/hosts
    line: "192.168.1.10 web01"
    regexp: '^192\.168\.1\.10'

# Bad — not idempotent (appends every time)
- shell: echo "192.168.1.10 web01" >> /etc/hosts

# Use creates/removes for commands
- command: /opt/scripts/initialize.sh
  args:
    creates: /opt/app/.initialized  # Skip if already done
```

### Testing Your Playbooks

```bash
# Syntax check
ansible-playbook site.yml --syntax-check

# Check mode (dry run)
ansible-playbook site.yml --check

# Lint with ansible-lint
pip install ansible-lint
ansible-lint site.yml

# Molecule for role testing
pip install molecule[docker]
cd roles/webserver
molecule init scenario
molecule test
```

### Performance Tips

```ini
# ansible.cfg
[defaults]
forks = 20                    # Parallel tasks (default: 5)
gathering = smart             # Cache facts (smart | explicit | implicit)
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400  # Cache facts for 24 hours

[ssh_connection]
pipelining = True             # Reduces SSH operations
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

```yaml
# Gather facts only when needed
- hosts: webservers
  gather_facts: no            # Disable if not needed

# Target specific fact subsets
- setup:
    gather_subset:
      - network
      - hardware
      - "!all"                # Only network and hardware
```

---

## 23. Sample Use Cases and Scenarios

### Scenario 1: LAMP Stack Deployment

```yaml
# playbooks/lamp_stack.yml
---
- name: Deploy LAMP Stack
  hosts: webservers
  become: true
  vars:
    mysql_root_password: "{{ vault_mysql_root_password }}"
    db_name: myappdb
    db_user: appuser
    db_password: "{{ vault_db_password }}"

  tasks:
    # Apache
    - name: Install Apache
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Enable Apache modules
      apache2_module:
        name: "{{ item }}"
        state: present
      loop:
        - rewrite
        - ssl
        - headers
      notify: Restart Apache

    # MySQL
    - name: Install MySQL server
      apt:
        name:
          - mysql-server
          - python3-mysqldb
        state: present

    - name: Start MySQL
      service:
        name: mysql
        state: started
        enabled: yes

    - name: Set MySQL root password
      mysql_user:
        name: root
        password: "{{ mysql_root_password }}"
        login_unix_socket: /var/run/mysqld/mysqld.sock
        state: present
      no_log: true

    - name: Create application database
      mysql_db:
        name: "{{ db_name }}"
        state: present
        login_user: root
        login_password: "{{ mysql_root_password }}"

    - name: Create application DB user
      mysql_user:
        name: "{{ db_user }}"
        password: "{{ db_password }}"
        priv: "{{ db_name }}.*:ALL"
        state: present
        login_user: root
        login_password: "{{ mysql_root_password }}"
      no_log: true

    # PHP
    - name: Install PHP
      apt:
        name:
          - php
          - php-mysql
          - php-curl
          - php-xml
          - libapache2-mod-php
        state: present
      notify: Restart Apache

    - name: Deploy application
      git:
        repo: https://github.com/org/myapp.git
        dest: /var/www/html/myapp
        version: "{{ app_version | default('main') }}"

    - name: Configure Apache virtual host
      template:
        src: templates/vhost.conf.j2
        dest: /etc/apache2/sites-available/myapp.conf
      notify: Restart Apache

    - name: Enable virtual host
      command: a2ensite myapp.conf
      args:
        creates: /etc/apache2/sites-enabled/myapp.conf
      notify: Restart Apache

  handlers:
    - name: Restart Apache
      service:
        name: apache2
        state: restarted
```

### Scenario 2: Multi-Environment Application Deployment

```
project/
├── inventory/
│   ├── staging/hosts
│   └── production/hosts
├── group_vars/
│   ├── all/
│   │   ├── main.yml
│   │   └── vault.yml
│   ├── staging/
│   │   └── main.yml
│   └── production/
│       └── main.yml
└── deploy.yml
```

```yaml
# group_vars/staging/main.yml
env: staging
app_version: develop
max_connections: 100
debug_mode: true

# group_vars/production/main.yml
env: production
app_version: "{{ release_version }}"
max_connections: 1000
debug_mode: false
```

```yaml
# deploy.yml
---
- name: Deploy Application
  hosts: "{{ target_env | default('staging') }}"
  become: true
  serial: "{{ deploy_serial | default(1) }}"

  pre_tasks:
    - name: Assert required variables
      assert:
        that:
          - app_version is defined
          - env in ['staging', 'production']
        fail_msg: "Required variables not set"

    - name: Create deployment record
      uri:
        url: "{{ deployment_api }}/start"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
          version: "{{ app_version }}"
          deployer: "{{ lookup('env', 'USER') }}"
      delegate_to: localhost

  tasks:
    - name: Pull latest application code
      git:
        repo: "{{ app_repo }}"
        dest: "{{ app_dir }}"
        version: "{{ app_version }}"
      register: git_result

    - name: Install Python dependencies
      pip:
        requirements: "{{ app_dir }}/requirements.txt"
        virtualenv: "{{ app_dir }}/venv"
        state: present

    - name: Run database migrations
      command: "{{ app_dir }}/venv/bin/python manage.py migrate"
      args:
        chdir: "{{ app_dir }}"
      run_once: true
      when: git_result.changed

    - name: Collect static files
      command: "{{ app_dir }}/venv/bin/python manage.py collectstatic --noinput"
      args:
        chdir: "{{ app_dir }}"

    - name: Deploy configuration
      template:
        src: "templates/app.conf.{{ env }}.j2"
        dest: "{{ app_dir }}/config/settings.py"
      notify: Restart Application

    - name: Restart application
      service:
        name: "{{ app_service }}"
        state: restarted

    - name: Wait for application to be ready
      wait_for:
        host: localhost
        port: "{{ app_port }}"
        timeout: 60

    - name: Run smoke tests
      uri:
        url: "http://localhost:{{ app_port }}/health"
        status_code: 200
      retries: 5
      delay: 5

  post_tasks:
    - name: Update deployment record
      uri:
        url: "{{ deployment_api }}/complete"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
          version: "{{ app_version }}"
          status: success
      delegate_to: localhost

  handlers:
    - name: Restart Application
      service:
        name: "{{ app_service }}"
        state: restarted
```

### Scenario 3: Server Hardening

```yaml
# playbooks/hardening.yml
---
- name: Security Hardening
  hosts: all
  become: true

  tasks:
    - name: Update all packages
      package:
        name: "*"
        state: latest

    - name: Disable unused services
      service:
        name: "{{ item }}"
        state: stopped
        enabled: no
      loop:
        - telnet
        - rsh
        - rlogin
      ignore_errors: yes

    - name: Configure SSH hardening
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
        state: present
      loop:
        - { regexp: '^PermitRootLogin', line: 'PermitRootLogin no' }
        - { regexp: '^PasswordAuthentication', line: 'PasswordAuthentication no' }
        - { regexp: '^X11Forwarding', line: 'X11Forwarding no' }
        - { regexp: '^MaxAuthTries', line: 'MaxAuthTries 4' }
        - { regexp: '^ClientAliveInterval', line: 'ClientAliveInterval 300' }
        - { regexp: '^ClientAliveCountMax', line: 'ClientAliveCountMax 2' }
      notify: Restart SSH

    - name: Configure password policy
      lineinfile:
        path: /etc/security/pwquality.conf
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
      loop:
        - { regexp: '^minlen', line: 'minlen = 14' }
        - { regexp: '^minclass', line: 'minclass = 4' }
        - { regexp: '^maxrepeat', line: 'maxrepeat = 3' }

    - name: Set file permissions on sensitive files
      file:
        path: "{{ item.path }}"
        mode: "{{ item.mode }}"
        owner: root
        group: root
      loop:
        - { path: /etc/passwd,  mode: '0644' }
        - { path: /etc/shadow,  mode: '0000' }
        - { path: /etc/group,   mode: '0644' }
        - { path: /etc/gshadow, mode: '0000' }
        - { path: /etc/sudoers, mode: '0440' }

    - name: Enable automatic security updates
      apt:
        name: unattended-upgrades
        state: present

    - name: Configure auditd rules
      blockinfile:
        path: /etc/audit/audit.rules
        block: |
          -w /etc/passwd -p wa -k identity
          -w /etc/shadow -p wa -k identity
          -w /etc/sudoers -p wa -k sudoers
          -w /var/log/auth.log -p wa -k auth_log
        marker: "# {mark} ANSIBLE MANAGED"
      notify: Restart auditd

  handlers:
    - name: Restart SSH
      service:
        name: sshd
        state: restarted

    - name: Restart auditd
      service:
        name: auditd
        state: restarted
```

### Scenario 4: Docker Container Deployment

```yaml
# playbooks/docker_deploy.yml
---
- name: Deploy Docker Containers
  hosts: appservers
  become: true
  vars:
    docker_image: "myorg/myapp"
    app_version: "{{ version | default('latest') }}"
    app_port: 8080
    container_name: myapp

  tasks:
    - name: Install Docker dependencies
      apt:
        name:
          - apt-transport-https
          - ca-certificates
          - curl
          - gnupg
        state: present
        update_cache: yes

    - name: Add Docker GPG key
      apt_key:
        url: https://download.docker.com/linux/ubuntu/gpg
        state: present

    - name: Add Docker repository
      apt_repository:
        repo: "deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present

    - name: Install Docker CE
      apt:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
          - docker-compose-plugin
        state: present

    - name: Start Docker service
      service:
        name: docker
        state: started
        enabled: yes

    - name: Pull Docker image
      community.docker.docker_image:
        name: "{{ docker_image }}:{{ app_version }}"
        source: pull

    - name: Stop existing container
      community.docker.docker_container:
        name: "{{ container_name }}"
        state: stopped
      ignore_errors: yes

    - name: Deploy new container
      community.docker.docker_container:
        name: "{{ container_name }}"
        image: "{{ docker_image }}:{{ app_version }}"
        state: started
        restart_policy: always
        ports:
          - "{{ app_port }}:{{ app_port }}"
        env:
          DATABASE_URL: "postgresql://{{ db_user }}:{{ db_password }}@{{ db_host }}/{{ db_name }}"
          APP_ENV: "{{ env }}"
          SECRET_KEY: "{{ vault_app_secret_key }}"
        volumes:
          - "/opt/app/logs:/app/logs"
          - "/opt/app/media:/app/media"
        networks:
          - name: app_network

    - name: Wait for container to be healthy
      community.docker.docker_container_info:
        name: "{{ container_name }}"
      register: container_info
      until: container_info.container.State.Health.Status == 'healthy'
      retries: 12
      delay: 10
```

### Scenario 5: Kubernetes Manifest Deployment

```yaml
# playbooks/k8s_deploy.yml
---
- name: Deploy to Kubernetes
  hosts: localhost
  gather_facts: no
  vars:
    namespace: production
    app_name: myapp
    image_tag: "{{ version | default('latest') }}"
    replicas: 3

  tasks:
    - name: Create namespace
      kubernetes.core.k8s:
        name: "{{ namespace }}"
        api_version: v1
        kind: Namespace
        state: present

    - name: Create ConfigMap
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: ConfigMap
          metadata:
            name: "{{ app_name }}-config"
            namespace: "{{ namespace }}"
          data:
            APP_ENV: production
            LOG_LEVEL: info

    - name: Deploy application
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: "{{ app_name }}"
            namespace: "{{ namespace }}"
          spec:
            replicas: "{{ replicas }}"
            selector:
              matchLabels:
                app: "{{ app_name }}"
            template:
              metadata:
                labels:
                  app: "{{ app_name }}"
              spec:
                containers:
                  - name: "{{ app_name }}"
                    image: "myorg/{{ app_name }}:{{ image_tag }}"
                    ports:
                      - containerPort: 8080
                    envFrom:
                      - configMapRef:
                          name: "{{ app_name }}-config"
                    resources:
                      requests:
                        memory: "256Mi"
                        cpu: "100m"
                      limits:
                        memory: "512Mi"
                        cpu: "500m"
                    livenessProbe:
                      httpGet:
                        path: /health
                        port: 8080
                      initialDelaySeconds: 30
                      periodSeconds: 10

    - name: Wait for rollout
      kubernetes.core.k8s_rollout_status:
        name: "{{ app_name }}"
        namespace: "{{ namespace }}"
        kind: Deployment
        timeout: 300
```

### Scenario 6: Scheduled Maintenance Window

```yaml
# playbooks/maintenance.yml
---
- name: Perform Maintenance Tasks
  hosts: all
  become: true
  serial: 5
  max_fail_percentage: 0

  pre_tasks:
    - name: Check maintenance window
      assert:
        that:
          - ansible_date_time.weekday in ['Saturday', 'Sunday']
        fail_msg: "Maintenance only allowed on weekends"

    - name: Notify monitoring system
      uri:
        url: "{{ monitoring_api }}/maintenance/start"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
          reason: "Scheduled maintenance"
      delegate_to: localhost

  tasks:
    - name: Clean old log files
      find:
        paths: /var/log
        age: "30d"
        patterns: "*.log.gz"
        recurse: yes
      register: old_logs

    - name: Remove old logs
      file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ old_logs.files }}"

    - name: Update system packages
      apt:
        upgrade: dist
        update_cache: yes

    - name: Reboot if required
      reboot:
        reboot_timeout: 300
      when: ansible_os_family == "Debian"

    - name: Wait for server to come back
      wait_for_connection:
        delay: 30
        timeout: 300

  post_tasks:
    - name: Remove from maintenance
      uri:
        url: "{{ monitoring_api }}/maintenance/end"
        method: POST
        body_format: json
        body:
          host: "{{ inventory_hostname }}"
      delegate_to: localhost
```

---

## 24. Questions and Answers

### Beginner Level Q&A

**Q1: What is Ansible and why is it used?**
> Ansible is an open-source automation tool used for configuration management, application deployment, and IT orchestration. It's used because it's agentless (uses SSH), easy to learn (YAML syntax), and idempotent (safe to run multiple times).

**Q2: What is the difference between `command` and `shell` modules?**
> The `command` module executes commands directly without invoking a shell — no pipes (`|`), redirects (`>`), or shell variables work. The `shell` module runs commands through `/bin/sh`, supporting all shell features. Prefer `command` for simple commands (more secure), use `shell` only when you need shell features.

**Q3: What is idempotency in Ansible?**
> Idempotency means running a playbook multiple times produces the same result — no unintended side effects on repeated runs. For example, `apt: name=nginx state=present` installs nginx if not installed, but does nothing if it's already installed.

**Q4: What is the difference between `import_tasks` and `include_tasks`?**
> `import_tasks` is **static** — processed at playbook parse time. Tags and conditions apply to all imported tasks, but loops aren't supported on the `import_tasks` directive itself. `include_tasks` is **dynamic** — processed at runtime. Supports loops and conditions on the include itself, but tags only apply to the include directive, not inner tasks.

**Q5: What is the Ansible inventory?**
> The inventory is a file (or script) that defines the managed hosts — which servers Ansible connects to, how they're grouped, and what variables apply to them. Supports INI, YAML, and dynamic inventory formats.

**Q6: How do you run a specific task in a playbook?**
> Use tags: add `tags:` to the task, then run with `ansible-playbook site.yml --tags "tagname"`. Or use `--start-at-task "Task name"` to start from a specific task.

**Q7: What does `become: true` do?**
> It enables privilege escalation — the task runs as a different user (typically root using sudo). Equivalent to running `sudo` on the remote machine.

**Q8: How do you pass variables to a playbook from the command line?**
> Use `-e` or `--extra-vars`: `ansible-playbook site.yml -e "version=1.2 env=prod"` or pass a YAML/JSON file: `ansible-playbook site.yml -e "@vars.yml"`. Extra vars have the **highest** precedence.

---

### Intermediate Level Q&A

**Q9: What is the difference between `vars`, `defaults`, and `set_fact`?**
> - `defaults/main.yml` in a role: **lowest** priority — easily overridden. Use for default values.
> - `vars/main.yml` in a role: **higher** priority — not easily overridden. Use for required values.
> - `set_fact`: Creates a host-level variable at runtime with the same priority as registered variables.

**Q10: Explain Ansible Vault and when to use it.**
> Ansible Vault encrypts sensitive data (passwords, API keys, certificates) using AES-256. Use it for any variable containing secrets — never commit plaintext passwords to version control. You can encrypt entire files or individual strings with `!vault` inline.

**Q11: What is the purpose of `handlers` and when do they run?**
> Handlers are tasks triggered by `notify` — they run after all tasks in a play complete (not immediately when notified). They run only once regardless of how many tasks notify them. Use for restart/reload actions that should only happen after all changes are applied. Use `meta: flush_handlers` to run them immediately.

**Q12: How does `serial` work in Ansible?**
> `serial` controls how many hosts are processed at a time in a play — enables rolling deployments. `serial: 2` processes 2 hosts at a time. `serial: "30%"` processes 30% of hosts per batch. If a batch fails (per `max_fail_percentage`), the play stops before processing the next batch.

**Q13: What is the variable precedence order in Ansible?**
> Highest to lowest:
> 1. Extra vars (`-e`)  2. Task vars  3. Block vars  4. Role/include vars  5. `set_fact`  6. Play `vars_files`  7. Play `vars`  8. Host facts  9. `host_vars/`  10. `group_vars/`  11. Inventory vars  12. Role defaults

**Q14: What is the difference between `when` using `and` vs a list?**
> Both require all conditions to be true (AND logic):
> ```yaml
> when:
>   - condition1          # List syntax — all must be true (AND)
>   - condition2
>
> when: condition1 and condition2  # Same result
>
> when: condition1 or condition2   # Only OR syntax works for OR
> ```

**Q15: How do you access variables from another host in a playbook?**
> Use the `hostvars` magic variable: `{{ hostvars['web01']['ansible_default_ipv4']['address'] }}`. This works as long as facts have been gathered for that host (either earlier in the play or cached).

**Q16: What is Jinja2 and how is it used in Ansible?**
> Jinja2 is the templating engine Ansible uses for variable substitution, conditionals, loops, and filters in playbooks and templates. `{{ variable }}` for output, `{% if/for %}` for logic, `{# comment #}` for comments. Filters like `| upper`, `| default('val')`, `| join(',')` transform values.

---

### Advanced Level Q&A

**Q17: How do you implement zero-downtime deployments with Ansible?**
> Use `serial: 1` (one host at a time), combined with `pre_tasks` to remove the host from the load balancer before updating, and `post_tasks` to verify health and re-add to load balancer. Use `wait_for` to confirm the app is up before moving to the next host.

**Q18: What is the difference between `import_role` and `include_role`?**
> `import_role` is static (pre-processed) — all tasks are visible at parse time, tags apply to all tasks, cannot be used in loops. `include_role` is dynamic (runtime) — supports loops and conditional includes, tags only apply to the include statement itself, uses `public: yes` to expose role variables to parent scope.

**Q19: How do you handle secrets in Ansible at scale?**
> Options:
> 1. **Ansible Vault** with multiple vault IDs for different environments
> 2. **HashiCorp Vault** using the `community.hashi_vault` collection's lookup plugin
> 3. **AWS Secrets Manager** / **Azure Key Vault** via cloud collection lookups
> 4. **CyberArk / Conjur** integration
> Best practice: Use a secrets management system, never store secrets in version control, use `no_log: true` for tasks handling secrets.

**Q20: How do you create a custom Ansible module?**
```python
#!/usr/bin/python3
# library/my_module.py

from ansible.module_utils.basic import AnsibleModule

def run_module():
    module_args = dict(
        name=dict(type='str', required=True),
        state=dict(type='str', default='present', choices=['present', 'absent']),
    )

    module = AnsibleModule(
        argument_spec=module_args,
        supports_check_mode=True
    )

    name = module.params['name']
    state = module.params['state']
    changed = False
    result = {}

    # Your logic here
    if state == 'present':
        # Do something to create/ensure resource
        changed = True
        result['msg'] = f"Resource {name} created"
    elif state == 'absent':
        changed = True
        result['msg'] = f"Resource {name} removed"

    if module.check_mode:
        module.exit_json(changed=changed, **result)

    module.exit_json(changed=changed, **result)

def main():
    run_module()

if __name__ == '__main__':
    main()
```

**Q21: What is Ansible's strategy plugin and when would you use `free`?**
> The default `linear` strategy waits for all hosts to complete each task before proceeding. The `free` strategy lets each host proceed through tasks as fast as it can, independently of other hosts. Use `free` when tasks are independent and you want maximum throughput; use `linear` (default) when task ordering matters across hosts.

**Q22: How do you debug Ansible performance issues?**
> 1. Enable `profile_tasks` callback: `callback_whitelist = profile_tasks`
> 2. Enable fact caching to avoid re-gathering facts
> 3. Increase `forks` in `ansible.cfg`
> 4. Enable SSH pipelining: `pipelining = True`
> 5. Use `gather_subset` to limit which facts are collected
> 6. Use `async` for long-running tasks that can run in parallel
> 7. Use `--limit` to target only affected hosts
> 8. Profile with `-vvvv` to find slow SSH connections

**Q23: What is the `delegate_to` directive and when is it useful?**
> `delegate_to` runs a task on a different host than the one being managed. Common uses:
> - Remove a server from load balancer before updating it (`delegate_to: lb01`)
> - Run API calls from the control node (`delegate_to: localhost`)
> - Update a central database from each host
> - Fetch information from one host to use on another

**Q24: How do you test Ansible roles?**
> Using **Molecule** — a testing framework for Ansible roles:
> ```bash
> pip install molecule[docker]
> molecule init scenario --driver-name docker
> # Edit molecule/default/converge.yml and verify.yml
> molecule test    # Full test lifecycle
> molecule converge  # Just run the role
> molecule verify   # Run tests
> molecule destroy  # Clean up
> ```
> Test scenarios include syntax checks, idempotency tests, and custom assertions with `assert` tasks.

**Q25: What is Ansible AWX/Automation Controller and its advantages?**
> AWX (open-source) / Ansible Automation Platform Controller (Red Hat) adds:
> - Web UI for running playbooks without CLI
> - RBAC (Role-Based Access Control) — control who can run which playbooks
> - Scheduled jobs (cron-like scheduling)
> - Workflow templates (chain playbooks)
> - Credential management (vault secrets, SSH keys, cloud creds)
> - Real-time job streaming output
> - REST API for integration with CI/CD pipelines
> - Audit logging of all automation activities

**Q26: How do you manage multiple Ansible environments (dev/staging/prod)?**
> Use separate inventory directories per environment:
> ```
> inventory/
>   dev/hosts
>   staging/hosts
>   production/hosts
> ```
> Each with their own `group_vars/all/main.yml` containing environment-specific values. Run with: `ansible-playbook site.yml -i inventory/production`
> Use Vault with different passwords per environment via `--vault-id prod@vault_pass_prod`.

**Q27: What is `no_log` and when must you use it?**
> `no_log: true` suppresses task output in logs and console — critical when tasks handle sensitive data (passwords, API keys, private keys). Always use `no_log: true` on tasks that:
> - Set or use passwords
> - Work with API tokens or private keys
> - Display sensitive configuration
> Note: `no_log` applies to the task output, not the playbook verbosity flag.

**Q28: How do you use Ansible with CI/CD pipelines?**
> Example with GitHub Actions/Jenkins:
> 1. Store vault password as CI/CD secret
> 2. Install Ansible in CI pipeline
> 3. Run `ansible-playbook` with `--vault-password-file` pointing to secret
> 4. Use `--limit` to target specific environment
> 5. Parse output with callback plugins (JSON output)
> 6. Check exit code — non-zero means failure
> Example:
> ```yaml
> - name: Deploy with Ansible
>   run: |
>     echo "${{ secrets.VAULT_PASS }}" > vault_pass
>     ansible-playbook -i inventory/prod deploy.yml \
>       --vault-password-file vault_pass \
>       -e "version=${{ github.ref_name }}"
>     rm vault_pass
> ```

**Q29: Explain Ansible Collections vs Roles.**
> **Roles** are reusable units for a specific component (e.g., nginx role) — containing tasks, templates, handlers, variables.
> **Collections** are distributable packages that bundle multiple roles, modules, plugins, and playbooks. Collections namespace content (e.g., `community.general.json_query`), are versioned, and installed via Galaxy. Use roles for project-specific reuse; use collections for cross-project or community-shared content.

**Q30: What is `gather_facts: smart` and when do you use fact caching?**
> `gathering = smart` (in ansible.cfg) only gathers facts if they haven't been gathered in the current playbook run — prevents duplicate fact collection. Fact caching stores facts in a backend (JSON files, Redis, Memcached) between playbook runs. Use with `fact_caching_timeout` to set how long facts are considered fresh. Dramatically speeds up large playbook runs targeting the same hosts multiple times.

---

## Quick Reference Cheat Sheet

```bash
# ─── Installation ───────────────────────────────────────
pip3 install ansible
ansible --version

# ─── Ad-Hoc ─────────────────────────────────────────────
ansible all -m ping
ansible webservers -m setup
ansible all -m command -a "uptime" -b
ansible webservers -m apt -a "name=nginx state=present" -b

# ─── Playbooks ──────────────────────────────────────────
ansible-playbook site.yml
ansible-playbook site.yml -i inventory/prod
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit web01
ansible-playbook site.yml --tags install
ansible-playbook site.yml -e "version=2.0"
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --list-tags
ansible-playbook site.yml -vvvv

# ─── Vault ──────────────────────────────────────────────
ansible-vault create secrets.yml
ansible-vault encrypt secrets.yml
ansible-vault decrypt secrets.yml
ansible-vault edit secrets.yml
ansible-vault view secrets.yml
ansible-vault encrypt_string 'mypass' --name 'db_password'
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass

# ─── Inventory ──────────────────────────────────────────
ansible-inventory --list
ansible-inventory --graph
ansible-inventory -i aws_ec2.yml --list

# ─── Galaxy ─────────────────────────────────────────────
ansible-galaxy role init roles/myrole
ansible-galaxy role install geerlingguy.nginx
ansible-galaxy collection install community.general
ansible-galaxy install -r requirements.yml

# ─── Lint & Test ────────────────────────────────────────
ansible-lint site.yml
molecule test
molecule converge
molecule verify
```

---

*These notes cover Ansible from beginner fundamentals to advanced production patterns. For the latest module documentation, visit [docs.ansible.com](https://docs.ansible.com). For community roles and collections, visit [galaxy.ansible.com](https://galaxy.ansible.com).*
