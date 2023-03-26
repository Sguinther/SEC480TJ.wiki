In this milestone we expanded upon our 480 utils psm1 script:

- added New-Network, which creates a new vitual switch and portgroup

``

- added Get-IP, which returns VM ip, name, and MAC address of VM based on inputted name parameter

``

- added VM-Start, which will start a vm based on the name you input

``

- added Set-Network, which sets networks on VMs based on a name input parameter


$global:new_vm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $dest_network -Confirm:$false