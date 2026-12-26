# Ansible CaC — Setup and Usage Guide

## 1. Overview

This repository configures existing GCP virtual machines using Ansible Configuration as Code (CaC). Provision the infrastructure with the IaC repository first.

| Machine | Services |
| --- | --- |
| Machine A | Ansible Controller, Docker, Jenkins, Nginx, HTTPS |
| Machine B | Docker, Portainer, Traefik, HTTPS, Basic Authentication |
| Machine C | Nginx, Java, PostgreSQL, SonarQube, HTTPS |

The existing playbook assumes Machine A is the controller and is running Ubuntu 24.04. Run the following commands on Machine A unless otherwise specified.

## 2. Install prerequisites

```bash
sudo apt update
sudo apt install -y git ansible python3 python3-apt apache2-utils
ansible --version
```

Install the collections used by the project:

```bash
ansible-galaxy collection install community.docker:==3.13.3 community.postgresql:==3.10.2 ansible.posix:==1.5.4
ansible-galaxy collection list
```

Docker, Jenkins, Nginx, PostgreSQL, Java, SonarQube, Portainer, Traefik and Certbot are installed by the existing CaC tasks; do not install them manually beforehand.

## 3. Clone the repository

```bash
git clone <YOUR_CAC_REPOSITORY_URL> ansible-cac
cd ansible-cac
```

For a private repository, configure GitHub SSH authentication or use an authorized HTTPS credential. Never commit tokens or private keys.

## 4. Configure SSH access

Machine A must be able to SSH to Machines B and C. If the existing controller key works, reuse it; do not overwrite it. Otherwise create a new key:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key -C "ansible-controller"
cat ~/.ssh/ansible_key.pub
```

Use an existing authorized login or GCP administrator access to append the displayed **public key** to `/home/devops/.ssh/authorized_keys` on both B and C. Run these commands as `devops` on each target:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Keep existing authorized keys. Verify the host fingerprints when connecting for the first time.

From Machine A:

```bash
ssh -i ~/.ssh/ansible_key devops@10.0.1.3
# Exit the SSH session before testing Machine C.
exit
ssh -i ~/.ssh/ansible_key devops@10.0.1.4
exit
```

## 5. Configure inventory

Example `inventory.ini` for the current infrastructure:

```ini
[machine_a]
machine-a ansible_connection=local

[machine_b]
machine-b ansible_host=10.0.1.3

[machine_c]
machine-c ansible_host=10.0.1.4

[all:vars]
ansible_user=devops
ansible_ssh_private_key_file=/home/devops/.ssh/ansible_key
ansible_python_interpreter=/usr/bin/python3
```

Update the addresses, username and key path if the infrastructure changes. All targets require Python 3 and sudo access for the Ansible user. Ensure TCP 22 is allowed from the controller to B and C.

If running from a separate controller instead of Machine A, change Machine A to an SSH target (remove `ansible_connection=local`, set its reachable `ansible_host`) and configure SSH access to all three machines. Otherwise the playbook would install Machine A services on the wrong host.

Check `ansible.cfg`:

```ini
[defaults]
inventory = inventory.ini
```

Test connectivity and privilege escalation:

```bash
ansible all -m ping
ansible all -b -a 'id -u'
```

Expected: `pong` from each host and `0` for the privileged command. Use `-K` if a common sudo password is required.

## 6. Configure domains and variables

Review `vars/config.yml`. Keep the existing service ports and SonarQube version unless intentionally changing them. Set the correct SSL email and domain names.

| DNS A record | Current external IP |
| --- | --- |
| jenkins.lorvengroth.cfd | 34.158.36.246 |
| portainer.lorvengroth.cfd | 34.126.110.246 |
| traefik.lorvengroth.cfd | 34.126.110.246 |
| sonarqube.lorvengroth.cfd | 34.21.158.120 |

Use the actual reserved IPs for the target infrastructure. Configure Cloudflare records as DNS only for the existing setup. Allow inbound TCP 80 and 443 for HTTPS certificate issuance and web access. Do not expose backend service ports publicly.

## 7. Set required environment variables

Run these commands in the same controller terminal that will execute Ansible.

### SonarQube database password

```bash
read -rsp "SonarQube DB Password: " SONAR_DB_PASSWORD
export SONAR_DB_PASSWORD
echo
```

Use a strong password of at least 16 characters. For an existing deployment, use the existing database password.

### Traefik Basic Authentication

For a new deployment, generate a bcrypt hash:

```bash
htpasswd -nB admin
```

Copy the entire output beginning with `admin:$2`. For an existing deployment, reuse the existing hash if available.

```bash
read -rsp "Traefik Password Hash: " TRAEFIK_AUTH
export TRAEFIK_AUTH
echo
```

Paste the hash, not the plaintext password. The browser login uses username `admin` and the original plaintext password.

Validate without printing secrets:

```bash
[[ ${#SONAR_DB_PASSWORD} -ge 16 ]] && echo 'SonarQube password OK'
[[ "$TRAEFIK_AUTH" == 'admin:$2'* ]] && echo 'Traefik hash format OK'
```

Re-enter the environment variables when opening a new terminal. Never commit passwords, hashes, ADC files or private keys.

## 8. Run the playbook

```bash
ansible-playbook main.yml --syntax-check
ansible-playbook main.yml
```

Configure individual machines if needed:

```bash
ansible-playbook main.yml --limit machine_a
ansible-playbook main.yml --limit machine_b
ansible-playbook main.yml --limit machine_c
```

Machine B requires `TRAEFIK_AUTH`; Machine C requires `SONAR_DB_PASSWORD`. A full run requires both. A syntax check does not prove successful execution.

## 9. Verify services

```bash
ansible machine_a -b -a 'systemctl is-active docker jenkins nginx'
ansible machine_b -b -a 'docker ps'
ansible machine_c -b -a 'systemctl is-active nginx postgresql sonarqube'
curl -I https://jenkins.lorvengroth.cfd
curl -I https://portainer.lorvengroth.cfd
curl -I https://traefik.lorvengroth.cfd/dashboard/
curl -fsS https://sonarqube.lorvengroth.cfd/api/system/status
```

Traefik should return HTTP 401 without credentials. Jenkins and Portainer may return redirects or authentication responses. SonarQube should eventually report `UP`; allow time for startup.

## 10. Initial account setup (fresh installation only)

- Jenkins: retrieve the initial password locally on Machine A with `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`, unlock Jenkins, install required plugins and create an admin account.
- Portainer: open the HTTPS URL and follow the initial administrator setup. If the setup window expires, restart the Portainer container and retry. If a setup token is requested, inspect its local container logs privately.
- Traefik: sign in using `admin` and the original password.
- SonarQube: sign in with the initial credentials (`admin` / `admin` on a fresh standard installation) and change the password immediately.

Do not repeat initial account setup on an existing configured deployment.

## 11. Important limitations

- CaC configures machines; it does not provision GCP infrastructure or reserve IPs. GCP ADC is not required by these CaC tasks.
- Cloning code does not restore Jenkins jobs, credentials, Portainer data, SonarQube projects, PostgreSQL data or existing certificates. Back up and restore persistent data separately when migrating.
- Existing Nginx proxy tasks use `force: no` to preserve Certbot edits. Changing a domain variable alone will not update an existing proxy file.
- Stop/start preserves persistent boot disks; destroying VMs can delete those disks and their data.
- This guide follows the previously configured project. A clean installation on a new controller has not been independently tested. Verify package availability, pinned collection compatibility, DNS, SSH and service health before relying on it.
