In this milestone we had to create our 480 utils script base. 

License Vcenter:

Right click on your esxi host banner and select assign license:

![image](https://user-images.githubusercontent.com/65420134/228688021-25e97b3d-4821-4e26-b2b0-c49642ec4915.png)
 
Simply use the gui for this. 


PowerCLI is an imported module for powershell that allows you to have command line level control over VM environments in vsphere from VMware. 

Here is my script: 
[Code](https://github.com/Sguinther/SEC480TJ/blob/main/480-utils.psm1)

MAIN CLONING FUNCTION:

![image](https://user-images.githubusercontent.com/65420134/228694355-910c5af4-15b8-4b18-b8b5-a07d5feca5c5.png)

In this portion of the script, cmdlets that focus on collecting config info and executing tasks related to cloning a new VM from an existing machine are dynamically configured to handle the cloning process using snapshots of said existing machines. The csv contains all needed infor and makes this process dynamic and efficient. 


