Typical provider links will be as: 

![Provider router](https://docs.google.com/drawings/d/e/2PACX-1vThjf1tlUVUrPBHUX7SGJV5ZoTAjhyCFMYKVwAcom4SMdCPuPscV6NNJ2_FYRfKpYFaxwN9z69AZ-eB/pub?w=960&h=720)

Each provider router has following three standard interfaces:
1. ether1 - Public facing interface (disabled to block outside access by default)
2. ether2 - Mgmt interface. It is used for various things like access of router itself by attendees & instructors as well as radius communication
3. ether3 - Connectivity to respective CPE. Thus R1 connects to CPE1, R2 connects to CPE2 etc. 