# Welcome to the DFS1 Wiki!

Before you touch this VM do the following:

1. Make sure that it is on the correct network adapter
2. Create PTR/A records so that it is easier for this system to join the domain

## Steps

### Do this before you do anything on the VM

Head to the commandline and run these commands

cd C:\Windows\System32\Sysprep
.\sysprep.exe /oobe /generalize /reboot

It should Reboot the VM and then you can being. The reason why you should do this prior is because the SID is the same as other VMs since this system is cloned. Running these commands will change the SID which will allow you to join the domain, but it will also wipe everything you have done. So this is why you do this prior to any major steps. Now you can begin

### These are the current steps taken on this VM:

1. Change the hostname
2. Change Network settings (Set IP, Default Gateway, DNS Server, and Subnet Masks)
3. Set the Domain

