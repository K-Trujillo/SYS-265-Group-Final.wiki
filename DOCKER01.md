# Final Project (Final Milestone)

## Network Overview 

* Network Device: **LAN**
* IP Address: **10.0.5.12**
* Default Gateway: **10.0.5.2**
* Domain Name Systems: **10.0.5.5, 10.0.5.6**

## Hostname & Users

Hostname: **docker01-divide**
Users: **champuser, divide**


### Docker Setup  

Set to Lan Network

<img width="398" height="28" alt="image" src="https://github.com/user-attachments/assets/ad9eb07b-1473-4c85-af8e-1ef63eaba893" />

Boot up Docker

<img width="213" height="33" alt="image" src="https://github.com/user-attachments/assets/4f49c9c4-58a7-49fa-b0ba-119eb49f2338" />

**New Sudo User and Root Setup**

`sudo useradd -m divide && sudo passwd divide`

`sudo usermod -aG sudo divide`

`sudo passwd root`

**Hostname Change**

`sudo hostnamectl set-hostname docker01-divide`

**User and Hostname Success 😃 **

<img width="143" height="67" alt="image" src="https://github.com/user-attachments/assets/f2bbe9ca-9b71-432b-90a1-dcf73c244238" />

**Configure Network Settings w/ Netplan**

`sudo nano /etc/netplan/00-installer-config.yaml.`

<img width="677" height="195" alt="image" src="https://github.com/user-attachments/assets/e0cac158-502f-4fee-b88b-3aa68482cc0e" />

`sudo netplan apply`

**UH-OH 😱 let's fix this**

<img width="960" height="141" alt="image" src="https://github.com/user-attachments/assets/35406145-0923-4984-baf9-6bdb44b55dc8" />

`sudo chmod 600 /etc/netplan/00-installer-config.yaml`

`sudo netplan apply`

`ip a`

**Success 👍**

<img width="625" height="205" alt="image" src="https://github.com/user-attachments/assets/a34bca72-ae6c-4c70-90a4-8d1b40e6d5a1" />

`sudo nano /etc/hosts`

<img width="549" height="157" alt="image" src="https://github.com/user-attachments/assets/cc761df5-f2e4-40fd-bb1f-ba2790d90dfe" />

**Update cloud.cfg to save the new hostname**

<img width="719" height="217" alt="image" src="https://github.com/user-attachments/assets/f3b386b5-cc85-4f05-9967-f55afe0ea029" />

**Disable remote root SSH**

<img width="786" height="381" alt="image" src="https://github.com/user-attachments/assets/27427189-1e45-44a9-9f32-0f987cbba3f2" />

* `sudo systemctl restart ssh`

* `sudo systemctl enable ssh`

* `sudo systemctl start ssh`

* `sudo systemctl status ssh`

* `sudo systemctl restart ssh`

<img width="683" height="320" alt="image" src="https://github.com/user-attachments/assets/d8b39523-128f-42c2-bce2-51d4fbbc1706" />

**Thank you, Sebastian, for making the DNS record for docker01-divide on mgmt01-divide 😀**

<img width="1252" height="541" alt="image" src="https://github.com/user-attachments/assets/775edde7-4254-4bdd-bc1e-1001eb815ddc" />

### Joining Docker to Domain

`sudo apt-get update`

`sudo apt install realmd`

`realm discover divide.local`

<img width="399" height="184" alt="image" src="https://github.com/user-attachments/assets/eb551816-3787-4677-8303-03605aa76e86" />

`sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`

`sudo realm join divide.local`

`realm list`

**Success 🥳**

<img width="397" height="273" alt="image" src="https://github.com/user-attachments/assets/d31624e1-0f17-404f-9400-2deff196fb1e" />
































