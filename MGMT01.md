# Milestone 1

## Management01 Setup

### Network Overview
* IP Address: **172.16.1.14**
* Subnetmask: **255.255.255.0**
* Default Gateway: **172.16.1.2**
* Preferred DNS Server: **172.16.1.12**
* Alternate DNS Server: **172.16.1.13**
* Domain: **divide.local**

### Network Setup

Go to the Network and Sharing Center Application

* Click Ethernet

<img width="783" height="591" alt="image" src="https://github.com/user-attachments/assets/41f93efc-fa9c-416c-ad39-a881547857ce" />

* Click Properties

<img width="362" height="450" alt="image" src="https://github.com/user-attachments/assets/708063b4-ae10-43b6-a47a-f132d91f402f" />

Go to IPv4 

* Click Properties

<img width="364" height="469" alt="image" src="https://github.com/user-attachments/assets/97b4ef16-1cd9-47b0-a069-1db7d7f6079f" />

Assign The IPs

<img width="401" height="452" alt="image" src="https://github.com/user-attachments/assets/80075ac9-18c1-4783-a254-7fecbe7e4ac4" />

### User Setup

Go to **lusrmgr.msc**

<img width="275" height="54" alt="image" src="https://github.com/user-attachments/assets/4ee838f6-6c63-4726-9d17-670e8146c34d" />

Go to Users

* Right-click and click ****New User****

<img width="706" height="402" alt="image" src="https://github.com/user-attachments/assets/b4428fd8-bef2-4c5d-a73d-ead396433141" />

Create a Non-admin user and an Admin user

<img width="199" height="40" alt="image" src="https://github.com/user-attachments/assets/b2dff1e8-1227-4e03-8b62-5c7ff74f9ac0" />

****Make sure the password never expires, and don't change the password upon login****

Add the ****Administrative user**** to the ****Administrators Group****

<img width="696" height="530" alt="image" src="https://github.com/user-attachments/assets/831e1637-3cf9-4354-a9d8-e792e26ee2cb" />

Verify that the **Users** are also in the **Users Group**

<img width="667" height="502" alt="image" src="https://github.com/user-attachments/assets/eb15b751-8689-45a7-8141-b4f7f605c0fa" />

### AD Setup With Server Manager 

Go to **Server Manager**

* Click Manage

* Click Add Roles And Features

<img width="1280" height="757" alt="image" src="https://github.com/user-attachments/assets/038cc60d-d3c1-43b3-86d3-d0499341c463" />

* Click Install

<img width="783" height="563" alt="image" src="https://github.com/user-attachments/assets/69d98071-a57e-4d7e-b1f6-07798b4b8a66" />

Go to Settings

Scroll to About

<img width="798" height="632" alt="image" src="https://github.com/user-attachments/assets/60db238a-0d59-4989-b2ca-45f222aaac6e" />

Click Advanced System Settings

<img width="179" height="34" alt="image" src="https://github.com/user-attachments/assets/74c2d813-3505-451d-8711-7cd9a1d59e9a" />

Go to here 

<img width="403" height="467" alt="image" src="https://github.com/user-attachments/assets/2d70345b-2cdb-4806-a1f5-62a40a07ddf4" />

Join the Domain

<img width="403" height="467" alt="image" src="https://github.com/user-attachments/assets/76c06048-a53c-4c8b-b7cb-ec0c77685cab" />

Go back to **Server Manager**

Run as Administrator

Go to **Manage**

Look up **dc01-(yourname)**

Select it

Put it into Selected Computers

<img width="1282" height="799" alt="image" src="https://github.com/user-attachments/assets/27849923-61fd-4bfd-a9a9-8137a97ae817" />

* Click OK

Go to **All Servers**

<img width="1281" height="459" alt="image" src="https://github.com/user-attachments/assets/01bd6764-06ad-497f-9b8c-af328fe9f179" />

Go to Active Directory Users and Computers

<img width="753" height="529" alt="image" src="https://github.com/user-attachments/assets/f2bd7421-cb42-4555-97a6-afae63ae87a0" />

Go back to DNS Manager in The DC01-Divide

Go to Reverse Lookup Zones

Select **New Zone**

Put this into the **Network ID**

<img width="893" height="525" alt="image" src="https://github.com/user-attachments/assets/80e32ca6-f510-4a4d-bc8f-eddfb9f0c847" />

Go to **Forward Lookup Zones** in the **divide.local folder**

<img width="752" height="524" alt="image" src="https://github.com/user-attachments/assets/aa7db2ad-1784-46cf-a3cc-946389ff199f" />

Go to **Reverse Lookup Zones**

<img width="760" height="302" alt="image" src="https://github.com/user-attachments/assets/f9b68f24-0721-466b-8b7d-c2790b917b35" />

<img width="770" height="584" alt="image" src="https://github.com/user-attachments/assets/dc01df8e-2fcc-4625-9dbf-5ab06d4cd427" />
























































