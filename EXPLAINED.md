# Ansible Project Explained (Day 1 to Day 7)

This file explains the commands, files and keywords used in the project, in simple English.

IP addresses and server names here are from our practice run. Yours may be different.

## The Big Picture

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
```

You write instructions **once** on the control node. Ansible carries them out on both targets.

## Basic Words

| Word | Meaning |
|------|---------|
| Server | A computer that runs all the time and does work for others |
| EC2 instance | A server rented from AWS |
| Control node | The server where Ansible is installed |
| Target | A server that Ansible changes |
| SSH | A safe, locked way to log in to another computer |
| SSH key | Two matching files. The **private** key stays with you. The **public** key (`.pub`) goes on the server |
| Ansible | A tool that sets up many servers from written instructions |
| Module | A ready-made Ansible tool for one job, such as installing a package |
| Task | One step: a name plus a module |
| Play | A list of work for a group of servers |
| Playbook | A file containing one or more plays |
| Role | A folder that groups the tasks and files for one purpose |
| Inventory | The list of servers Ansible can manage |
| Variable | A name that holds a value, so you can reuse it |
| Idempotent | Running it again changes nothing if everything is already correct |
| YAML (`.yml`) | A simple text format. **Spaces at the start of a line matter** |

### How to read a command

```
ubuntu@ip-172-31-12-254:~/ansible-secure$ ls
```

| Part | Meaning |
|------|---------|
| `ubuntu` | The user you are logged in as |
| `ip-172-31-12-254` | The server you are on |
| `~/ansible-secure` | The folder you are in. `~` means your home folder |
| `$` | Type your command after this |
| `ls` | The command (here: list files) |

### Signs used in commands

| Sign | Meaning |
|------|---------|
| `-x` or `--word` | An option that changes how a command works |
| `#` | A comment. The computer ignores it |
| `<something>` | Replace it, including the `<` and `>` |
| `*` | Matches any text |
| `>` | Write into a file, replacing what was there |
| `>>` | Add to the end of a file |
| `&&` | Run the next command only if the first one worked |

### Using vim (a text editor)

| Type | What it does |
|------|--------------|
| `vim file` | Opens the file |
| `:%d` then Enter | Deletes all lines |
| `:set paste` then Enter | Stops vim from changing the spacing of pasted text |
| `i` | Starts typing (insert mode) |
| `Esc` | Stops typing |
| `:wq` then Enter | Saves and quits |
| `:q!` then Enter | Quits without saving |

### Writing a file with `cat`

```bash
cat > site.yml <<'EOF'
(text of the file)
EOF
```

`cat > site.yml` writes into `site.yml`. `<<'EOF'` means "take every line until you see `EOF`, exactly as written".

---

## Day 1: AWS Setup and Dynamic Inventory

### Steps in the AWS Console

| Step | Why |
|------|-----|
| Create 3 servers: `control`, `target1`, `target2` | One gives orders, two receive them |
| Region `ap-south-1` | The AWS location in Mumbai |
| Tag targets `Name` = `target1` / `target2` | Ansible uses this as the server's name |
| Tag targets `Role` = `web` | Ansible uses this to choose the servers |
| Create IAM role with `AmazonEC2ReadOnlyAccess`, attach to `control` | Lets `control` see the server list, but not change it. No password is stored |
| Security Group: ports 22 and 80 | AWS firewall. 22 is SSH, 80 is websites |

A **tag** is a label on a server. An **IAM role** is a permission given to a server.

We used Ubuntu **26.04** (the original plan said 24.04).

### SSH key from control to targets

```bash
ssh-keygen -t ed25519                  # makes a key pair; ed25519 is the key type
cat ~/.ssh/id_ed25519.pub              # shows the public key
echo "<paste key>" >> ~/.ssh/authorized_keys    # run on each target
ssh ubuntu@172.31.15.205 hostname      # logs in, prints the server name, logs out
```

`authorized_keys` is the list of public keys allowed to log in. If SSH asks "continue connecting?", it is asking you to trust a new server.

A **public IP** is reachable from the internet. A **private IP** (`172.31...`) works inside your AWS network.

### Install Ansible

```bash
sudo apt update                        # refreshes the list of available software
sudo apt install -y ansible python3-boto3
```

| Word | Meaning |
|------|---------|
| `sudo` | Run as administrator |
| `apt` | Ubuntu's software installer |
| `-y` | Answer "yes" automatically |
| `python3-boto3` | Lets Python talk to AWS |

### Make folders

```bash
mkdir ~/ansible-secure                 # mkdir = make a folder
mkdir ~/ansible-secure/group_vars      # settings for groups of servers
mkdir ~/ansible-secure/group_vars/all  # settings for all servers
mkdir ~/ansible-secure/roles           # where roles live
cd ~/ansible-secure                    # cd = go into a folder
ls                                     # list files
```

### File: `aws_ec2.yml`

This asks AWS for the server list. It is called **dynamic inventory**. The name must end in `aws_ec2.yml`.

```yaml
---
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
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

| Keyword | Meaning |
|---------|---------|
| `---` | Start of a YAML file |
| `plugin` | Which add-on reads the list (the AWS EC2 one) |
| `regions` | Where to search |
| `-` | One item in a list |
| `filters` | Only take servers that match |
| `tag:Role: web` | Must have the tag `Role` = `web` |
| `instance-state-name: running` | Must be switched on |
| `hostnames` / `tag:Name` | Use the `Name` tag as the server name |
| `compose` | Create a variable for each server |
| `ansible_host` | The address Ansible connects to |
| `groups` / `webservers` | Put matching servers in a group called `webservers` |

### File: `ansible.cfg`

```ini
[defaults]
inventory = aws_ec2.yml
```

Project settings. `[defaults]` is the section. `inventory` says which server list to use, so you do not type it every time.

### File: `group_vars/all/vars.yml`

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

| Variable | Meaning |
|----------|---------|
| `ansible_user` | Ansible logs in as this user |
| `team_group` | Name of the team's group |
| `team_users` | Users to create |
| `removed_users` | Users to delete. `[]` means an empty list |
| `http_port` | Port for the website |

### Check the connection

```bash
ansible-inventory --graph                     # shows servers as a tree
ssh-keyscan -H 172.31.15.205 >> ~/.ssh/known_hosts
ssh-keyscan -H 172.31.3.165 >> ~/.ssh/known_hosts
ansible webservers -m ping                    # expect "pong"
ansible webservers -a "lsb_release -d"        # Ubuntu version
ansible webservers -a "uptime"                # how long the server has run
ansible webservers -a "df -h /"               # disk space
```

| Part | Meaning |
|------|---------|
| `ssh-keyscan` | Collects a server's identity key |
| `-H` | Stores the address in a scrambled form |
| `known_hosts` | List of servers you trust |
| `ansible webservers` | Act on the `webservers` group |
| `-m ping` | Use the `ping` module. It tests login and Python (it is not a network ping) |
| `-a "..."` | Run this command once. This is an **ad-hoc command** |
| `df -h /` | Disk free, in easy units, for the main disk |

An ad-hoc command often shows `CHANGED` even when it only reads information.

---

## Day 2: Secrets with Ansible Vault

A password should not be saved as plain text. **Vault** encrypts (locks) the file.

```bash
ansible-vault create group_vars/all/vault.yml   # makes a locked file
cat group_vars/all/vault.yml                    # shows only scrambled text
```

The text inside the file (a made-up demo value):

```yaml
---
vault_db_password: "ChangeMe-Demo-123"
```

`vault_db_password` is a variable holding a database password. The output starts with `$ANSIBLE_VAULT;1.1;AES256`. `AES256` is the locking method.

After this, add `--ask-vault-pass` so Ansible asks for the password and can open the file.

---

## Day 3: Users, Permissions and SSH Keys

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/deploy_key
ssh-keygen -t ed25519 -N "" -f ~/.ssh/developer_key
ansible-galaxy init roles/users
vim roles/users/tasks/main.yml
cat roles/users/tasks/main.yml
```

| Part | Meaning |
|------|---------|
| `-N ""` | No passphrase on the key (fine for practice) |
| `-f` | File name for the key |
| `ansible-galaxy init` | Creates the empty folders of a role |
| `cat` | Shows a file |

### Folders inside a role

| Folder | What it holds |
|--------|---------------|
| `tasks` | The steps to do |
| `handlers` | Steps that run only when something changed |
| `templates` | Files with blanks that get filled in |
| `files` | Files copied as they are |
| `defaults` | Values that are easy to override |
| `vars` | Values with higher priority, hard to override |
| `meta` | Information about the role |

`main.yml` is the file Ansible reads first in a folder.

### File: `roles/users/tasks/main.yml`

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

**Keywords**

| Keyword | Meaning |
|---------|---------|
| `name:` (first line of a task) | A label you can read in the output |
| `ansible.builtin.group` | Module that manages groups |
| `ansible.builtin.user` | Module that manages users |
| `ansible.posix.authorized_key` | Module that adds a public key for a user |
| `ansible.builtin.file` | Module that manages folders, links and permissions |
| `ansible.builtin.copy` | Module that writes or copies a file |
| `{{ }}` | Put the value of a variable here |
| `loop` | Repeat the task for each item in a list |
| `item` | The current item in the loop |
| `groups` + `append: true` | Add to this group, and keep the other groups |
| `shell: /bin/bash` | The command program the user gets |
| `lookup('file', ...)` | Read a file on the control node |
| `path` / `dest` | Where on the target |
| `content` | Text to write into the file |
| `\n` | New line |
| `state: directory` | It must be a folder |
| `state: absent` | It must not exist |
| `no_log: true` | Hide this task's details, so the password is not printed |
| `validate` | Check the file is correct before using it. `%s` is the file being checked |
| `when` | Run only if this is true |

**Permissions (`mode`)**

Each digit is for: owner, group, others. Read = 4, write = 2, run or enter = 1. Add them together.

| Mode | Meaning |
|------|---------|
| `2770` | Owner and group can do everything, others nothing. The `2` makes new files take the folder's group |
| `0755` | Owner does everything. Others can read and enter |
| `0644` | Owner can read and write. Others can read |
| `0640` | Owner reads and writes, group reads, others nothing |
| `0440` | Owner and group can only read |

**The sudo rule** `deploy ALL=(root) NOPASSWD: ...` means: the user `deploy`, on this server, may run only these two commands as `root` (the main administrator), without a password. `visudo` checks the rule, because a broken rule can break `sudo`.

`/usr/bin/systemctl` is the tool that controls services. **Reload** re-reads settings without stopping. **Restart** stops and starts.

---

## Day 4: Patching and Configuration Files

**Patching** means installing updates. **Nginx** is a web server program.

```bash
ansible-galaxy init roles/config
tail -n +1 roles/config/{templates/site.conf.j2,defaults/main.yml,vars/main.yml,files/motd,templates/index.html.j2,meta/main.yml}
```

`tail -n +1` shows each file from its first line, with its name above it. `{a,b}` is a short way to list many files.

Files ending `.j2` are **Jinja2 templates**: text with `{{ }}` blanks.

### File: `roles/config/templates/site.conf.j2`

```nginx
server {
    listen {{ http_port }} default_server;
    server_name _;
    root {{ config_web_root }};
    index index.html;
}
```

| Line | Meaning |
|------|---------|
| `server { }` | Settings for one website |
| `listen` | The port to wait on |
| `default_server` | Use this site if no other matches |
| `server_name _` | No particular domain name |
| `root` | Folder holding the web pages |
| `index` | The page shown first |

### File: `roles/config/defaults/main.yml`

```yaml
---
config_page_title: "Managed by Ansible"
```

The page title. Easy to change.

### File: `roles/config/vars/main.yml`

```yaml
---
config_web_root: /var/www/mysite
```

The website folder. Fixed for this role.

### File: `roles/config/files/motd`

```
This server is managed by Ansible. Manual changes may be overwritten.
```

`motd` means "message of the day". It is shown when you log in.

### File: `roles/config/templates/index.html.j2`

```html
<h1>{{ config_page_title }}</h1>
<p>Host: {{ inventory_hostname }}</p>
<p>Private IP: {{ ansible_facts['default_ipv4']['address'] }}</p>
```

| Part | Meaning |
|------|---------|
| `<h1>` | A big heading |
| `<p>` | A paragraph |
| `inventory_hostname` | The server's name in the inventory |
| `ansible_facts` | Information Ansible collects from each server |
| `['default_ipv4']['address']` | The server's main IP address |

### File: `roles/config/meta/main.yml`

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

| Keyword | Meaning |
|---------|---------|
| `galaxy_info` | Description of the role |
| `author`, `description` | Who wrote it and what it does |
| `license` | Rules for others who use it. `MIT` is very open |
| `min_ansible_version` | Oldest Ansible version it is meant for |
| `platforms` | Systems it is meant for. `noble` is Ubuntu 24.04. It is only a label |
| `dependencies` | Other roles needed first. `[]` means none |

### File: `roles/config/tasks/main.yml`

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

| Keyword | Meaning |
|---------|---------|
| `ansible.builtin.apt` | Module that installs software |
| `update_cache: true` | Same job as `apt update` |
| `upgrade: safe` | Install updates, without removing packages |
| `os_family == 'Debian'` | Only on Debian-type systems (Ubuntu is one). `==` means "is equal to" |
| `ansible.builtin.template` | Fill in the blanks, then copy |
| `src` | The source file |
| `backup: true` | Keep a copy of the old file before changing it |
| `notify` | If this task changed something, call the handler |
| `state: link` | Make a shortcut |
| `sites-available` | Sites that exist |
| `sites-enabled` | Sites that are switched on |
| `ansible.builtin.service` | Module that controls services |
| `state: started` | It must be running |
| `enabled: true` | Start it automatically when the server boots |

### File: `roles/config/handlers/main.yml`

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

| Keyword | Meaning |
|---------|---------|
| `ansible.builtin.command` | Runs a command |
| `nginx -t` | Tests the Nginx settings for mistakes |
| `changed_when: false` | A test changes nothing, so do not report a change |
| `listen` | The message this handler waits for |
| `state: reloaded` | Re-read the settings |

Handlers run near the end, once, in the order written. If the test fails, the reload does not happen on that server.

---

## Day 5: Firewall and SSH Security

A **firewall** decides which connections are allowed in. **UFW** is Ubuntu's simple firewall.

```bash
ansible-galaxy init roles/security
```

### File: `roles/security/tasks/main.yml`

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

| Keyword | Meaning |
|---------|---------|
| `community.general.ufw` | Module that controls UFW |
| `rule: allow` | Let this traffic in |
| `port` | A numbered door on the server |
| `proto: tcp` | The type of connection used by SSH and websites |
| `state: enabled` | Turn the firewall on |
| `default: deny` | Block everything not allowed above |
| `direction: incoming` | For traffic coming in |
| `content: \|` | The following indented lines are the file's text |
| `PermitRootLogin no` | Nobody can log in directly as `root` |
| `PasswordAuthentication no` | Only SSH keys work, not passwords |
| `sshd -t -f` | Test an SSH settings file |

Port 22 is allowed **before** the firewall is turned on, so you do not lock yourself out. The `00-` in the file name makes SSH read it early, and SSH keeps the first value it reads.

### File: `roles/security/handlers/main.yml`

```yaml
---
- name: Reload SSH
  ansible.builtin.service:
    name: ssh
    state: reloaded
```

Makes SSH read the new settings.

---

## Day 6: Run and Check

### File: `site.yml`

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

| Keyword | Meaning |
|---------|---------|
| `hosts` | Which servers |
| `become: true` | Work as administrator (like `sudo`) |
| `roles` | Roles to run, in this order |

This is the main file. It joins everything together.

### Commands

```bash
ansible-playbook site.yml --syntax-check --ask-vault-pass   # finds writing mistakes
time ansible-playbook site.yml --ask-vault-pass             # runs it and shows the time taken
ansible-playbook site.yml --ask-vault-pass                  # second run
ssh -i ~/.ssh/deploy_key deploy@172.31.15.205 "id && sudo -l"
ssh -i ~/.ssh/deploy_key deploy@172.31.15.205 "sudo systemctl reload nginx && echo reload-ok"
ansible webservers -b -a "ufw status verbose" --ask-vault-pass
curl http://172.31.15.205
curl http://172.31.3.165
```

| Part | Meaning |
|------|---------|
| `ansible-playbook` | Runs a playbook |
| `-i` (with `ssh`) | Use this key |
| `id` | Shows the user and groups |
| `sudo -l` | Lists what this user may run with sudo |
| `echo` | Prints text |
| `-b` | Become administrator |
| `ufw status verbose` | Shows firewall rules in detail |
| `curl` | Fetches a web page as text |

The plan also had this preview command, which we did not run:

```bash
ansible-playbook site.yml --check --diff --ask-vault-pass   # --check changes nothing, --diff shows differences
```

### Reading the result

| Word | Meaning |
|------|---------|
| `ok` | Already correct, or finished without a change |
| `changed` | Ansible changed something |
| `skipping` | Not needed (for example, no users to remove) |
| `unreachable` | Could not connect |
| `failed` | The task did not work |
| `PLAY RECAP` | The summary at the end |

Our first run had `changed=19`. The second had `changed=0`. That shows the playbook is **idempotent**. Both had `failed=0`.

---

## Day 7: Code Checks

**Lint** means checking code for mistakes and bad habits. **GitHub Actions** runs the check on GitHub's computers.

```bash
rm -rf roles/*/tests roles/users/meta roles/security/meta   # deletes unused sample folders
mkdir -p .github/workflows
```

| Part | Meaning |
|------|---------|
| `rm` | Delete |
| `-r` | Include everything inside folders |
| `-f` | Do not ask. Be careful with this |
| `mkdir -p` | Make parent folders too |

### File: `.github/workflows/lint.yml`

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

| Keyword | Meaning |
|---------|---------|
| `name` | Name of the workflow |
| `on` | When to run: when code is uploaded or a change is proposed |
| `jobs` / `lint` | The work to do, and the job's name |
| `runs-on` | The kind of computer to use |
| `steps` | Actions in order |
| `uses` | Use a ready-made action |
| `actions/checkout@v4` | Gets your project files (version 4) |
| `actions/setup-python@v5` | Installs Python |
| `with` | Settings for that action |
| `run` | Run a command |
| `pip install` | Installs Python packages |

### File: `.gitignore`

It lists files that Git must **not** save.

```bash
printf '%s\n' '*.pem' 'id_ed25519*' '*_key' '*.retry' > .gitignore
echo '.idea/' >> .gitignore
```

`printf '%s\n'` writes each item on its own line.

| Line | What it blocks |
|------|----------------|
| `*.pem` | AWS key files |
| `id_ed25519*` | SSH key files with this name |
| `*_key` | Files ending in `_key` |
| `*.retry` | Ansible retry files |
| `.idea/` | Code editor settings folder |

---

## Problems We Met

| Problem | Cause | Fix |
|---------|-------|-----|
| `Unable to locate credentials` | `control` could not get AWS permission | Attach the IAM role |
| No servers in the list | Targets had no `Role` = `web` tag | Add the tag |
| `E212: Can't open file for writing` | The folder did not exist yet | Run `ansible-galaxy init` first |
| `E37: No write since last change` | Tried to quit with unsaved text | Use `:q!` |
| Two copies of the text in `meta/main.yml` | The sample text was not cleared | Rewrite the whole file |

## Remember

1. **Remember: keep a second SSH session open** when changing SSH or firewall settings.
2. **Remember: never share private keys or the Vault password.**
3. **Remember: spaces matter in YAML.**
4. **Remember: if no servers appear,** check the region, tags and IAM role.
5. **Remember: stop your EC2 instances** when you finish.
