AD

CREATE WINDOWS SERVER 2019 FROM PROVIDED ISO:
- thin provisioned
- vm network, then once set up move to 480wan
- use datastore iso file during set up, then switch to host device before snapshot

Sconfig:
- Updates: manual
- Timezone: UTC-5
- Hostname: DC1-sam

Machine:
- use sysprep script https://tinyurl.com/480sysprep
- Ip: 10.0.17.4, gw 10.0.17.2 dns 10.0.17.2

Powershell:
Used this article for these first two commands to install adds and forest: https://www.dell.com/support/kbdoc/en-us/000121955/installing-active-directory-domain-services-and-promoting-the-server-to-a-domain-controller 

- `Add-WindowsFeature AD-Domain-Services`
- `Install-ADDSForest -DomainName guinther.local -Install-DNS`

After this, your machine will restart and you will see domian name before your username.

Once logged in to your existing account, open powershell and make a new account:

New ad user: https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps , https://adamtheautomator.com/new-aduser/ , https://techexpert.tips/powershell/powershell-create-domain-user-account/ 

- `New-ADUser -Name sam-adm -AccountPassword(Read-Host -AsSecureString "Password") | Enable-ADAccount`
- `Add-ADGroupMember -Identity "Domain Admins" -Members sam-adm`


DNS NEED TO KNOW: https://www.cbtnuggets.com/blog/technology/networking/forward-vs-reverse-dns-lookup-zones-do-you-need-both 

Also just watch this: https://www.youtube.com/watch?v=chtrmB1CpOU 

Next I used these articles to create reverse lookup zone: https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone?view=windowsserver2022-ps , https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordptr?view=windowsserver2022-ps

Commands:

This first one creates the primary zone, used as a library of devices in the main specified Domain:
- `Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”`

Then for each machine:
- `Add-DnsServerResourceRecordA -Name "name" -ZoneName "guinther.local" -AllowUpdateAny -IPv4Address "x.x.x.x"`
- `Add-DnsServerResourceRecordPtr -Name "Name" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "guinther.local"`

Then set DNS forwarding: 
- `Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru`

Test Server:
- `Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "guinther.local"`

Result:

![image](https://user-images.githubusercontent.com/65420134/220245675-98952a3a-f024-44fc-b01e-c1ae8e69afc9.png)

DHCP:

Commands:

- `Install-WindowsFeature -Name dhcp -IncludeManagementTools`

- `Get-Windowseature -Name *dhcp*`

- `Add-DhcpServerInDC -DnsName guinther.local -IPAddress 10.0.17.4`

- `Add-DhcpServerSecurityGroup`

- `Restart-Service dhcpserver`

- `Add-DhcpServerv4Scope -Name Scope1 -StartRange  10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`

- `Set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain guinther.local -DnsServer 10.0.17.4 -Router 10.0.17.2`

- `Add-DhcpServerInDC -DnsName guinther.local -IPAddress 10.0.17.4`

Check:

- `Get-DhcpServerv4Scope`
- `Get-DhcpServerInDC`

- `Restart-Service dhcpserver`

![image](https://user-images.githubusercontent.com/65420134/220248247-3af3816f-ee4e-4bd8-9118-fb21cdb96174.png)




