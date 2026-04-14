# Milestone 3
## DFS SETUP
### Hausekeeping (Hostname & IP & Domain Joining)
DFS02 UI
<img width="782" height="409" alt="image" src="https://github.com/user-attachments/assets/69ef2d73-ad68-4772-8ff2-fe2c6c32459f" />

Hostname:
- Enter in ``2`` to update the hostname of the machine

IP:
- Enter in 8 to setup the Network Settings and select the ID you want to edit
   - Enter in 1 to change the IP, subnet mask and gateway
   - Enter in 2 to change the DNS servers

Stuck?

If you are running into issues trying to join the realm follow these steps:
- Enter in the following commands
   - cd C:\Windows\System32\Sysprep
   - .\sysprep.exe /oobe /generalize /reboot

The system will reboot and you will need to re-enter the setup from above. However, there is no gain or glory without pain and sorrow.