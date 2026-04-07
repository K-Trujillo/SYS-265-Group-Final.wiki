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
