Lab is deployed and managed using Ansible. 

Following packages are needed on the controller:

1. Ansible
2. [Vultr plugins](https://docs.ansible.com/ansible/latest/collections/ngine_io/vultr/index.html)
3. [Mikrotik plugins / Network collection](https://galaxy.ansible.com/community/network)
4. [VyOS collection](https://docs.ansible.com/ansible/latest/collections/vyos/vyos/vyos_config_module.html)
5. Paramiko python package
6. jq


Collections can be installed using the command: 

`ansible-galaxy collection install -r Backend/collections/requirements.yml `