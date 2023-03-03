Vcenter:

Video: https://drive.google.com/file/d/1Al9X9vpZlLDbyLN9C78bhBqxcTnPhyCk/view?usp=sharing 

Start by mounting Xubuntu-wan1 with the vcenter iso in order to deploy it on the device:

![image](https://user-images.githubusercontent.com/65420134/222604719-86dd72f9-3bc1-427a-8843-cdd260e7a422.png)

From here, you will now have a media directory on your machine: 

![image](https://user-images.githubusercontent.com/65420134/222604835-57c8075c-e965-4ad8-ba7d-e713382de43a.png)

This is where we will use the command:

- `./installer`

This will run the installation GUI.

From here just input info containing your infrastructure specific IPs and such:

DNS:
- 10.0.17.4 (your AD server)

Gateway:
- 10.0.17.2 (your firewall)

Vcenter IP:
- 192.168.7.34 (my esxi server)
- 10.0.17.3 (the to be deployed v center server)


Once signed in, just add a new datacenter and host to that data center. When you enter your esxi server ip (mine is 192.168.7.34), it will populate the gui with your vms:

![image](https://user-images.githubusercontent.com/65420134/222605265-bb7d69c9-9fab-4728-9f18-d0fd312d4d37.png)
