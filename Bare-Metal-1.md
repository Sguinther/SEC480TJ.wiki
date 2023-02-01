Steps:

1. PHYSICAL SET UP:
- plug in new machine and power on with USB booter in the back USB. Wait for ESXI to boot and go through config. The config is super basic and bulletproof. 
- esxi host will wind up at a two tone screen. from here press F2 to begin configuring. start with your network and set a static ip (one that was assigned to your device), subnet mask (/24 ig), DG (192.168.7.250 I think). From here, go to network adapters and switch the active to vmnic1, as 0 is for ipmi and is inactive. Now you can access via your set ip!

2. VMware console:
- Go to datastores, upload ISOs to the datastore (super easy, use the upload gui).
![image](https://user-images.githubusercontent.com/65420134/214611565-263f2b83-07bc-46c0-8d27-e501d7a2febb.png)
- From here you need to then configure a virtual switch and portgroup in order to begin network customization. Create a new vswitch and name it 480-wan. Then create a 480-wan portgroup
![image](https://user-images.githubusercontent.com/65420134/214611855-b5e98c39-6b32-4574-94fb-e99f3b8dedf3.png)
![image](https://user-images.githubusercontent.com/65420134/214612096-700e9b56-74d7-40d1-847b-4f1dcc896e3e.png)
- Next we need a vm to put on the network. Create a VYOS firewall machine with the following specs:
![image](https://user-images.githubusercontent.com/65420134/214614152-d4cc5982-362d-4082-b5a5-632d2f60b7cd.png)

- Boot firewall and run install image. From here prep for snapshot
- delete interfaces ethernet eth0 hw-id
- delete interfaces ethernet eth1 hw-id
- set interfaces ethernet eth0 address dhcp
- set service ssh listen-address 0.0.0.0
- commit
- save

All the usuals:
- nat forwarding ( set nat source rule 10 source address 10.0.17.0/24, outbound-interface eth0, translation address masquerade )
- dns forwarding ( set service dns forwarding listen-address 10.0.17.2, allow-from 10.0.17.0/24, system )
- name-server ( set system name-server 192.168.4.4, 4.5 )
- static route to gateway ( set protocols static route 0.0.0.0/0 next-hop 192.168.7.250 )
- interfaces ( set interfaces ethernet eth0 description "vmnet", address 10.0.17.2 )


![image](https://user-images.githubusercontent.com/65420134/216087443-bf21a8cd-88f7-4633-a394-a7098fa118c4.png)



