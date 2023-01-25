Steps:

1. PHYSICAL SET UP:
- plug in new machine and power on with USB booter in the back USB. Wait for ESXI to boot and go through config. The config is super basic and bulletproof. 
- esxi host will wind up at a two tone screen. from here press F2 to begin configuring. start with your network and set a static ip (one that was assigned to your device), subnet mask (/24 ig), DG (192.168.7.250 I think). From here, go to network adapters and switch the active to vmnic1, as 0 is for ipmi and is inactive. Now you can access via your set ip!

2. VMware console:
- Go to datastores, upload ISOs to the datastore (super easy, use the upload gui).
![image](https://user-images.githubusercontent.com/65420134/214611565-263f2b83-07bc-46c0-8d27-e501d7a2febb.png)
- From here you need to then configure a virtual switch and portgroup in order to begin network customization. Create a new vswitch and name it 480-wan. Then create a 480-wan portgroup
![image](https://user-images.githubusercontent.com/65420134/214611565-263f2b83-07bc-46c0-8d27-e501d7a2febb.png)
