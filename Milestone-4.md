VCenter AD Integration, PowerCLI and Linked Clones:

Vcenter SSO:

So we are going to need some PKI established here to ensure trust, lets get server manager ADCS (active directory cert authority) downloaded:

- `Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`
- `$c = Get-Credential`
- `Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName DC1Cert -Credential $c -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3`

RESTART HERE

Next, go to the web interface for your vcenter on XUBUNTUWAN and fidn the AD controls under administration -> configuration and press join ad:

![image](https://user-images.githubusercontent.com/65420134/222995458-02a0234c-8b3e-4f5a-a4d1-6327f465c202.png)

If this part doesn't work due to a hostname issue, change the hostname by going to 10.0.17.x:5480 and under network, you can change the hostname to name@yourdomain.local (only works if your DNS records reflect it)

![image](https://user-images.githubusercontent.com/65420134/222996390-18288ec2-2f78-458c-96cb-0f368fdb8b22.png)


After rebooting, your AD page should look like this:

![image](https://user-images.githubusercontent.com/65420134/225379314-da0ada98-dca6-4e20-a7b0-6e5ddeb6426c.png)


To create a self signed cert for our environment, we can run:

- `$cert = New-SelfSignedCertificate -Subject guinther.local`

To better view the info:

- `$cert | Format-List -Property *`

Should look like this:

![image](https://user-images.githubusercontent.com/65420134/222194305-219abc50-a113-45dd-a56a-4869221ebe19.png)


After this, lets get things organized so we can effectively and accurately delegate control:

- `New-ADOrganizationalUnit -Name "480" -Path "DC=guinther,DC=local" -ProtectionFromAcidentalDeletion $False`

Do this twice more for accounts and then serviceacounts therein:
- -Path "OU=serviceaccounts,OU=accounts,OU=480,DC=guinther,DC=local"

IDENTITY SOURCE:

The identity source allows for single sign on over ldap. Fill out this page to do so:

![image](https://user-images.githubusercontent.com/65420134/225721981-be358a0a-760a-4dfc-bc04-9207eb008136.png)
 
Here you should add your name-adm account to administrators for the vsphere domain in users and groups. This will allow you to sign in to your adm account on the hypervior like so:

![image](https://user-images.githubusercontent.com/65420134/225770197-47bc00c7-ddb8-4d6b-9b1d-f25e5847ff9a.png)
 
