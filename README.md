# Ansible
A comprehensive guide to learning Ansible
# Comprehensive Ansible Learning Guide

## Table of Contents
- [What is Ansible?](#what-is-ansible)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Core Concepts](#core-concepts)
- [Getting Started](#getting-started)
- [Inventory Management](#inventory-management)
- [Playbooks](#playbooks)
- [Variables](#variables)
- [Templates](#templates)
- [Roles](#roles)
- [Modules](#modules)
- [Advanced Topics](#advanced-topics)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Learning Resources](#learning-resources)
- [Practice Projects](#practice-projects)

## What is Ansible?

Ansible is an open-source automation tool that simplifies configuration management, application deployment, task automation, and orchestration. It uses a simple, human-readable language (YAML) and operates agentlessly over SSH.

### Key Benefits
- **Agentless**: No need to install software on managed nodes
- **Simple**: Uses YAML syntax that's easy to read and write
- **Powerful**: Can manage complex deployments and configurations
- **Idempotent**: Ensures desired state without unintended changes

## Prerequisites

### Required Knowledge
- Basic Linux/Unix command line skills
- Understanding of SSH and networking concepts
- Basic YAML syntax knowledge
- Text editor proficiency (vim, nano, VS Code, etc.)

### System Requirements
- Control node: Linux/macOS/WSL (Python 2.7 or 3.5+)
- Managed nodes: Any system with SSH and Python

## Installation

### Using pip (Recommended)
```bash
# Install Ansible
pip install ansible

# Verify installation
ansible --version
```

### Using package managers
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install ansible

# CentOS/RHEL
sudo yum install ansible
# or
sudo dnf install ansible

# macOS
brew install ansible
```

## Core Concepts

### 1. Control Node
The machine where Ansible is installed and from which you run commands.

### 2. Managed Nodes
The target machines that Ansible manages (also called hosts).

### 3. Inventory
A list of managed nodes, organized in groups.

### 4. Modules
Units of code that Ansible executes on managed nodes.

### 5. Tasks
Units of action in Ansible that call modules.

### 6. Playbooks
Ordered lists of tasks saved in YAML files.

### 7. Roles
A way to organize playbooks and other files to facilitate sharing and reuse.

## Getting Started

### 1. Set up SSH Key Authentication
```bash
# Generate SSH key
ssh-keygen -t rsa -b 4096

# Copy public key to managed nodes
ssh-copy-id user@managed-node-ip
```

### 2. Create Your First Inventory File
```ini
# inventory.ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### 3. Test Connectivity
```bash
# Ping all hosts
ansible all -i inventory.ini -m ping

# Run a command on all hosts
ansible all -i inventory.ini -m command -a "uptime"
```

## Inventory Management

### Static Inventory (INI Format)
```ini
# hosts.ini
[webservers]
web[1:3].example.com

[databases]
db1.example.com
db2.example.com

[production:children]
webservers
databases

[production:vars]
env=production
```

### Static Inventory (YAML Format)
```yaml
# hosts.yml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
        web2.example.com:
      vars:
        http_port: 80
    databases:
      hosts:
        db1.example.com:
        db2.example.com:
      vars:
        mysql_port: 3306
```

### Dynamic Inventory
```python
#!/usr/bin/env python3
# dynamic_inventory.py
import json

inventory = {
    "webservers": {
        "hosts": ["web1.example.com", "web2.example.com"],
        "vars": {"http_port": 80}
    },
    "_meta": {
        "hostvars": {
            "web1.example.com": {"ansible_host": "192.168.1.10"},
            "web2.example.com": {"ansible_host": "192.168.1.11"}
        }
    }
}

print(json.dumps(inventory, indent=2))
```

## Playbooks

### Basic Playbook Structure
```yaml
# site.yml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  vars:
    http_port: 80
    
  tasks:
    - name: Install Apache
      package:
        name: apache2
        state: present
    
    - name: Start Apache service
      service:
        name: apache2
        state: started
        enabled: yes
    
    - name: Create index.html
      copy:
        content: "<h1>Hello from Ansible</h1>"
        dest: /var/www/html/index.html
```

### Running Playbooks
```bash
# Run a playbook
ansible-playbook -i inventory.ini site.yml

# Run with specific tags
ansible-playbook -i inventory.ini site.yml --tags "install"

# Dry run (check mode)
ansible-playbook -i inventory.ini site.yml --check

# Verbose output
ansible-playbook -i inventory.ini site.yml -v
```

### Playbook with Multiple Plays
```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  tasks:
    - name: Install web server
      package:
        name: nginx
        state: present

- name: Configure databases
  hosts: databases
  become: yes
  tasks:
    - name: Install MySQL
      package:
        name: mysql-server
        state: present
```

## Variables

### Variable Precedence (highest to lowest)
1. Command line values
2. Role defaults
3. Inventory file variables
4. Inventory group_vars
5. Inventory host_vars
6. Playbook group_vars
7. Playbook host_vars
8. Host facts
9. Play vars
10. Play vars_files
11. Role vars
12. Block vars
13. Task vars

### Defining Variables
```yaml
# In playbooks
---
- name: Example playbook
  hosts: all
  vars:
    app_name: myapp
    app_version: 1.0.0
  
  vars_files:
    - vars/main.yml
    
  tasks:
    - name: Display variables
      debug:
        msg: "App: {{ app_name }} v{{ app_version }}"
```

### Group and Host Variables
```bash
# Directory structure
group_vars/
  all.yml
  webservers.yml
  databases.yml
host_vars/
  web1.example.com.yml
  db1.example.com.yml
```

```yaml
# group_vars/all.yml
common_packages:
  - vim
  - curl
  - wget

# group_vars/webservers.yml
web_packages:
  - nginx
  - php-fpm

# host_vars/web1.example.com.yml
server_id: 1
```

### Variable Types
```yaml
# String
message: "Hello World"

# Number
port: 80

# Boolean
debug_mode: true

# List
packages:
  - nginx
  - mysql-server
  - php

# Dictionary
database:
  name: mydb
  user: dbuser
  password: secretpass
```

## Templates

### Jinja2 Templates
```html
<!-- templates/index.html.j2 -->
<!DOCTYPE html>
<html>
<head>
    <title>{{ site_title | default('My Site') }}</title>
</head>
<body>
    <h1>Welcome to {{ inventory_hostname }}</h1>
    <p>Server IP: {{ ansible_default_ipv4.address }}</p>
    
    {% if environment == 'production' %}
    <p style="color: red;">Production Environment</p>
    {% else %}
    <p style="color: blue;">Development Environment</p>
    {% endif %}
    
    <ul>
    {% for package in installed_packages %}
        <li>{{ package }}</li>
    {% endfor %}
    </ul>
</body>
</html>
```

### Using Templates in Playbooks
```yaml
- name: Deploy configuration file
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    backup: yes
  notify: restart nginx
```

### Configuration Template Example
```nginx
# templates/nginx.conf.j2
user {{ nginx_user }};
worker_processes {{ ansible_processor_cores }};

server {
    listen {{ http_port }};
    server_name {{ inventory_hostname }};
    
    location / {
        root {{ web_root }};
        index index.html;
    }
    
    {% for location in custom_locations %}
    location {{ location.path }} {
        {{ location.config }}
    }
    {% endfor %}
}
```

## Roles

### Role Directory Structure
```
roles/
  webserver/
    tasks/
      main.yml
    handlers/
      main.yml
    templates/
      nginx.conf.j2
    files/
      index.html
    vars/
      main.yml
    defaults/
      main.yml
    meta/
      main.yml
```

### Creating a Role
```bash
# Create role structure
ansible-galaxy init webserver
```

### Role Tasks
```yaml
# roles/webserver/tasks/main.yml
---
- name: Install web server packages
  package:
    name: "{{ item }}"
    state: present
  loop: "{{ webserver_packages }}"

- name: Configure web server
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: restart nginx

- name: Start and enable service
  service:
    name: "{{ webserver_service }}"
    state: started
    enabled: yes
```

### Role Handlers
```yaml
# roles/webserver/handlers/main.yml
---
- name: restart nginx
  service:
    name: nginx
    state: restarted
```

### Role Variables
```yaml
# roles/webserver/defaults/main.yml
---
webserver_packages:
  - nginx
webserver_service: nginx
http_port: 80

# roles/webserver/vars/main.yml
---
config_path: /etc/nginx/nginx.conf
```

### Using Roles in Playbooks
```yaml
---
- name: Configure web servers
  hosts: webservers
  roles:
    - webserver
    - { role: database, db_name: myapp }
```

## Modules

### File Modules
```yaml
# Copy files
- name: Copy configuration file
  copy:
    src: files/app.conf
    dest: /etc/app/app.conf
    owner: root
    group: root
    mode: '0644'

# Create directories
- name: Create application directory
  file:
    path: /opt/myapp
    state: directory
    owner: appuser
    group: appgroup
    mode: '0755'

# Download files
- name: Download application
  get_url:
    url: https://example.com/app.tar.gz
    dest: /tmp/app.tar.gz
```

### Package Management
```yaml
# Install packages
- name: Install packages
  package:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - mysql-server

# YUM specific
- name: Install via YUM
  yum:
    name: httpd
    state: latest

# APT specific
- name: Install via APT
  apt:
    name: apache2
    update_cache: yes
```

### Service Management
```yaml
# Manage services
- name: Start and enable service
  service:
    name: nginx
    state: started
    enabled: yes

# Systemd specific
- name: Reload systemd and restart service
  systemd:
    name: myapp
    state: restarted
    daemon_reload: yes
```

### Command Modules
```yaml
# Run commands
- name: Check disk space
  command: df -h
  register: disk_usage

- name: Run shell command
  shell: echo "{{ disk_usage.stdout }}" > /tmp/disk_info.txt

# Script execution
- name: Run custom script
  script: scripts/setup.sh
```

## Advanced Topics

### Conditionals
```yaml
# When conditions
- name: Install Apache on Ubuntu
  apt:
    name: apache2
    state: present
  when: ansible_os_family == "Debian"

- name: Install Apache on CentOS
  yum:
    name: httpd
    state: present
  when: ansible_os_family == "RedHat"

# Multiple conditions
- name: Complex condition
  debug:
    msg: "This is a production web server"
  when: 
    - environment == "production"
    - inventory_hostname in groups['webservers']
```

### Loops
```yaml
# Simple loop
- name: Create users
  user:
    name: "{{ item }}"
    state: present
  loop:
    - alice
    - bob
    - charlie

# Loop with dictionaries
- name: Create users with details
  user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: alice, shell: /bin/bash, groups: sudo }
    - { name: bob, shell: /bin/zsh, groups: users }

# Loop with conditions
- name: Install packages conditionally
  package:
    name: "{{ item }}"
    state: present
  loop: "{{ packages }}"
  when: item not in excluded_packages
```

### Error Handling
```yaml
# Ignore errors
- name: Command that might fail
  command: /bin/false
  ignore_errors: yes

# Handle failures
- name: Attempt risky operation
  command: risky_command
  register: result
  failed_when: result.rc != 0 and "expected_error" not in result.stderr

# Rescue blocks
- block:
    - name: Risky task
      command: might_fail
  rescue:
    - name: Handle failure
      debug:
        msg: "Task failed, running recovery"
  always:
    - name: Cleanup
      file:
        path: /tmp/cleanup
        state: absent
```

### Vault (Encryption)
```bash
# Create encrypted file
ansible-vault create secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# View encrypted file
ansible-vault view secrets.yml

# Encrypt existing file
ansible-vault encrypt vars.yml

# Run playbook with vault
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file vault_pass.txt
```

## Best Practices

### Directory Structure
```
ansible-project/
├── inventories/
│   ├── production/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   └── staging/
│       ├── hosts.yml
│       └── group_vars/
├── roles/
├── playbooks/
├── group_vars/
├── host_vars/
├── files/
├── templates/
└── ansible.cfg
```

### Configuration Management
```ini
# ansible.cfg
[defaults]
inventory = inventories/production/hosts.yml
remote_user = ansible
host_key_checking = False
retry_files_enabled = False
gathering = smart
fact_caching = jsonfile
fact_caching_connection = ~/.ansible/facts_cache
fact_caching_timeout = 3600

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

### Security Best Practices
1. Use Ansible Vault for sensitive data
2. Limit privilege escalation (become)
3. Use specific module versions
4. Validate input data
5. Use SSH key authentication
6. Regularly update Ansible

### Performance Tips
1. Use `strategy: free` for independent tasks
2. Enable pipelining
3. Use `gather_facts: no` when facts aren't needed
4. Optimize loops with `loop` instead of `with_items`
5. Use async tasks for long-running operations

## Troubleshooting

### Common Issues and Solutions

#### SSH Connection Problems
```bash
# Test SSH connectivity
ssh -i ~/.ssh/id_rsa user@host

# Debug SSH issues
ansible all -m ping -vvv
```

#### Playbook Debugging
```yaml
# Debug variables
- name: Show all variables
  debug:
    var: hostvars[inventory_hostname]

# Debug task results
- name: Run command
  command: whoami
  register: result
- debug:
    var: result
```

#### Performance Issues
```bash
# Profile playbook execution
ANSIBLE_CALLBACK_PLUGINS=$(python -c "import os,ansible.plugins.callback; print(os.path.dirname(ansible.plugins.callback.__file__))") \
ansible-playbook site.yml --callbacks profile_tasks
```

### Useful Commands
```bash
# Check syntax
ansible-playbook --syntax-check site.yml

# List hosts
ansible-inventory --list

# Gather facts
ansible all -m setup

# Check task tags
ansible-playbook site.yml --list-tags
```

## Learning Resources

### Official Documentation
- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Ansible GitHub](https://github.com/ansible/ansible)

### Books
- "Ansible: Up and Running" by Lorin Hochstein
- "Ansible for DevOps" by Jeff Geerling
- "Learning Ansible 2.7" by Fabio Alessandro Locati

### Online Courses
- Red Hat Ansible Training
- Linux Academy Ansible Course
- Udemy Ansible Courses

### Community
- Ansible Subreddit: r/ansible
- Ansible Google Groups
- IRC: #ansible on Freenode

## Practice Projects

### Beginner Projects
1. **Basic Server Setup**: Automate user creation, SSH key deployment, and basic package installation
2. **Web Server Deployment**: Deploy and configure Apache/Nginx with custom content
3. **Database Installation**: Install and configure MySQL/PostgreSQL

### Intermediate Projects
1. **LAMP Stack Deployment**: Complete web application stack
2. **Load Balancer Configuration**: Set up HAProxy or Nginx load balancing
3. **Monitoring Setup**: Deploy Nagios, Zabbix, or Prometheus

### Advanced Projects
1. **Multi-tier Application Deployment**: Complex application with database, web, and caching layers
2. **CI/CD Pipeline**: Integrate Ansible with Jenkins/GitLab CI
3. **Container Orchestration**: Use Ansible to manage Docker containers
4. **Cloud Infrastructure**: Provision and configure cloud resources

### Sample Learning Schedule

#### Week 1-2: Fundamentals
- Install Ansible and set up lab environment
- Learn YAML syntax
- Create first inventory and run ad-hoc commands
- Write simple playbooks

#### Week 3-4: Intermediate Concepts
- Master variables and templates
- Learn about conditionals and loops
- Understand handlers and notifications
- Practice with different modules

#### Week 5-6: Roles and Organization
- Create and use roles
- Organize complex projects
- Learn about Galaxy and role sharing
- Practice with real-world scenarios

#### Week 7-8: Advanced Features
- Master Ansible Vault
- Learn about strategies and performance
- Practice error handling
- Integrate with other tools

Remember: The best way to learn Ansible is through hands-on practice. Set up a lab environment and work through these concepts progressively!
