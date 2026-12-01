# Server-Management-Project

This is a repository for a Server Management course project.

This project is about basic hardening and updating of Debian 13 "trixie" Linux servers with Ansible.

## Installation

### 1. Prerequisites
Ensure you have **Ansible** and **Git** installed on your control machine:
```bash
sudo apt update && sudo apt install -y ansible git
```

### 2. Installation
Use commands below to clone and access the repository:
```bash
git clone [https://github.com/antti1508/Server-Management-project.git](https://github.com/antti1508/Server-Management-project.git)
cd Server-Management-project
```

### 3. Configuration
Before running the playbook, update the following settings to match your environment:

- **SSH Public Key & User:** Replace the placeholder SSH public key with your own key (`~/.ssh/id_ed25519.pub`) in the user task file, and make sure the username matches `AllowUsers` in the SSH hardening config.
- **Sudoers File:** Update the sudoers filename in `/etc/sudoers.d/` and verify its permissions are set to `0440`.
- **Inventory:** Add your target Debian 13 server's IP address or hostname to your inventory file.

### 4. Run the playbook
Deploy the configuration to your server:
```bash
ansible-playbook -i inventory site.yml
```

**(Note: If this is the initial run before SSH keys are configured on the server, append `--ask-pass --ask-become-pass` to the command).**

**Authors:** Elmo Siimes & Antti Jokinen  
**License:** [GNU General Public License v3.0](LICENSE)
