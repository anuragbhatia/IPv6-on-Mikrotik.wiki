Gateway Router is running VyOS and it's supposed to following functions:

1. Sit between internet & lab private network and offer access to attendees via port forwarding to private management IPs of the routers. 
2. Run BGP with the routers connected to it in topology and cross validate lab setup. 
3. Run BGP with public address space with cloud provider (Vulr for now).
4. Offer VPN connectivity for management (if needed).
5. Allow basic services like NTP etc to work for clients & do source NAT. 


Mikrotik is not used here because we are running free license & it is capped at 1Mbps. That might become a bottleneck with management traffic for 60 routers behind it. 