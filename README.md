# Ansible Nginx Setup

A small Ansible project that installs Nginx and deploys a custom webpage on an Ubuntu machine.

## What it does

- Installs Nginx
- Generates a webpage using a Jinja template
- Starts and enables the Nginx service
- Checks that the website returns HTTP 200
- Can be run repeatedly without unnecessary changes

## Requirements

- Ubuntu or WSL
- Ansible
- Python 3
- Administrator access through `sudo`

## Project structure

```text
.
├── inventory.ini
├── playbook.yml
├── templates/
│   └── index.html.j2
├── LICENSE
└── README.md
```

## Usage

Clone the repository and enter its directory:

```bash
git clone https://github.com/AlexKav47/ansible-nginx-setup.git
cd ansible-nginx-setup
```

Check the playbook syntax:

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass
```

Open `http://localhost` in a browser or test it from the terminal:

```bash
curl http://localhost
```

## Inventory

The included inventory runs the playbook against the local machine:

```ini
[webservers]
localhost ansible_connection=local
```

For a remote Ubuntu server, replace `localhost` with the server's IP address and configure SSH access.

## Idempotency

Running the playbook again should report `changed=0` when the server is already in the desired state.

## License

This project is available under the MIT License.
