# Configuring PfSense
## Command Line:

## GUI:
1. Enter in the IP address of the firewall which has PfSense installed on it (10.0.5.2 in our case)
2. Go through the installation wizard, follow the screenshots below.
3. If after setting up everything and you still can't connect to the internet, type in these commands into CMD as an administrator:
   - `netsh interface ip set dns name="Ethernet" static 8.8.8.8`
   - `netsh interface ip add dns name="Ethernet" 1.1.1.1 index=2`
---

1. General Information
   - Set hostname of the firewall (ex: fw01-divide)
   - Set the domain (ex: divide.local)
   - Set primary DNS server (ex: 8.8.8.8)
<img width="949" height="597" alt="pfsense1" src="https://github.com/user-attachments/assets/1d90cfdc-9341-4399-bce4-51fb8f6557f9" />

2. Static IP Configuration
   - Set IP address (ex: 10.0.17.150)
   - Set the subnet mask (ex: 24)
<img width="488" height="134" alt="pfsense2" src="https://github.com/user-attachments/assets/3d2b2e54-d0eb-4cdd-a6f9-5041887b4613" />

3. RFC1918 Networks
   - Uncheck `Block RFC1918 Private Networks`
<img width="858" height="197" alt="pfsense3" src="https://github.com/user-attachments/assets/2c06dac7-e7d8-4a33-9775-c730a6e94f0e" />

4. Completed System Information
   - This is what a completed PfSense configuration looks like
<img width="477" height="560" alt="pfsense4" src="https://github.com/user-attachments/assets/165bf8f3-af99-4534-9844-b67ee4fa7d82" />
