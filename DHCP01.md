# Milestone 2
## DHCP SETUP

### Housekeeping (Hostname & IP)
For hostname
- Edit /etc/hostname and setup the hostname
- Edit /etc/hosts file and add `[IP ADDRESS] [HOSTNAME]`
- Add two users: your named user & a deployer user
   - Deployer is used for Ansible setup
- Actual DHCP functions will be managed by the Ansible controller, the rest is just housekeeping for connectivity

**Netplan Conf:**

<img width="494" height="246" alt="dhcp-conf" src="https://github.com/user-attachments/assets/a1adf276-1efe-47c7-a450-4179c6e01fe7" />

**Resolv Conf:**
- Used this to connect to the domain

<img width="205" height="644" alt="dhcp-resolv conf" src="https://github.com/user-attachments/assets/23d54726-85a5-43b4-a74c-6b2f18333a3a" />

**Sudoers File**
- Used for Ansible, add your deployer user to this

<img width="417" height="73" alt="sudoers-file" src="https://github.com/user-attachments/assets/33e7fd54-262f-43f2-ac92-1a1bbdd3e9a1" />

***
### Installing & Configuring DHCP

Configurations from SEC-350 that'll come in handy (NOTE: WE NEED TO DO THESE THROUGH ANSIBLE!)
- `sudo apt update`
- `sudo apt install isc-dhcp-server`
- `sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf`: Checks for config syntax errors
- `sudo systemctl restart isc-dhcp-server`
- `sudo systemctl enable isc-dhcp-server`
- Domain name should be `divide.local`
- IP should be between 10.0.5.100 and 10.0.5.150
   - DHCP01: 10.0.5.100 - 10.0.5.125
   - DHCP02: 10.0.5.126 - 10.0.5.150
- Routers should be 10.0.5.2

**DHCPD Conf:**

<img width="365" height="140" alt="dhcpd-conf" src="https://github.com/user-attachments/assets/f81d8bbe-dbeb-4e58-855d-d3610eed1238" />


**DHCP01 Up:**

<img width="735" height="342" alt="dhcp-up" src="https://github.com/user-attachments/assets/7d52b485-b771-488d-ac81-164ec94aaec2" />

**Workstation 02 on DHCP01:**
- Turn DHCP on; remove from manual/static IP to DHCP

<img width="445" height="333" alt="ws02-ip" src="https://github.com/user-attachments/assets/428424d5-ae8a-4ccd-9e74-ab614c83b39e" />

<img width="514" height="384" alt="ws02-dhcp" src="https://github.com/user-attachments/assets/ab28d78f-f953-4f3c-8bdc-38750930505b" />


**DHCP02 - Status: SLAIN:**

<img width="1014" height="312" alt="where-were-you-when-dhcp02-kill" src="https://github.com/user-attachments/assets/193d2175-4060-49f4-9afc-2582757ebcae" />
