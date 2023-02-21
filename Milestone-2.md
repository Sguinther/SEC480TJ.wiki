AD

CREATE WINDOWS SERVER 2019 FROM PROVIDED ISO

Sconfig:
- Updates: manual
- Timezone: UTC-5
- Hostname: DC1-sam

Powershell:
Used this article for these first two commands to install adds and forest: https://www.dell.com/support/kbdoc/en-us/000121955/installing-active-directory-domain-services-and-promoting-the-server-to-a-domain-controller 

- Add-WindowsFeature AD-Domain-Services
- Install-ADDSForest -DomainName guinther.local -Install-DNS

DNS NEED TO KNOW: https://www.cbtnuggets.com/blog/technology/networking/forward-vs-reverse-dns-lookup-zones-do-you-need-both 
Next I used this article to create reverse lookup zone 