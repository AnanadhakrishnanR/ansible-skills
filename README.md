# Secure Server Setup with Ansible on AWS EC2

> **Status:** project plan. These steps have not been run yet.

## Overview

One control node prepares two Ubuntu web servers to a common standard. Ansible finds the servers in AWS automatically, patches them, sets up users, manages configuration files and secrets, and applies firewall and SSH rules.

```
Windows laptop (MobaXterm)
        |  SSH
        v
Control node (Ansible) ---- asks AWS which servers exist
        |  SSH
        +---------------------+
        v                     v
     target1               target2
     users, Nginx, UFW     users, Nginx, UFW

git push -> GitHub Actions -> ansible-lint
```

## What This Project Covers

- Ad-hoc commands, playbooks and idempotency
- Roles using `tasks`, `handlers`, `templates`, `files`, `defaults`, `vars` and `meta`
- Jinja2 templates and server facts
- Dynamic inventory, Vault and conditions
- Users, permissions, SSH keys, firewall and patching
- Automatic code checks with GitHub Actions

Earlier practice: [project5](https://github.com/AnanadhakrishnanR/project5) and [project6](https://github.com/AnanadhakrishnanR/project6).

## Tech Stack

| Area | Technology |
|------|------------|
| Cloud | AWS EC2, IAM role, Security Groups |
| Automation | Ansible (roles, Vault, dynamic inventory), Jinja2 |
| Code checks | GitHub Actions, ansible-lint |
| Web server | Nginx |
| Security | UFW, OpenSSH, sudo |

## Repository Structure

```
ansible-secure/
├── ansible.cfg
├── aws_ec2.yml
├── group_vars/all/
│   ├── vars.yml
│   └── vault.yml        (encrypted)
├── site.yml
├── .github/workflows/lint.yml
├── roles/
│   ├── users/tasks/
│   ├── config/{tasks,handlers,templates,files,defaults,vars,meta}/
│   └── security/{tasks,handlers}/
├── .gitignore
└── README.md
```

---

## Commands

Demo prompts and IP addresses are used below. Replace them with your own.

### Day 1: AWS setup and dynamic inventory

In the AWS Console:

1. Use three Ubuntu 24.04 servers: one control node and two targets.
2. Give each target two tags: `Name` = `target1` or `target2`, and `Role` = `web`.
3. Create an IAM role with `AmazonEC2ReadOnlyAccess` and attach it to the control node. This lets Ansible list servers without stored access keys.
4. Allow ports 22 and 80 in the targets' Security Group.

The control node's public key must already be on both targets, as in the earlier projects.

```bash
ubuntu@ip-172-31-41-189:~$ sudo apt update                                               # refreshes the package list
ubuntu@ip-172-31-41-189:~$ sudo apt install -y ansible python3-boto3                     # Ansible and the AWS library
ubuntu@ip-172-31-41-189:~$ mkdir -p ~/ansible-secure/group_vars/all ~/ansible-secure/roles
ubuntu@ip-172-31-41-189:~$ cd ~/ansible-secure
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim aws_ec2.yml                                # tells Ansible how to find servers
```

`aws_ec2.yml` (the file name must end this way):

```yaml
---
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1            # change if your servers are elsewhere
filters:
  tag:Role: web
  instance-state-name: running
hostnames:
  - tag:Name
compose:
  ansible_host: private_ip_address
groups:
  webservers: "tags['Role'] == 'web'"
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim ansible.cfg   # project settings
```

`ansible.cfg`:

```ini
[defaults]
inventory = aws_ec2.yml
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim group_vars/all/vars.yml   # shared settings
```

`group_vars/all/vars.yml`:

```yaml
---
ansible_user: ubuntu
team_group: devops
team_users:
  - deploy
  - developer
removed_users: []
http_port: 80
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-inventory --graph                    # should list target1 and target2
ubuntu@ip-172-31-41-189:~/ansible-secure$ ssh-keyscan -H <target1-private-ip> >> ~/.ssh/known_hosts
ubuntu@ip-172-31-41-189:~/ansible-secure$ ssh-keyscan -H <target2-private-ip> >> ~/.ssh/known_hosts
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible webservers -m ping                   # expect two "pong" replies
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible webservers -a "uptime"               # ad-hoc: how long each server has run
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible webservers -a "df -h /"              # ad-hoc: disk space
```

### Day 2: Secrets with Ansible Vault

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-vault create group_vars/all/vault.yml   # asks for a password, then opens an editor
```

Type this inside (a made-up demo value):

```yaml
---
vault_db_password: "ChangeMe-Demo-123"
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ cat group_vars/all/vault.yml   # shows only encrypted text
```

### Day 3: Users, permissions and SSH keys

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ssh-keygen -t ed25519 -N "" -f ~/.ssh/deploy_key      # key for deploy
ubuntu@ip-172-31-41-189:~/ansible-secure$ ssh-keygen -t ed25519 -N "" -f ~/.ssh/developer_key   # key for developer
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-galaxy init roles/users
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/users/tasks/main.yml
```

```yaml
---
- name: Create the team group
  ansible.builtin.group:
    name: "{{ team_group }}"

- name: Create team users
  ansible.builtin.user:
    name: "{{ item }}"
    groups: "{{ team_group }}"
    append: true
    shell: /bin/bash
  loop: "{{ team_users }}"

- name: Add each user's public key
  ansible.posix.authorized_key:
    user: "{{ item }}"
    key: "{{ lookup('file', '~/.ssh/' + item + '_key.pub') }}"
  loop: "{{ team_users }}"

- name: Create a shared folder for the team
  ansible.builtin.file:
    path: /opt/appdata
    state: directory
    group: "{{ team_group }}"
    mode: '2770'

- name: Write the app secret
  ansible.builtin.copy:
    dest: /opt/appdata/app.env
    content: "DB_PASSWORD={{ vault_db_password }}\n"
    group: "{{ team_group }}"
    mode: '0640'
  no_log: true

- name: Let deploy manage Nginx only
  ansible.builtin.copy:
    dest: /etc/sudoers.d/deploy
    content: "deploy ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx, /usr/bin/systemctl restart nginx\n"
    mode: '0440'
    validate: /usr/sbin/visudo -cf %s
  when: "'deploy' in team_users"

- name: Remove users who have left
  ansible.builtin.user:
    name: "{{ item }}"
    state: absent
  loop: "{{ removed_users }}"
```

### Day 4: Patching and configuration files

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-galaxy init roles/config
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/templates/site.conf.j2
```

```nginx
server {
    listen {{ http_port }} default_server;
    server_name _;
    root {{ config_web_root }};
    index index.html;
}
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/defaults/main.yml   # value that is easy to change
```

```yaml
---
config_page_title: "Managed by Ansible"
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/vars/main.yml   # fixed value for this role
```

```yaml
---
config_web_root: /var/www/mysite
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/files/motd   # login message, copied as it is
```

```
This server is managed by Ansible. Manual changes may be overwritten.
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/templates/index.html.j2   # page filled in for each server
```

```html
<h1>{{ config_page_title }}</h1>
<p>Host: {{ inventory_hostname }}</p>
<p>Private IP: {{ ansible_facts['default_ipv4']['address'] }}</p>
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/meta/main.yml   # describes the role
```

```yaml
---
galaxy_info:
  author: Anandhakrishnan R
  description: Patches servers and configures Nginx
  license: MIT
  min_ansible_version: "2.16"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/tasks/main.yml
```

```yaml
---
- name: Upgrade installed packages
  ansible.builtin.apt:
    update_cache: true
    upgrade: safe
  when: ansible_facts['os_family'] == 'Debian'

- name: Install Nginx
  ansible.builtin.apt:
    name: nginx

- name: Create the website folder
  ansible.builtin.file:
    path: "{{ config_web_root }}"
    state: directory
    mode: '0755'

- name: Deploy the web page
  ansible.builtin.template:
    src: index.html.j2
    dest: "{{ config_web_root }}/index.html"
    mode: '0644'

- name: Copy the login message
  ansible.builtin.copy:
    src: motd
    dest: /etc/motd
    mode: '0644'

- name: Deploy the Nginx site file
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/sites-available/mysite
    mode: '0644'
    backup: true
  notify: nginx changed

- name: Enable the new site
  ansible.builtin.file:
    src: /etc/nginx/sites-available/mysite
    dest: /etc/nginx/sites-enabled/mysite
    state: link
  notify: nginx changed

- name: Disable the default site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: nginx changed

- name: Start and enable Nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/config/handlers/main.yml
```

```yaml
---
- name: Test Nginx settings
  ansible.builtin.command: nginx -t
  changed_when: false
  listen: nginx changed

- name: Reload Nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
  listen: nginx changed
```

### Day 5: Firewall and SSH security

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-galaxy init roles/security
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/security/tasks/main.yml
```

```yaml
---
- name: Install UFW
  ansible.builtin.apt:
    name: ufw

- name: Allow SSH and web traffic
  community.general.ufw:
    rule: allow
    port: "{{ item }}"
    proto: tcp
  loop:
    - "22"
    - "{{ http_port }}"

- name: Block other incoming traffic and turn the firewall on
  community.general.ufw:
    state: enabled
    default: deny
    direction: incoming

- name: Tighten SSH settings
  ansible.builtin.copy:
    dest: /etc/ssh/sshd_config.d/00-hardening.conf
    content: |
      PermitRootLogin no
      PasswordAuthentication no
    mode: '0644'
    validate: /usr/sbin/sshd -t -f %s
  notify: Reload SSH
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim roles/security/handlers/main.yml
```

```yaml
---
- name: Reload SSH
  ansible.builtin.service:
    name: ssh
    state: reloaded
```

### Day 6: Run and check

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim site.yml
```

```yaml
---
- name: Set up secure web servers
  hosts: webservers
  become: true
  roles:
    - users
    - config
    - security
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-playbook site.yml --syntax-check --ask-vault-pass   # finds typing mistakes
ubuntu@ip-172-31-41-189:~/ansible-secure$ time ansible-playbook site.yml --ask-vault-pass             # first run, timed
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-playbook site.yml --ask-vault-pass                  # second run; expect changed=0
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible-playbook site.yml --check --diff --ask-vault-pass   # previews changes only

# Checks
ubuntu@ip-172-31-41-189:~/ansible-secure$ ssh -i ~/.ssh/deploy_key deploy@<target1-private-ip> "id && sudo -l"
ubuntu@ip-172-31-41-189:~/ansible-secure$ ansible webservers -b -a "ufw status verbose" --ask-vault-pass
ubuntu@ip-172-31-41-189:~/ansible-secure$ curl http://<target1-private-ip>
```

### Day 7: Code checks and GitHub

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ rm -rf roles/*/tests roles/users/meta roles/security/meta   # removes unused sample files
ubuntu@ip-172-31-41-189:~/ansible-secure$ mkdir -p .github/workflows
ubuntu@ip-172-31-41-189:~/ansible-secure$ vim .github/workflows/lint.yml                              # runs on every push
```

```yaml
---
name: Ansible lint
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install ansible ansible-lint
      - run: ansible-lint
```

Create an empty GitHub repository, then push:

```bash
ubuntu@ip-172-31-41-189:~/ansible-secure$ printf '%s\n' '*.pem' 'id_ed25519*' '*_key' '*.retry' > .gitignore   # blocks private keys
ubuntu@ip-172-31-41-189:~/ansible-secure$ git init -b main                                    # starts a Git repository
ubuntu@ip-172-31-41-189:~/ansible-secure$ git config user.name "AnanadhakrishnanR"            # name on the commit
ubuntu@ip-172-31-41-189:~/ansible-secure$ git config user.email "your-github-email@example.com"
ubuntu@ip-172-31-41-189:~/ansible-secure$ git add .                                           # selects the files
ubuntu@ip-172-31-41-189:~/ansible-secure$ git status                                          # check that no keys are listed
ubuntu@ip-172-31-41-189:~/ansible-secure$ git commit -m "Add secure server setup"             # saves a snapshot
ubuntu@ip-172-31-41-189:~/ansible-secure$ git remote add origin https://github.com/AnanadhakrishnanR/<repo-name>.git
ubuntu@ip-172-31-41-189:~/ansible-secure$ git push -u origin main                             # uploads to GitHub
```

The access token needs permission to add workflow files (the `workflow` scope on a classic token). Open the **Actions** tab to see the result.

---

## Remember

1. **Remember: keep a second SSH session to each target open on Day 6** until a new login works.
2. **Remember: never upload private keys or the Vault password.** The encrypted `vault.yml` can be uploaded.
3. **Remember: if `ansible-inventory` shows no servers,** check the region, the tags and the IAM role.
4. **Remember: patching can change things on a later run** if new updates are available.
5. **Remember: once `vault.yml` exists, add `--ask-vault-pass`** to `ansible`, `ansible-playbook` and `ansible-inventory` commands.

## Scope

- Three EC2 instances in one VPC.
- Plain HTTP with a test page.
- The app secret is a demo value; no application uses it.
