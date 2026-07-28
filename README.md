# Deep-in-System

## Project Overview

This project is a practical introduction to Linux system administration. The goal is to install, configure, secure, and manage an Ubuntu Server virtual machine.


# 1. Virtual Machine and OS Setup

## What I did

I created a new virtual machine using VirtualBox and installed Ubuntu Server LTS.

### Virtual machine configuration

- VM name: `deep-in-system`
- Operating system: Ubuntu Server LTS
- Virtual disk size: `30 GB`
- Primary username: `yelmach`
- Hostname: `yelmach-host`

### Disk partitioning

| Partition | Size | Purpose |
|---|---:|---|
| `swap` | 4 GB | Extra memory space used when RAM is under pressure |
| `/` | 15 GB | Main Linux filesystem |
| `/home` | 5 GB | Stores users' personal files and directories |
| `/backup` | 6 GB | Stores WordPress database backups |

### Verification commands

```bash
cat /etc/os-release
hostname
whoami
id
groups yelmach
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINTS
df -h
swapon --show
```

## Concepts learned

### Virtual machine

A virtual machine is a software-based computer running inside a physical host machine. It has its own CPU, RAM, disk, operating system, and network interface.

### Ubuntu Server

Ubuntu Server is a command-line-oriented operating system designed to run services such as SSH, web servers, databases, and FTP servers.

### Hostname

A hostname identifies a machine on a network. For this project, it is:

```text
yelmach-host
```

### Root filesystem `/`

`/` is the top-level directory of the Linux filesystem. All other directories are located under it.

### `/home`

`/home` stores normal users' personal directories, such as `/home/yelmach`.

### `/backup`

`/backup` is a separate partition that will store database backup files.

### Swap

Swap is disk space used as additional memory when RAM is heavily used. It is slower than RAM but can help prevent applications from crashing because of memory pressure.

### Filesystem and partition

A filesystem defines how files are organised and stored. A partition is a logical section of a disk. This project uses separate `ext4` partitions to isolate system, user, and backup data.

### `sudo`

`sudo` allows an authorised non-root user to run a command with administrative privileges.

---

# 2. Network and Security

## What I did

I configured the VM network using VirtualBox's **Bridged Adapter** mode. The bridged adapter uses the host machine's active Ethernet interface:

```text
eno2
```

The network information found from the host machine was:

```text
Network: 10.1.0.0/16
Gateway: 10.1.0.1
```

I selected this static IP for the VM:

```text
10.1.1.111/16
```

### Static network configuration

```text
IP address: 10.1.1.111
CIDR prefix: /16
Gateway: 10.1.0.1
DNS servers: 8.8.8.8 and 8.8.4.4
```

Example Netplan configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 10.1.1.111/16
      routes:
        - to: default
          via: 10.1.0.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

> The interface name must match the actual VM interface shown by `ip link`.

### Commands used

```bash
ip link
ls /etc/netplan
sudo nano /etc/netplan/<configuration-file>.yaml
sudo netplan apply
```

### Network verification

```bash
ip -4 addr
ip route
ip a | grep dynamic
ping -c 3 google.com
```

The following command should return nothing because DHCP must be disabled:

```bash
ip a | grep dynamic
```

## SSH configuration

The SSH configuration file is:

```text
/etc/ssh/sshd_config
```

Required settings:

```text
Port 2222
PermitRootLogin no
```

Commands used:

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo systemctl enable ssh
sudo systemctl status ssh
```

Connection test from the host:

```bash
ssh yelmach@10.1.1.111 -p 2222
```

## Firewall configuration

I used UFW to control incoming network connections.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status verbose
```

## Concepts learned

### NAT

NAT allows the VM to access the internet through the host machine. Incoming connections normally require port forwarding.

### Bridged Adapter

Bridged mode makes the VM appear as a separate computer on the same network as the host. This allows direct access to SSH, FTP, and WordPress using the VM's IP address.

### Root login

Remote root login is disabled to reduce security risks. Administrative commands should be executed through `sudo`.

# Step 3 — User Management

## Objective

Create and configure two users with different authentication and privilege rules:

- `luffy`: SSH key authentication only, with sudo access
- `zoro`: Password authentication, without sudo access


### 1. Create `luffy`

Create the user and add it to the `sudo` group:

```bash
sudo adduser luffy
sudo usermod -aG sudo luffy
```

Verify:

```bash
groups luffy
```

#### Generate the SSH key

Run this on the host machine:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/luffy_key
```

This creates:

```text
~/.ssh/luffy_key
~/.ssh/luffy_key.pub
```

- `luffy_key`: private key, must remain secret
- `luffy_key.pub`: public key, copied to the server

### Copy the public key

```bash
ssh-copy-id -i ~/.ssh/luffy_key.pub -p 2222 luffy@10.1.1.111
```

Test key authentication:

```bash
ssh -i ~/.ssh/luffy_key luffy@10.1.1.111 -p 2222
```

Test sudo access:

```bash
sudo whoami
```

#### Disable SSH password authentication

Edit the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Add this block at the end:

```text
Match User luffy
    PasswordAuthentication no
    PubkeyAuthentication yes
```

Validate and restart SSH:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

Test password login:

```bash
ssh -o PubkeyAuthentication=no luffy@10.1.1.111 -p 2222
```


### 3. Create `zoro`

Create the user:

```bash
sudo adduser zoro
```

Do not add `zoro` to the `sudo` group.

Verify:

```bash
groups zoro
```

Test password login:

```bash
ssh zoro@10.1.1.111 -p 2222
```

Test sudo:

```bash
sudo whoami
```

## Concepts Learned

### `ssh-copy-id`

`ssh-copy-id` copies a public key to the remote user's `authorized_keys` file and normally applies the correct permissions.

### Public key authentication

The user proves identity using a private SSH key. This is required for `luffy`.

# Step 4 — FTP Server

## Objective

Configure an FTP server where:

- `nami` logs in with a password
- `nami` is restricted to `/backup`
- Downloads are allowed
- Uploads, deletion, renaming, and directory creation are denied
- Anonymous access is disabled

## 1. Install vsftpd

```bash
sudo apt update
sudo apt install vsftpd ftp -y
sudo systemctl enable --now vsftpd
```

Verify:

```bash
sudo systemctl status vsftpd
```

## 2. Create the FTP-only user

```bash
sudo useradd -d /backup -s /usr/sbin/nologin nami
sudo passwd nami
```

- `-d /backup`: sets `/backup` as the home directory
- `-s /usr/sbin/nologin`: prevents shell and SSH login

Make sure `nologin` is accepted by FTP:

```bash
grep /usr/sbin/nologin /etc/shells
```

If missing:

```bash
echo '/usr/sbin/nologin' | sudo tee -a /etc/shells
```

## 3. Configure `/backup` permissions

```bash
sudo chown -R root:nami /backup
sudo chmod 750 /backup
```

This gives:

```text
Owner root: rwx
Group nami: r-x
Others: ---
```

So root can create backups, while `nami` can only enter, list, and read.

## 4. Configure vsftpd

```bash
sudo nano /etc/vsftpd.conf
```

Use:

```text
listen=YES
listen_ipv6=NO
anonymous_enable=NO
local_enable=YES
write_enable=NO
chroot_local_user=YES

pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
```

Restart:

```bash
sudo systemctl restart vsftpd
```

Check port 21:

```bash
sudo ss -lntp | grep :21
```

## 5. Configure the firewall

```bash
sudo ufw allow 21/tcp
sudo ufw allow 40000:40100/tcp
sudo ufw status
```

- Port `21`: FTP login and commands
- Ports `40000–40100`: passive data connections

## 6. Test FTP

Create a test file:

```bash
sudo touch /backup/audit-check
sudo chown root:nami /backup/audit-check
sudo chmod 640 /backup/audit-check
```

From the host:

```bash
ftp 10.1.1.111
```

Login as `nami`, then test:

```text
ls
get audit-check
put test.txt
```

## Concepts Learned

### Active FTP
The server connects back to the client for data transfer. Firewalls and NAT may block it.

### Passive FTP
The client starts both control and data connections. It works better with modern firewalls and NAT.

### Chroot
Restricts the FTP user to their home directory. Here, `nami` is restricted to `/backup`.

### Read-only FTP
`write_enable=NO` blocks FTP uploads and modifications. It does not prevent root or cron jobs from creating backups locally.

### `nologin`
Prevents interactive shell and SSH access while allowing FTP authentication when configured.

# Step 5 — MySQL and WordPress

## Objective

Install and configure:

- MySQL Server
- A dedicated WordPress database and database user
- Apache web server
- PHP and required extensions
- WordPress in the Apache web root
- Secure local-only database access
- Protected WordPress configuration

---

## 1. Install MySQL

```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
```

## 2. Secure MySQL

Run:

```bash
sudo mysql_secure_installation
```

Recommended choices:

- Remove anonymous users
- Disable remote root login
- Remove the test database
- Reload privilege tables

## 3. Create the WordPress database and user

Open MySQL:

```bash
sudo mysql
```

Run:

```sql
CREATE DATABASE wordpress;

CREATE USER 'wpuser'@'localhost'
IDENTIFIED BY 'YourStrongPassword';

GRANT ALL PRIVILEGES ON wordpress.*
TO 'wpuser'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

Explanation:

- `wordpress` is the WordPress database
- `wpuser` is a dedicated non-root database user
- `localhost` prevents remote login for this user
- Permissions are limited to `wordpress.*`

Test:

```bash
mysql -u wpuser -p wordpress
```

Then:

```sql
SHOW TABLES;
EXIT;
```

## 4. Keep MySQL local only

Verify MySQL users:

```bash
sudo mysql -e "SELECT User, Host FROM mysql.user;"
sudo ss -lntp | grep 3306
sudo grep "DB_USER" /var/www/html/wp-config.php
```

The root user should be limited to `localhost`.

## 5. Install Apache and PHP

```bash
sudo apt install apache2 php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-zip unzip curl -y
```

Enable Apache:

```bash
sudo systemctl enable --now apache2
```

Open HTTP through the firewall:

```bash
sudo ufw allow 80/tcp
sudo ufw status
```

## 6. Download and install WordPress

```bash
cd /tmp
curl -O https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
```

Remove Apache's default page and copy WordPress:

```bash
sudo rm -f /var/www/html/index.html
sudo cp -a /tmp/wordpress/. /var/www/html/
```

## 7. Configure WordPress permissions

```bash
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

Explanation:

- `www-data` is the Apache user and group
- Directories use `755` so Apache can enter and read them
- Files use `644` so they are readable but not world-writable
- Avoid using `777`

## 8. Configure `wp-config.php`

```bash
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Set:

```php
define('DB_NAME', 'wordpress');
define('DB_USER', 'wpuser');
define('DB_PASSWORD', 'YourStrongPassword');
define('DB_HOST', 'localhost');
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

Open:

```text
http://10.1.1.111/
```

Complete the WordPress setup in the browser.

## 9. Protect `wp-config.php` from browser access

Create an Apache security rule:

```bash
sudo nano /etc/apache2/conf-available/wordpress-security.conf
```

Add:

```apache
<Files "wp-config.php">
    Require all denied
</Files>
```

Enable and reload:

```bash
sudo a2enconf wordpress-security
sudo apache2ctl configtest
sudo systemctl reload apache2
```

## Concepts Learned

### Dedicated database user

WordPress uses `wpuser` instead of the MySQL root account. This follows the principle of least privilege.

### `localhost`

`localhost` means the service is accessed from the same server. Restricting MySQL to localhost prevents external database connections.

### `www-data`

`www-data` is the Linux user and group under which Apache normally runs.

### `wp-config.php`

This file stores WordPress database credentials and important configuration.

# Step 6 — Backups

## Objective

Create an automated backup system that:

- Dumps the WordPress MySQL database
- Saves backups inside `/backup`
- Includes the creation date in the filename
- Logs success or failure in `/var/log/backup.log`
- Runs every day at `00:00`
- Allows `nami` to download backups through FTP

## 1. Create the backup script

```bash
sudo nano /usr/local/sbin/wordpress-backup.sh
```

```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d_%H-%M-%S)
SQL_FILE="/tmp/wordpress-$DATE.sql"
BACKUP_FILE="/backup/wordpress-$DATE.tar.gz"
LOG_FILE="/var/log/backup.log"

if mysqldump wordpress > "$SQL_FILE" && tar -czf "$BACKUP_FILE" -C /tmp "$(basename "$SQL_FILE")"; then

    rm -f "$SQL_FILE"

    echo "WordPress backup created!, date: $(date), file: $BACKUP_FILE" >> "$LOG_FILE"
else
    rm -f "$SQL_FILE"
    echo "WordPress backup failed!, date: $(date)" >> "$LOG_FILE"
    exit 1
fi
```

Make it executable:

```bash
sudo chmod 700 /usr/local/sbin/wordpress-backup.sh
```

## 2. Why no MySQL password is used

The script runs as Linux `root` through root's cron job. On Ubuntu, the MySQL `root` account commonly authenticates locally through the Unix socket, so this may work without a password:

```bash
mysqldump wordpress
```

Verify:

```bash
sudo mysql
```

```sql
SELECT User, Host, plugin
FROM mysql.user
WHERE User = 'root';
```

A common plugin is `auth_socket`.

## 3. Test manually

```bash
sudo /usr/local/sbin/wordpress-backup.sh
sudo ls -lh /backup
sudo cat /var/log/backup.log
```

## 4. `/backup` permissions

```bash
sudo chown root:nami /backup
sudo chmod 750 /backup
```

Meaning:

- `root`: read, write, enter
- `nami`: read and enter
- others: no access

## 5. Backup file permissions

```bash
chown root:nami "$BACKUP_FILE"
chmod 640 "$BACKUP_FILE"
```

Meaning:

- `root`: read and write
- `nami`: read only
- others: no access

## 6. Configure cron

```bash
sudo crontab -e
```

Add:

```cron
0 0 * * * /usr/local/sbin/wordpress-backup.sh
```

Verify:

```bash
sudo crontab -l
```

## 7. Test cron

Temporarily use:

```cron
* * * * * /usr/local/sbin/wordpress-backup.sh
```

Remove old test data if needed:

```bash
sudo rm -f /backup/wordpress-*.sql
sudo rm -f /var/log/backup.log
```

After one minute:

```bash
sudo ls -lh /backup
sudo cat /var/log/backup.log
```

Then restore:

```cron
0 0 * * * /usr/local/sbin/wordpress-backup.sh
```

## 8. Test through FTP

```bash
ftp 10.1.1.111
```

Login as `nami`:

```text
ls
get wordpress-<date>.sql
```

The backup must be visible and downloadable. Uploads must remain denied.

## Concepts Learned

### `mysqldump`
Exports a MySQL database as SQL statements.

### Unix socket authentication
Allows a local Linux user, commonly root, to authenticate to MySQL without typing a password.

### Cron
A Linux scheduler used to run commands automatically.

### Root crontab
A cron job created with `sudo crontab -e` runs with root privileges.

### Exit status
`$?` stores the result of the previous command:
- `0`: success
- non-zero: failure

### Log file
`/var/log/backup.log` records backup success or failure.

# Step 7 — Export the VM and Generate the SHA1 Checksum

## Objective

Prepare the project for submission and audit by:

- Exporting the completed VirtualBox VM as `deep-in-system.ova`
- Generating `deep-in-system.sha1`
- Verifying that the checksum matches the exported VM

On the host machine:

1. Open **VirtualBox Manager**.
2. Make sure `deep-in-system` is powered off.
3. Open **File**.
4. Select **Export Appliance**.
5. Select the `deep-in-system` VM.
6. Continue to the appliance settings.
7. Set the filename to:

```text
deep-in-system.ova
```

8. Choose a safe destination folder.
9. Keep the default OVF format unless the project requires another format.
10. Start the export.
11. Wait until VirtualBox finishes.


### Generate `deep-in-system.sha1`

Run this in the same directory:

```bash
sha1sum deep-in-sys.ova > deep-in-system.sha1
```

Display it:

```bash
cat deep-in-system.sha1
```

Example:

```text
a1b2c3d4e5f678901234567890abcdef12345678  deep-in-system.ova
```

Your real checksum will be different.

---

### Verify the checksum

```bash
sha1sum -c deep-in-system.sha1
```

Expected:

```text
deep-in-system.ova: OK
```


Remove the temporary file:

```bash
rm deep-in-system-toaudit.sha1
```
