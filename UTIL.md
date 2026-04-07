# Milestone 2
## Util Setup
Setting up Util to do... Whatever Util does I suppose.

### Hauskeeping:
- Edit /etc/hostname to add hostname
- Do adduser to add named user

**Netplan Conf:**

<img width="517" height="243" alt="util-netplan" src="https://github.com/user-attachments/assets/03da9fec-44d3-442d-843b-f0256dde532a" />

**Resolv Conf:**

<img width="306" height="631" alt="systemd-resolved-conf" src="https://github.com/user-attachments/assets/7604b223-9c50-40c0-93b9-3f61df2c7acf" />

<img width="529" height="305" alt="util-resolv" src="https://github.com/user-attachments/assets/b3fcf147-2ec1-42cf-a509-af7e043269c2" />


**Hosts File:**

<img width="401" height="151" alt="util-hosts" src="https://github.com/user-attachments/assets/d477e96d-05bd-4e8d-bb6e-cff9665eadcd" />

### Joining To Domain

Steps to join Util (Ubuntu):
- `sudo apt update`
- `sudo nano /etc/systemd/timesyncd.conf`: Edit the time so that it's synced up with MGMT01
  - `sudo timedatectl set-ntp on`
  - `sudo systemctl restart systemd-timesyncd.service`
  - `sudo timedatectl --adjust-system-clock`
  - `timedatectl status`
- `sudo apt -y install realmd sssd sssd-tools libnss-sss libpam-sss krb5-user adcli samba-common-bin`: Installs the libs used for connecting Ubuntu to Windows.
- `sudo pam-auth-update`: Used for setting up a domain user's home dir
   - Select `Create home directory on login`
- `realm discover [DOMAIN NAME]`: Used to discover the domain
- `sudo realm join --verbose --user=administrator [DOMAIN NAME]`: Used to join a domain

If successful, on your Windows management server in Active Directory Users and Computers, you should see this:

<img width="607" height="223" alt="domain-connected" src="https://github.com/user-attachments/assets/a39fa541-bb46-4c93-ab49-2108b416d426" />
