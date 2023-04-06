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

