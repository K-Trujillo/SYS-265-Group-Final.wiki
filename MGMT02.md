# MGMT02

IP: 172.16.1.200/24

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

## Update

This is one of the deliverables: 

3. Ansible Interactive
MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.

So I worked on this! (Seb)

After setting up util and docker which are the only other two linux VMs, I made sure I was able to ping them from mgmt02.

Once this is successful you can begin on working towards adding them to the playbook.

The first thing I did was copy the ssh id so that the command ran for champuser on all systems:

<img width="974" height="669" alt="ss2" src="https://github.com/user-attachments/assets/b80fb84d-6b0d-4248-ab6e-9f9c1f41c830" />

Then I just added a section ansible hosts to mention all linux VMs with their host names and user:

<img width="529" height="246" alt="ss3" src="https://github.com/user-attachments/assets/c767504c-7502-4039-83c5-1812483ed733" />

Then I went to the playbook and changed it from dhcp_servers to linux. This is the before below

<img width="352" height="229" alt="ss4" src="https://github.com/user-attachments/assets/483cc348-d11c-4202-b743-43efbd7a27ed" />

This is the after

<img width="339" height="208" alt="ss5" src="https://github.com/user-attachments/assets/748ed951-ba86-4026-a9c0-96c9c5e1cde5" />

After this I ran the playbook and it was successful!

<img width="963" height="490" alt="ss6" src="https://github.com/user-attachments/assets/4f517f1b-eb19-440c-ab8a-5f0262966618" />



