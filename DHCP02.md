# Milestone 2

## DHCP02 Network

* Hostname: **dhcp02-divide**
* IP: **172.16.1.11/24**
* Default Gateway: **172.16.1.2**
* DNS: **172.16.1.12, 172.16.1.13**
* Domain: **divide.local**

### Network Setup

<img width="399" height="23" alt="image" src="https://github.com/user-attachments/assets/cb0e8a99-1685-41ec-88e0-8219af396832" />

**Boot up the VM**

### Hostname

**Change the hostname**

`sudo hostnamectl set-hostname dhcp02-divide`

`sudo nano /etc/hosts`

<img width="563" height="125" alt="image" src="https://github.com/user-attachments/assets/8ffc6056-d068-4b56-82ef-07d3482028f1" />

`hostnamectl`

<img width="401" height="199" alt="image" src="https://github.com/user-attachments/assets/4b9c45d9-4d60-4744-bf5a-916d4081c795" />

`sudo reboot`

### Sudo User

`sudo adduser divide-dhcp2`

<img width="329" height="17" alt="image" src="https://github.com/user-attachments/assets/7e807289-708c-4014-94f6-94a524f11c86" />

`sudo usermod -aG sudo divide-dhcp2`

<img width="214" height="13" alt="image" src="https://github.com/user-attachments/assets/7a933a7a-36f3-4fcd-8d37-50992ba744ac" />

`su - divide-dhcp2`

<img width="445" height="84" alt="image" src="https://github.com/user-attachments/assets/1711c90d-01bc-422a-98a5-148eb1ae80df" />

### Netplan Setup

`sudo nano /etc/netplan/50-cloud-init.yaml.`

<img width="643" height="205" alt="image" src="https://github.com/user-attachments/assets/451c39d7-f2ea-4403-be7e-4eb5644a0df2" />

`sudo netplan apply`

<img width="614" height="181" alt="image" src="https://github.com/user-attachments/assets/bd6dbb33-dcac-4429-8dda-e0c6dda5fbdd" />

**Go back to:**

`sudo nano /etc/hosts`

<img width="543" height="46" alt="image" src="https://github.com/user-attachments/assets/cdb84fca-aaa1-473b-8f59-617f3c2a2fa1" />

### Deployer User

`sudo useradd deployer`

`sudo usermod -aG sudo deployer`

`su - deployer`

<img width="441" height="88" alt="image" src="https://github.com/user-attachments/assets/6d05926f-7f74-40f8-a636-b3bb10a201d8" />

sudo nano /etc/sudoers.d/divide

<img width="395" height="16" alt="image" src="https://github.com/user-attachments/assets/ce36a61c-2212-4319-a260-44ea08e9e500" />

**Add this:**

<img width="574" height="75" alt="image" src="https://github.com/user-attachments/assets/c517d1c2-968a-4838-ad0d-f079097140d1" />

`sudo cat /etc/sudoers.d/divide`

<img width="365" height="52" alt="image" src="https://github.com/user-attachments/assets/08b5a2f2-80a5-4096-9286-ce7ed1b558e0" />

### Update Netplan

`sudo nano /etc/netplan/50-cloud-init.yaml.`

<img width="576" height="273" alt="image" src="https://github.com/user-attachments/assets/79b977da-1d0e-4bcc-8557-622a40824888" />

**(PUT THE COMMA BETWEEN THE 10.0.5.5, 10.0.5.6 FORGOT TO ADD THAT IN)**

`sudo netplan apply`

### Deployer resolv.conf Setup

**Go to deployer: **

`su - deployer`

`sudo vi /etc/resolv.conf`

<img width="324" height="15" alt="image" src="https://github.com/user-attachments/assets/47adf363-375a-4461-8d56-0430a9589264" />

**Put this in at the bottom**

<img width="553" height="281" alt="image" src="https://github.com/user-attachments/assets/52151e7f-ee59-4bbb-9d6d-f2d148979fc1" />

## Setting up Redundant DHCP

Install the DHCP Server

<img width="433" height="26" alt="image" src="https://github.com/user-attachments/assets/6f634871-0acf-4f26-9a02-566e22685f90" />

`sudo nano /etc/dhcp/dhcpd.conf`

<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/b492902f-d616-47e6-bda9-b015608cbe2b" />

`systemctl status isc-dhcp-server`

<img width="702" height="153" alt="image" src="https://github.com/user-attachments/assets/84bf0a14-64aa-40e6-86e7-402edbe8fa81" />

**Go to WKS01**

**Control Panel**

**Network Sharing Center**

<img width="296" height="339" alt="image" src="https://github.com/user-attachments/assets/bb4bd653-00a0-4e41-b7c6-1acfda2e5c27" />

**Go to Powershll and type:**

`Get-NetAdapter`

<img width="241" height="25" alt="image" src="https://github.com/user-attachments/assets/e5363a9f-4623-4fb4-9502-7a8e9bd7900a" />

`Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled`

<img width="369" height="19" alt="image" src="https://github.com/user-attachments/assets/49d5312f-239d-4034-a6a1-e03de52ba9fd" />

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses`

<img width="472" height="17" alt="image" src="https://github.com/user-attachments/assets/78b8b18a-c440-4b18-98b4-e77fe0a96f55" />

`ipconfig /release`

<img width="274" height="17" alt="image" src="https://github.com/user-attachments/assets/71eef545-6e1f-442a-a976-6cf8e76dff8a" />

`ipconfig /renew`

<img width="256" height="21" alt="image" src="https://github.com/user-attachments/assets/c8a683a4-0a37-4678-9f21-2ca19b50405e" />

`ipconfig /all`

<img width="289" height="27" alt="image" src="https://github.com/user-attachments/assets/433858dc-bb96-4b52-832a-75bffbd76177" />

**It Works!**

<img width="666" height="501" alt="image" src="https://github.com/user-attachments/assets/1b0369aa-7e83-4d76-84bc-f2850b568d80" />

## Testing Redundant DHCP

**On DHCP02**

`sudo systemctl stop isc-dhcp-server`

<img width="426" height="24" alt="image" src="https://github.com/user-attachments/assets/b8d02615-ee98-450b-a457-20448d3b8157" />

sudo systemctl stop isc-dhcp-server

<img width="956" height="241" alt="image" src="https://github.com/user-attachments/assets/3d4a95e0-a49c-45da-b514-7352b81eb80e" />

**On DHCP01**

`sudo systemctl restart isc-dhcp-server`

`sudo systemctl enable isc-dhcp-server`

<img width="735" height="342" alt="image" src="https://github.com/user-attachments/assets/b47dc4cb-9f00-4f61-808b-a010b607bce2" />

**On WK2**

`ipconfig /release`

`ipconfig /renew`

<img width="330" height="330" alt="image" src="https://github.com/user-attachments/assets/26a2e3e0-cf72-4975-bd68-6c083f434868" />

`ipconfig /all`

<img width="330" height="330" alt="image" src="https://github.com/user-attachments/assets/f0fddc11-3c91-4f93-91da-25eb2698cbea" />





















































