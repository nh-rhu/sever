# Server Setup: Proxmox Host + First VM

A quick guide to installing Proxmox VE on bare metal, creating your first VM, and hardening the Linux server inside it.

## Part A: Install Proxmox VE on the Server

### A1. Requirements

- 64-bit CPU with virtualization (Intel VT-x or AMD-V), enabled in BIOS/UEFI
- At least 4 GB RAM (8 GB or more recommended), SSD preferred
- A wired network connection
- A USB stick (8 GB or more) and a second PC to prepare it

### A2. Create the Installer USB

1. Download the Proxmox VE ISO from proxmox.com/downloads
2. Write it to the USB with Rufus (DD mode) or balenaEtcher
3. Plug the USB into the server and boot from it (usually F2, F11, F12 or Del for the boot menu)

### A3. Run the Installer

1. Choose **Install Proxmox VE (Graphical)** and accept the license
2. Select the target disk (use ZFS RAID1 if you have two disks, otherwise ext4)
3. Set country, time zone (Indian/Mauritius) and keyboard layout
4. Set a strong root password and an admin email
5. Set the management network: hostname (e.g. `pve.local`), a static IP, gateway and DNS
6. Review the summary, click **Install**, then remove the USB and reboot

### A4. First Login

Open the web interface from another PC on the same network:

```
https://<server-ip>:8006
```

Log in as `root` with realm **Linux PAM**. Ignore the browser's certificate warning and the "no subscription" popup for now.

### A5. Post-Install Setup

Open the host shell (Node > Shell) and run:

```bash
# Switch to the free community repositories
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list

# Update the host
apt update && apt full-upgrade -y
```

> Replace `bookworm` with your Debian release if different (check with `cat /etc/os-release`). On newer Proxmox versions the repo files may use the `.sources` format.

Then harden the host: enable the Proxmox firewall (Datacenter > Firewall), add a non-root admin user, and enable two-factor authentication on the web login.

## Part B: Create Your First VM

### B1. Upload an ISO

- Go to **local storage > ISO Images > Upload** and add the Ubuntu Server or Debian ISO

### B2. Create the VM

Click **Create VM** (top right) and fill in the wizard:

| Tab | Suggested setting |
| --- | --- |
| General | Name, e.g. `web01`; tick Start at boot |
| OS | Select the uploaded ISO; type Linux |
| System | Machine q35, BIOS OVMF (UEFI) or default; tick Qemu Agent |
| Disks | 32 GB or more, VirtIO SCSI, tick Discard and SSD emulation if on SSD |
| CPU | 2 cores, type `host` |
| Memory | 2048 MB or more |
| Network | Bridge `vmbr0`, model VirtIO |

### B3. Install the OS in the VM

1. Select the VM, click **Start**, then open the **Console**
2. Run the Ubuntu/Debian installer (minimal install, create a non-root user, enable OpenSSH)
3. After install, remove the ISO (Hardware > CD/DVD > Do not use any media) and reboot
4. Install the guest agent inside the VM:

```bash
sudo apt install qemu-guest-agent -y
sudo systemctl enable --now qemu-guest-agent
```

### B4. Take a Snapshot and Set Backups

- Take a snapshot of the fresh VM (VM > Snapshots) before changing anything
- Set a scheduled backup under **Datacenter > Backup**

## Part C: Harden the Linux Server (Inside the VM)

Now SSH into the new VM and follow the steps below.

## 1. Install the OS

- Use Ubuntu Server LTS or Debian (minimal install)
- Create a non-root user with sudo access

```bash
adduser youruser
usermod -aG sudo youruser
```

## 2. Update Everything

```bash
sudo apt update && sudo apt upgrade -y
```

## 3. Set a Static IP

Edit the netplan config (Ubuntu) so the address never changes:

```yaml
# /etc/netplan/00-installer-config.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

```bash
sudo netplan apply
```

Alternatively, set a DHCP reservation on your router.

## 4. Secure SSH

```bash
sudo apt install openssh-server -y
# From your PC: copy your public key to the server
ssh-copy-id youruser@192.168.1.50
```

Then edit `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
```

```bash
sudo systemctl restart ssh
```

> Test your key login in a second terminal before closing your current session.

## 5. Enable the Firewall (UFW)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
```

Open extra ports only as needed (e.g. `sudo ufw allow 80,443/tcp`).

## 6. Install Fail2ban

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
```

## 7. Install Your Services

Example: web server with free TLS.

```bash
sudo apt install nginx -y
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d yourdomain.com
```

## 8. Automatic Security Updates

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

## 9. Backups and Monitoring

- Schedule a simple backup with cron + rsync
- Monitor disk, CPU and RAM (`htop`, `df -h`, or tools like Netdata / Uptime Kuma)

```bash
# Example: nightly backup at 2 AM
0 2 * * * rsync -a /etc /var/www /backup/
```

## Checklist

- [ ] OS installed and updated
- [ ] Static IP set
- [ ] SSH key login only, root login disabled
- [ ] Firewall enabled
- [ ] Fail2ban running
- [ ] Services installed with TLS
- [ ] Auto-updates on
- [ ] Backups and monitoring in place
