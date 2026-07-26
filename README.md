# deep-in-system Documentation

## Overview
This document outlines the setup, configuration, and security hardening of an Ubuntu Server environment for the deep-in-system project. It details the steps taken to manage networking, user permissions, and required services.

---

## Phase 1: Virtual Machine & OS Setup

### Concepts Learned
* **Virtualization:** Deploying a server environment within a hypervisor (VirtualBox) to isolate services from the physical host machine.
* **Disk Partitioning:** Manually slicing a hard drive into specialized logical volumes to separate the operating system, user data, and system backups.

### Setup Steps
* Deployed a new Virtual Machine using the Ubuntu Server LTS ISO.
* Configured the total VM disk size strictly to 30GB.
* Created custom manual disk partitions during installation: `swap` (4G), `/` (15G), `/home` (5G), and `/backup` (6G).
* Configured the system hostname as `yelmach-host`.
* Created the primary administrative user `yelmach`.

---

## Phase 2: Network & Security

### Concepts Learned
* **Network Address Translation (NAT) & Port Forwarding:** Utilizing a virtual router to hide the VM from the physical network while exposing specific ports to allow external SSH access.
* **Static IP Routing:** Disabling dynamic DHCP assignments to ensure the server maintains a permanent, predictable address on the network.
* **SSH Hardening:** Securing the Secure Shell daemon by operating on a non-standard port and eliminating the risk of root-level brute-force attacks.
* **Default Deny Firewall:** Implementing a strict security policy where all incoming traffic is blocked by default, and only explicitly approved services are allowed through.

### Network Setup & Commands Used
* Identified the primary network interface (`enp0s3`) using the `ip a` command.
* Edited the Netplan configuration file to disable DHCP and enforce a static IP address.
* Command: `sudo nano /etc/netplan/00-installer-config.yaml`
* Applied the following static configuration:
  * IP Address: `10.0.2.10/24`
  * Gateway: `10.0.2.2`
  * Nameservers: `8.8.8.8, 8.8.4.4`
* Applied the new network settings.
* Command: `sudo netplan apply`
* Verified internet connectivity successfully.
* Command: `ping -c 5 google.com`
* Configured a Port Forwarding rule in VirtualBox mapping Host Port `2222` to Guest IP `10.0.2.10` on Guest Port `2222`.

### Security Setup & Commands Used
* Opened the SSH daemon configuration file to harden remote access.
* Command: `sudo nano /etc/ssh/sshd_config`
* Changed the default listening port from 22 to `2222`.
* Disabled remote root login by setting `PermitRootLogin no`.
* Restarted the SSH service to apply the configuration changes.
* Command: `sudo systemctl restart ssh`
* Configured the Uncomplicated Firewall (UFW) with a default deny policy for incoming traffic.
* Command: `sudo ufw default deny incoming`
* Allowed unrestricted outbound traffic for server updates and network requests.
* Command: `sudo ufw default allow outgoing`
* Opened the custom SSH port to allow remote administrative access.
* Command: `sudo ufw allow 2222/tcp`
* Enabled the firewall service.
* Command: `sudo ufw enable`
* Verified the active firewall rules to ensure only port 2222 is exposed.
* Command: `sudo ufw status`

## Phase 3: User Management

### Concepts Learned
* **Identity and Access Management (IAM):** Creating specific user accounts to enforce the principle of least privilege, rather than relying on global root access.
* **Privilege Delegation:** Utilizing the `sudo` group to grant elevated administrative capabilities strictly to authorized users.
* **Public Key Cryptography:** Replacing standard password authentication with RSA asymmetric key pairs (a private key and a public key) to mathematical guarantee secure, brute-force-proof remote connections.

### User Setup & Commands Used
* Created the primary administrative user `luffy`.
* Command: `sudo adduser luffy`
* Created the restricted, unprivileged user `zoro`.
* Command: `sudo adduser zoro`
* Granted elevated administrative privileges to `luffy` by appending the account to the sudo group.
* Command: `sudo usermod -aG sudo luffy`
* Verified the group assignments to ensure `luffy` possessed sudo rights and `zoro` did not.
* Commands: `groups luffy` and `groups zoro`

### SSH Key Authentication Setup & Commands Used
* Generated an RSA 4096-bit cryptographic key pair on the physical host machine.
* Command: `ssh-keygen -t rsa -b 4096`
* Transferred the generated public key to the remote server, specifically assigning it to the `luffy` user account via the custom local port forward.
* Command: `ssh-copy-id -p 2222 luffy@127.0.0.1`
* Verified successful passwordless authentication by establishing an SSH connection to `luffy` using the private key.
* Command: `ssh luffy@127.0.0.1 -p 2222`

## Phase 4: Services (FTP, Database, Web)

### Concepts Learned
* **Service Isolation:** Running dedicated daemons (vsftpd, mysql, apache2) to handle specific network tasks.
* **Chroot Jailing:** Restricting a user's directory access to a specific folder to prevent system-wide navigation.
* **Role-Based Access Control:** Creating dedicated, non-root database users bound to localhost to secure application data.
* **Web Server Security:** Restricting browser access to sensitive configuration files using Apache core rules and managing application file ownership.

### FTP Setup & Commands Used
* Installed the Very Secure FTP Daemon (vsftpd).
* Command: `sudo apt install vsftpd`
* Allowed FTP traffic through the firewall.
* Command: `sudo ufw allow 21/tcp`
* Created the `nami` user with a designated home in `/backup` and explicitly denied terminal shell access.
* Command: `sudo useradd -d /backup -s /usr/sbin/nologin nami`
* Assigned a password to the `nami` account.
* Command: `sudo passwd nami`
* Transferred ownership of the backup directory to the root user to secure the FTP jail environment.
* Commands: `sudo chown root:root /backup` and `sudo chmod 755 /backup`
* Edited the FTP configuration to disable anonymous login, enable local users, disable write permissions, and enforce the chroot jail.
* Command: `sudo nano /etc/vsftpd.conf`
* Restarted the FTP service to apply configurations.
* Command: `sudo systemctl restart vsftpd`

### Database Setup & Commands Used
* Installed the MySQL server engine.
* Command: `sudo apt install mysql-server`
* Accessed the MySQL prompt as the root user.
* Command: `sudo mysql`
* Created a dedicated database for the web application.
* SQL: `CREATE DATABASE wordpress;`
* Created a dedicated service account restricted entirely to localhost connections.
* SQL: `CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password';`
* Granted the new user full privileges exclusively over the WordPress database.
* SQL: `GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';`
* Flushed the privileges to apply the new security rules and exited the prompt.
* SQL: `FLUSH PRIVILEGES;` followed by `EXIT;`

### Web Server & WordPress Setup & Commands Used
* Installed the Apache web server, PHP runtime, and MySQL drivers.
* Command: `sudo apt install apache2 php libapache2-mod-php php-mysql wget tar`
* Allowed HTTP web traffic through the firewall.
* Command: `sudo ufw allow 80/tcp`
* Navigated to the web root directory and removed the default Apache HTML page.
* Commands: `cd /var/www/html` and `sudo rm index.html`
* Downloaded and extracted the latest WordPress core files into the web root.
* Commands: `sudo wget https://wordpress.org/latest.tar.gz`, `sudo tar -xzvf latest.tar.gz`, `sudo mv wordpress/* .`, and `sudo rm -rf wordpress latest.tar.gz`
* Copied the sample configuration file to create the live environment file.
* Command: `sudo cp wp-config-sample.php wp-config.php`
* Edited `wp-config.php` to hardcode the `wordpress` database name, `wpuser` account, and password.
* Command: `sudo nano wp-config.php`
* Granted the Apache system user ownership of the web files to allow dynamic application writing.
* Command: `sudo chown -R www-data:www-data /var/www/html`
* Edited the default Apache site configuration to explicitly block web browsers from viewing `wp-config.php`.
* Command: `sudo nano /etc/apache2/sites-available/000-default.conf`
* Reloaded the web server to enforce the new security block.
* Command: `sudo systemctl reload apache2`
* Configured a VirtualBox Port Forwarding rule to map Host Port 8080 to Guest Port 80, allowing browser access via `http://127.0.0.1:8080`.