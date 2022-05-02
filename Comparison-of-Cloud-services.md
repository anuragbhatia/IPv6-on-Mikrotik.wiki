As course of planning this workshop, we explored several cloud providers. 
Here's a comparison of what worked and what did not work out for us. 

<br>

| Provider Name  | API access | Layer 2 Network |
| ------------- | ----------- | --------------- |
| Hetzner       | Yes         | No. Only layer 3 and no IPv6 support | 
| Scaleway      | Yes         | Yes but unable to run a Mikrotik CHR image | 
| OVH           | Yes         | Claims available but did not work out in our test | 
| Vultr         | Yes         | Yes |


Note: Vultr does has a limitation of 5 private networks only per location and that has to be manually increased by requesting them.