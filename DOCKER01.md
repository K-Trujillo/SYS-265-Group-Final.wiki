# Final Project (Final Milestone)

## Network Overview 

* Network Device: **LAN**
* IP Address: **172.16.1.5**
* Default Gateway: **172.16.1.2**
* Domain Name Systems: **172.16.1.12, 172.16.1.13**

## Hostname & Users

* Hostname: **docker01-divide**
* Users: **champuser, divide**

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

**SSH Test from mgmt01-divide to docker01-divide**

<img width="720" height="601" alt="image" src="https://github.com/user-attachments/assets/0d84dc68-dd43-4ac7-b945-13552bf03f5e" />

### Installing Docker on Docker01

* `sudo apt update.`
* `sudo apt install ca-certificates curl gnupg.`
* `sudo install -m 0755 -d /etc/apt/keyrings.`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
* `sudo chmod a+r /etc/apt/keyrings/docker.gpg`
* `sudo apt update.`
* `apt-cache policy docker-ce.`
* `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

**Right here, this had failed, so I needed to fix this: **

Run these commands:

**Clean up broken Docker setup**

* `sudo rm -f /etc/apt/sources.list.d/docker.list.`
* `sudo rm -f /etc/apt/keyrings/docker.gpg`

**Recreate keyring folder**

* `sudo install -m 0755 -d /etc/apt/keyrings.`

**Add Docker GPG key (IMPORTANT)**

* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`

Then:

* `sudo chmod a+r /etc/apt/keyrings/docker.gpg`

**Add Docker repository (THIS is what you were missing)**

* `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

**Update package list**

* `sudo apt update.`

**Install Docker**

* `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

**Successful Fix 😄**

**Check Docker Status**

* `sudo systemctl status docker.`

<img width="959" height="284" alt="image" src="https://github.com/user-attachments/assets/0e4095ec-fbc1-4486-b2c4-c488c3ea6929" />

**Sudo Docker Version**

<img width="392" height="350" alt="image" src="https://github.com/user-attachments/assets/c6ef4182-37ee-422e-89a3-4ebb564b545b" />

**Let's run a Hello-World check from Docker**

`sudo docker run hello-world.`

<img width="565" height="361" alt="image" src="https://github.com/user-attachments/assets/bf11374d-c964-4214-8dbb-e62160603523" />

### Installing Docker Compose

**The following command downloads the release and saves the executable to /usr/local/bin/docker-compose, making it globally accessible:**

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

**Set executable permissions for the docker-compose command:**

`sudo chmod +x /usr/local/bin/docker-compose`

**Verify the installation:**

`docker-compose --version`

**Outputs:**

<img width="960" height="154" alt="image" src="https://github.com/user-attachments/assets/52d878ce-7fe5-4113-a2e0-870f47e6f51a" />

Testing Archlinux with a Hello Message

`docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"`

<img width="960" height="280" alt="image" src="https://github.com/user-attachments/assets/2561fae4-83fe-4a50-855d-bee0ec6b2592" />

**At first, the command didn't work until we put sudo in front of it, so we will need to put our user into the Docker group with this command**

**Type this:**

* `sudo usermod -aG docker $USER`
* `newgrp docker`
* `docker run --rm archlinux:latest echo "HELLO SYS265 SNOW DAYS"`

**It Worked 👍**

<img width="569" height="74" alt="image" src="https://github.com/user-attachments/assets/ae38d504-6ad5-4127-86ca-f4bae5db106c" />

**List the Docker images**

<img width="962" height="80" alt="image" src="https://github.com/user-attachments/assets/de111daf-1378-4f20-b45c-6a549d4741b5" />

### Docker Arch Linux Container 

**Print out the current version of Ubuntu on docker01**

`cat /etc/lsb-release `

**Print out the current version of docker01's linux kernel**

`echo "Current Kernal is: $(uname -a)" `

**Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.**

**Print out the kernel being used by the Ubuntu container.**

`sudo docker run -it archlinux /bin/uname -a`

**All of this looks like:**

<img width="937" height="166" alt="image" src="https://github.com/user-attachments/assets/69f100af-d60c-40cb-aa0a-0630d73b2c39" />

### Docker Web Application

**The following command will pull down the image, application and dependencies associated with a simple python web application.**

`sudo docker run -d -P docker/getting-started`

<img width="562" height="194" alt="image" src="https://github.com/user-attachments/assets/9b2b5879-af67-4064-8796-aabb98399815" />

### Docker Networking

`sudo docker ps`

**We will call this PortX and it Looks like:**

<img width="957" height="49" alt="image" src="https://github.com/user-attachments/assets/790f935d-97f5-40b4-8e72-1777ea936a7c" />

Docker has configured packet forwarding on the host operating system. Any traffic sent to the specified host port (PortX/tcp) is forwarded to the containerized application listening on port 80/tcp. You must allow the dynamically assigned host port, 32768/tcp in this case as shown in `docker ps`, through firewalld to ensure external access.

###  Allow Port 32768

**So, back on DOCKER01 VM, execute the following commands:**

`sudo ufw allow 32768/tcp`

**Check UFW Status**

`sudo ufw status`

**Enable UFW (if not already enabled)**

`sudo ufw enable`

**Check if Port is Allowed**

`sudo ufw status | grep 32768`

**Looks like:**

<img width="345" height="169" alt="image" src="https://github.com/user-attachments/assets/6d2df6b9-cce7-49d2-bc7c-d702df27f6f6" />

**Differences between firewalld and ufw:**

<img width="550" height="676" alt="image" src="https://github.com/user-attachments/assets/a93f8a80-4e1e-4f4c-b5ff-b4a6d5e61c73" />

**Go to MGMT01**

**This shows a browsing session between mgmt01 and docker01 on the port shown in the docker ps**

<img width="956" height="813" alt="image" src="https://github.com/user-attachments/assets/1dd486a0-cc1f-475a-98c5-d99050368550" />

**stop the testapp and ssh back to docker01 via mgmt01:**

* `sudo docker ps`
* `sudo docker stop jovial_cori`
* `sudo docker ps`

<img width="732" height="229" alt="image" src="https://github.com/user-attachments/assets/faba39f4-2b48-44ff-bf02-cba3a508f17c" />

### Docker Web Stack Setup

**STEP 1 — SSH into your Docker VM**

`ssh divide@10.0.5.12`

**STEP 2 — Create your project folder**

* `mkdir web-stack`
* `cd web-stack`

<img width="290" height="78" alt="image" src="https://github.com/user-attachments/assets/8876d134-13f8-42f8-9b97-3cc7a5ef3ecd" />

**STEP 3 — Create the docker-compose file**

`nano docker-compose.yml`

**Put this into the yml file**

<img width="736" height="240" alt="image" src="https://github.com/user-attachments/assets/1d1d196f-f395-44d3-a8a6-0456bf03e4ef" />

**STEP 5 — Save the file**

* **CTRL + X**
* **Press Y**
* **Press ENTER**

**STEP 6 — Run your containers**

`docker compose up -d`

<img width="947" height="92" alt="image" src="https://github.com/user-attachments/assets/746a2722-04c4-4e1b-b502-adb539bccc3c" />

**This will:**
* Download nginx + apache
* Start both containers

<img width="949" height="85" alt="image" src="https://github.com/user-attachments/assets/49498cce-45f0-4d49-ab9c-c09fdf359d34" />

**STEP 7 — Verify they’re running**

`docker ps`

<img width="875" height="80" alt="image" src="https://github.com/user-attachments/assets/b86375d2-bb01-4ded-beed-3a2357e513e3" />

**STEP 9 — Show it in Portainer**

**Go to:**

* **http://10.0.5.12:9000**

* Click Containers
* You’ll see both running

**(Had to run a command to get the Portainer, my bad.)**

**Step 9.1 - Portainer Fix **

`docker run -d -p 9000:9000 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest`

<img width="945" height="205" alt="image" src="https://github.com/user-attachments/assets/46a9258b-e891-4676-a86f-f8a1e04fdbff" />

**Run:**

`docker ps`

<img width="944" height="154" alt="image" src="https://github.com/user-attachments/assets/c2c793f1-4f69-473d-a642-26b92cff1115" />

**Now go to:**

* **http://10.0.5.12:9000**

<img width="959" height="568" alt="image" src="https://github.com/user-attachments/assets/b3ce18cd-a9d3-4d1c-90a6-c08074c8e13d" />

**Step 10 - Create Login**

* User: **Admin**
* Password: **DivideProject123**

**Then click:**
* Create user

**Step 11 - Choose Environment**

<img width="714" height="434" alt="image" src="https://github.com/user-attachments/assets/06a4d55b-97cf-4886-a358-03775e4a6896" />

Then do this 

<img width="503" height="452" alt="image" src="https://github.com/user-attachments/assets/2ffe1738-efd7-4db5-b59f-020cd16dbbda" />

**Go to the Home Page**

Click:
* **docker01-divide**

Then click its banner:

<img width="956" height="460" alt="image" src="https://github.com/user-attachments/assets/f1651f09-2bd7-4734-9141-97b67805013b" />

**Go to Stack:**

<img width="372" height="50" alt="image" src="https://github.com/user-attachments/assets/688e1602-1b92-4b15-80d5-5620ff3473ad" />

Click:
* **Webstack**

<img width="757" height="53" alt="image" src="https://github.com/user-attachments/assets/af71d5e8-9845-46a9-95f7-b974bc3b759a" />

**Now you can see your running containers**

<img width="760" height="161" alt="image" src="https://github.com/user-attachments/assets/cb9eed53-6899-4a85-9748-d236e1d7f5e2" />

### What Our Portainer Does

**Here we deployed two containers, NGINX and Apache, using Docker Compose on a single VM. I can manage them through Portainer, and both services are accessible through different ports.**











































































 







































