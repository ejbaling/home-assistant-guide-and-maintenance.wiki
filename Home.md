## Ansible
* Proxmox server: 100 (ubuntu-server)

![image](https://github.com/ejbaling/home-assistant-guide-and-maintenance/assets/3113782/d74fd815-675d-445c-80a7-d67b45a1de52)
* Configuration file: emmanuel@ubuntu-server:~/ansible$ sudo nano inventory.yaml
* emmanuel@ubuntu-server:~/ansible$ ansible auckland -i inventory.yaml -m command -a "sudo reboot" -u emmanuel --ask-pass
* emmanuel@ubuntu-server:~/ansible$ ansible iloilo1,iloilo2 -i inventory.yaml -m ping -u emmanuel --ask-pass







