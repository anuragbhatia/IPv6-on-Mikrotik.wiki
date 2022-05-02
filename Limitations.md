This is to document the setup limitations we encountered while setting up this infrastructure. 

<br>

### Vultr Private networks and addressing
[ngine_io.vultr.vultr_network](https://docs.ansible.com/ansible/latest/collections/ngine_io/vultr/vultr_network_module.html#ansible-collections-ngine-io-vultr-vultr-network-module) has a requirement to cidr range to be used on private network even when the private network feature is simply layer 2. We are using /31 for our point to point links but it mandates minimum of /29 and hence we went for random IP range to just pass the plugin requirement to create the networks while in reality we use /31s as per plan. 

<br>

### Limitation of Vultr ansible plugin to attach to private network
[ngine_io.vultr.vultr_server](https://docs.ansible.com/ansible/latest/collections/ngine_io/vultr/vultr_server_module.html#ansible-collections-ngine-io-vultr-vultr-server-module) plugin has option to enable private network but no way to specific which specific private network to connect to. We [opened this case](https://github.com/ngine-io/ansible-collection-vultr/issues/19) on the Github repo of that respective plugin but since actual [API documents the requirement](https://www.vultr.com/api/#operation/attach-instance-network) and thus we went ahead in putting a [shell script](https://github.com/anuragbhatia/INNOG-IPv6-Mikrotik-workshop/blob/main/Playbooks/Networks/private-network-manage.sh) to use this API & we provide variables during the run time of the script. That way we still control things via Ansible via shell module. It can be improved further a bit to keep a track of return values of the post request.  