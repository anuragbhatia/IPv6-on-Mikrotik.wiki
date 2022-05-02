| BGP Community | Purpose |
|---------------|---------|
| YourASN:100   | Tag Downstream |
| YourASN:200   | Tag Peers |
| YourASN:300   | Tag Upstream |

**Note:** In the above table _YourASN_ needs to be replaced by the ASN of your router. i.e. if you're working on R5 your BGP community for downstream would be 65105:100, OR if you're working on R6 your BGP community for downstream would be 65106:100 & so on.

Please refer to [BGP ASN & Prefix Origin](BGP-ASN-&-Origin-Prefix) for complete list of ASNs allocated for all BGP routers in the Lab.