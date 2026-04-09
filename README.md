# EIGRP

## Description 
This project demonstrates the EIGRP(Enhanced Interior Geteway Router Protocol) and routers dynamically exchange routing information within a network.
EIGRP is an advanced internal routing protocol that helps the network determine the fastest paths, reduces routing errors, and improves overall network efficiency.
the project covers router setup, enabling the protocol, verifying connectivity and ensuring all routers have seccessfully exchanged routing information.

## Tools Used
. Cisco Packet Tracer
. CLi Commends(Router eigrp, network, show ip route, ping)

## What i did 
1- Connected all and switches according to the network scenario
2- Assigned proper ip addresses to each interface
3- Enabled *EIGEP* on all routers 
4- Verified connectivity between devices using *Ping* and checked routing tables with *show ip route*
5- Captured screenshots to document each step.

## Steps
### Before EIGRP Configuration 
- Router 1: No EIGRP / Manual Routing
  <img width="1919" height="1023" alt="Screenshot 2026-04-09 025103" src="https://github.com/user-attachments/assets/ec5b3c71-583e-457f-97b5-cda9ba889bbe" />

### EIGRP Configruration on Router 1 
- Configured EIGRP via CLi
  <img width="866" height="888" alt="Screenshot 2026-04-09 025321" src="https://github.com/user-attachments/assets/486bf79a-be7e-464c-bfd7-c85c52aade3b" />

### EIGRP Configruration on Router 2
- Configured EIGRP via CLi
  <img width="871" height="890" alt="Screenshot 2026-04-09 031503" src="https://github.com/user-attachments/assets/e184e1f0-ba42-4a78-bd80-30897792eae2" />

### After EIGRP Configruation 
- Network fully connected, routers learned all routes
  <img width="1919" height="1016" alt="Screenshot 2026-04-09 025638" src="https://github.com/user-attachments/assets/a1ef754a-9ba3-4afe-a2e9-1ae10b324e4f" />

### Ping Test 
- Verified connectivity between devices
  <img width="870" height="880" alt="Screenshot 2026-04-09 025936" src="https://github.com/user-attachments/assets/a714a381-e624-4b00-865a-86461581a254" />

### Web Browser output 
- Checked routing info from web interface
  <img width="872" height="887" alt="Screenshot 2026-04-09 030016" src="https://github.com/user-attachments/assets/ee302429-c583-4d71-8e75-9ca54fbeefae" />
  <img width="874" height="883" alt="Screenshot 2026-04-09 032002" src="https://github.com/user-attachments/assets/f3480217-d35e-4035-a23d-ba7921d34f76" />

## Result 
- All routers successfully exchanged routing information.
- The network is fully operational, and all devices can communicate with each other.
- All results are documented in screenshots.

## Nots
This project demonstrates the importance of *EIGRP* in dynamic routing and efficient network management, eliminating the need for manual route configuration. 






