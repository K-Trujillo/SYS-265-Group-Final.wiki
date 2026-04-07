# MGMT02

IP: 10.0.5.200/24

Things that were done to this VM:

* Created a new user & gave it administrator privilages
* Set up the netplan which is here below
<img width="364" height="439" alt="sss" src="https://github.com/user-attachments/assets/a853f2e9-8c1f-4580-8b0d-35d4783dbc09" />

Incase the image has issues loading:

```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:   # change if your interface name is different (e.g., ens33, enp0s3)
      dhcp4: no
      addresses:
        - 10.0.5.200/24
      nameservers:
        search:
          - divide.local
        addresses:
          - 10.0.5.5
          - 10.0.5.6
      routes:
        - to: default
          via: 10.0.5.2

```

* Changed the hostname
* Switched to MGMT01 and added MGMT02 to A/PTR records

Testing Pinging for connectivity

<img width="506" height="159" alt="saveds" src="https://github.com/user-attachments/assets/40a21464-bdba-4cae-924d-225c7ee52a97" />

It works!

## Now we are going to set up ansible on MGMT02

sudo apt update
sudo apt install ansible -y

Then I checked the version

ansible --version

sudo mkdir -p /etc/ansible
sudo nano /etc/ansible/hosts

(This is what is in the file)

[dhcp_servers]
dhcp01-divide ansible_host=10.0.5.105 ansible_user=champuser
dhcp02-divide ansible_host=10.0.5.106 ansible_user=champuser

