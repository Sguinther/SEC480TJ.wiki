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

- Add-WindowsFeature AD-Domain-Services
- Install-ADDSForest -DomainName guinther.local -Install-DNS

DNS NEED TO KNOW: https://www.cbtnuggets.com/blog/technology/networking/forward-vs-reverse-dns-lookup-zones-do-you-need-both 
Next I used this article to create reverse lookup zone 