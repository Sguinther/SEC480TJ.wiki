# Blue network and ansible

### ROCKY BASE IMAGE:

1. Download iso and upload to your datastore
2. Create the new vm:
- Thin Provisioned
- Start it on 480 Wan
- Use datastore ISO in the cd slot
- Go through installation process once VM is created (set passwords and provision space) 
3. Ready the VM for a snapshot:
- `wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh`
- `chmod 777 rhel-sealer.sh`
- Run and take base snapshot

### ANSIBLE:

DHCP CONFIG:

CODE: [DHCP YML](https://github.com/Sguinther/SEC480TJ/blob/main/vyos-blue1.yml) [VARS](https://github.com/Sguinther/SEC480TJ/blob/main/fw1-blue-inv.yml)

![image](https://user-images.githubusercontent.com/65420134/230254440-a9c7dff1-b472-46b0-b61e-51c30060cbe2.png)


![image](https://user-images.githubusercontent.com/65420134/230254383-25a7e6ea-1fa4-45e0-b245-59a55993d2d4.png)


