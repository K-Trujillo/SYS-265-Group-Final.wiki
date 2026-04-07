# MGMT02

IP: 10.0.5.200/24

Things that were done to this VM:

* Created a new user & gave it administrator privilages
* Set up the netplan which is here below
<img width="299" height="408" alt="saved" src="https://github.com/user-attachments/assets/8dab84bb-a0b1-4542-9a60-bcee49ebb141" />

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
