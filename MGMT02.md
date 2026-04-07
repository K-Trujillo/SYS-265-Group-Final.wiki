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

1. sudo apt update
2. sudo apt install ansible -y

Then I checked the version

3. ansible --version

4. sudo mkdir -p /etc/ansible
5. sudo nano /etc/ansible/hosts

(This is what is in the file)
```
[dhcp_servers]
dhcp01-divide ansible_host=10.0.5.105 
dhcp02-divide ansible_host=10.0.5.106 
```
6. sudo nano test-playbook.yml
```
---
- name: Test playbook
  hosts: dhcp_servers
  tasks:
    - name: Ping all nodes
      ansible.bulitin.ping:
```

### ### TEST!

Before you set up the playbook make sure you can ping & SSH into both DCHP's 1&2

On MGMT02 Run:

1. ssh-keygen -t ed25519 -C "ansible"
2. Above for set 1 leave any thing it asks BLANK
3. check is worked with (ls `/.ssh/)
4. run (ssh-copy-id champuser@10.0.5.105 and then do it for 106 as well)
5. Run the playbook!

If this is a success then continue, otherwise troubleshoot

<img width="947" height="275" alt="savers" src="https://github.com/user-attachments/assets/a105cb12-2bf1-4af4-a389-2b3bcc10279f" />
