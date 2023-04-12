# Blue network and ansible

### ROCKY BASE IMAGE/ 7.1:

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
## 7.2
### ANSIBLE:

DHCP CONFIG:

CODE: [DHCP YML](https://github.com/Sguinther/SEC480TJ/blob/main/vyos-blue1.yml) [VARS](https://github.com/Sguinther/SEC480TJ/blob/main/fw1-blue-inv.yml)

![image](https://user-images.githubusercontent.com/65420134/230254440-a9c7dff1-b472-46b0-b61e-51c30060cbe2.png)


![image](https://user-images.githubusercontent.com/65420134/230254383-25a7e6ea-1fa4-45e0-b245-59a55993d2d4.png)

### 480-utils:

Here we need to clone 3 rocky boxes from the rockee base snapshot, heres what one pass of this looks like using my copy-vm function:

![image](https://user-images.githubusercontent.com/65420134/230255698-32ef1a26-2589-4ab5-af6c-672258a9c1a4.png)

If all went well with your dhcp set up using ansible, the first pass of this should reflect your dhcp pool's first address, which for me was .150:

![image](https://user-images.githubusercontent.com/65420134/230255939-cd278b96-fa2e-4a9b-ba04-780d08153de2.png)


## 7.3

### Rocky:

CODE: [rocky-play.yml](https://github.com/Sguinther/SEC480TJ/blob/main/rocky-play.yml) [inv file](https://github.com/Sguinther/SEC480TJ/blob/main/rockyandununtu-inv.yml)

![image](https://user-images.githubusercontent.com/65420134/231296438-7033ed45-109f-4088-b687-cf3b89184d7c.png)

## 7.4

### Ubuntu:

CODE: [ubuntu.yml](https://github.com/Sguinther/SEC480TJ/blob/main/ubuntu.yml) [inv](https://github.com/Sguinther/SEC480TJ/blob/main/rockyandubuntuinv.yml)

![image](https://user-images.githubusercontent.com/65420134/231575662-7e2b8dd2-a819-4656-8479-1baef6cf18f3.png)




