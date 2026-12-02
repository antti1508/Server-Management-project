# Server-Management-Project

This is a repository for a Server Management course project.

This project is about basic hardening and updating of Debian 13 "trixie" Linux servers with Ansible.

## Installation

### Requirements

- Git and Ansible on the control machine
- A Debian 13 target server that the control machine can reach over SSH
- Python 3 on the target server at `/usr/bin/python3`

Install the required tools and Ansible collection:

```bash
sudo apt update
sudo apt install -y ansible git
```

### 1. Download the project

```bash
git clone https://github.com/antti1508/Server-Management-project.git
cd Server-Management-project
```

### 2. Configure the target server and SSH key

Edit `hosts.ini` and set the target server’s address and the user used for the initial SSH connection:

```ini
user@destination

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

Replace the example address and username with your own values.

Open `roles/server_hardening/tasks/ansible.yml` and replace the placeholder value for `key` with your SSH public key. You can display your public key with:

```bash
cat ~/.ssh/id_ed25519.pub
```

**Do not add your private SSH key to the project.**

### 3. Check the settings and run the playbook

Check the playbook syntax:

```bash
ansible-playbook --syntax-check site.yml
```

On the first run, provide the sudo password for the account used to connect to the server, if it requires one:

```bash
ansible-playbook site.yml -K
```

The playbook creates the `ansible` account and configures passwordless sudo for it. After the first successful run, connect as `ansible` and run the playbook without `--ask-become-pass`:

```bash
ansible-playbook site.yml
```

> **Note:** The playbook enables UFW and allows SSH connections on port 22. It also disables SSH password authentication and direct root login. Before running it, make sure key-based login works and that the firewall allows all ports your server needs. Test a new SSH connection before closing your current session.

## What does this project do?

The playbook uses the `server_hardening` role to:

- Create an `ansible` user and add your SSH public key to the account
- Install or update the `unattended-upgrades`, `ufw`, and `fail2ban` packages
- Enable the UFW firewall and allow SSH connections
- Configure Fail2ban to protect the SSH service
- Enable automatic APT package security updates
- Harden SSH settings by disabling password and root login

## License and authors

This project is distributed under the [GNU General Public License v3.0](LICENSE).

**Authors:** Elmo Siimes and Antti Jokinen
