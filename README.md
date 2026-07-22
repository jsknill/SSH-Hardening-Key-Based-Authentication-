# SSH-Hardening-Key-Based-Authentication-

# Objective

Replace password-based SSH access with public key authentication and eliminate direct remote root access. This significantly reduces the risk of brute-force attacks while following Linux administration best practices.

# Generate an Ed25519 SSH key (Windows)

Verify whether an SSH key already exists:

dir %USERPROFILE%\.ssh

Generate a new Ed25519 key pair:

ssh-keygen -t ed25519 -a 100 -C "Jordan-OMV"

Accept the default location:

C:\Users\<username>\.ssh\id_ed25519

Create a strong passphrase when prompted.

This generates:

id_ed25519
id_ed25519.pub


# Configure the Linux account

Create a home directory for the existing Linux account:

sudo mkdir -p /home/Jordan
sudo chown Jordan:users /home/Jordan
sudo chmod 750 /home/Jordan

Change the login shell:

sudo usermod -s /bin/bash Jordan

Grant SSH and administrative privileges:

sudo usermod -aG _ssh,sudo Jordan

Verify:

id Jordan
getent passwd Jordan
# Install the public key

Create the SSH directory:

mkdir -p ~/.ssh
chmod 700 ~/.ssh

Create the authorized keys file:

nano ~/.ssh/authorized_keys

Paste the contents of:

id_ed25519.pub

Secure the permissions:

chmod 600 ~/.ssh/authorized_keys

Verify:

ls -la ~/.ssh
# Test key authentication

From Windows:

ssh Jordan@192.168.0.2

Expected behavior:

Prompt for the SSH key passphrase
Login succeeds
Linux account password is not requested
# Disable direct root SSH login

Back up the SSH configuration:

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

Edit:

sudo nano /etc/ssh/sshd_config

Configure:

PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes

Restart SSH:

sudo systemctl restart ssh

Verify:

sudo systemctl status ssh --no-pager

Confirm:

ssh Jordan@server succeeds
ssh root@server is denied
# Disable SSH password authentication

Edit:

sudo nano /etc/ssh/sshd_config

Change:

PasswordAuthentication no

Validate configuration:

sudo sshd -t

Restart SSH:

sudo systemctl restart ssh

Verify:

ssh Jordan@192.168.0.2

Expected behavior:

Prompt only for the SSH key passphrase.
Successful login using the private key.
Password authentication is no longer available.
# Final Result

The server now enforces:

SSH key authentication only
Encrypted Ed25519 private key
No remote root login
Password authentication disabled for SSH
Administrative access through a dedicated user with sudo
