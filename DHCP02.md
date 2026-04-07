# Milestone 2

## DHCP02 Network

* Hostname: **dhcp02-divide**
* IP: **10.0.5.106/24**
* Default Gateway: **10.0.5.2**
* DNS: **10.0.5.5, 10.0.5.6**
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

<img width="711" height="236" alt="image" src="https://github.com/user-attachments/assets/8c0c49c0-df2d-41b7-9697-411f05a531ed" />

**(PUT THE COMMA BETWEEN THE 10.0.5.5, 10.0.5.6 FORGOT TO ADD THAT IN)**

`sudo netplan apply`

### Deployer resolv.conf Setup

**Go to deployer: **

`su - deployer`

`sudo vi /etc/resolv.conf`

<img width="324" height="15" alt="image" src="https://github.com/user-attachments/assets/47adf363-375a-4461-8d56-0430a9589264" />

**Put this in at the bottom**

<img width="553" height="281" alt="image" src="https://github.com/user-attachments/assets/52151e7f-ee59-4bbb-9d6d-f2d148979fc1" />
































