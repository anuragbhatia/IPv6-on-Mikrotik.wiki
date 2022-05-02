Typical customer links will be as: 

![Provider router](https://docs.google.com/drawings/d/e/2PACX-1vTGhGK1-eBrvf09TsrCj6howbZ8t3G21BOtpIPB5fIqsRvgYYo7MKpfTXZDzPM2x1PQVkCbAEQ18Wu7/pub?w=575&h=213)

Each provider router has following three standard interfaces:
1. ether1 - Public facing interface (disabled to block outside access by default)
2. ether2 - Mgmt interface. It is used for various things like access of router itself by attendees & instructors as well as radius communication
3. ether3 - Connectivity to respective provider router. Thus CPE1 connects to R1, CPE2 connects to R2 etc. 