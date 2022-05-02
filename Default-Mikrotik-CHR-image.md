Mikrotik CHR Image Deployment 

Version: 6.48.1 <br />
Download URL: https://download.mikrotik.com/routeros/6.48.1/chr-6.48.1.img.zip


Changes needed in default image: 
1. Lockdown all services except Winbox, SSH and HTTP
2. Setup time zone to India - GMT + 5.5
3. Setup NTP client for time sync up
4. Enable IPv6 package
5. Add provisioning account along with SSH public key 
6. Set MTU to 1450 for p2p links as per [Vultr documentation](https://www.vultr.com/docs/configuring-private-network)

<br>

Once this image is used to bring up routers, following changes are pushed via Ansible
1. Set hostname (identity) of the router.
2. Set IPv4 and IPv6 for the management interface. 
3. Set user accounts for instructors + attendee. 