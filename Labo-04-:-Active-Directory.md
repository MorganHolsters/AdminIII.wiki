Autheur(s): Morgan HOLSTERS, Gregory FALLA

* DC 10.128.3.144
* WinClient 10.128.3.145
* Linux 10.128.3.146
* Reserved 10.128.3.147

#Mise en place du reseau


# Installation **DC** (Win SRV 2022)  
<details>  
vm1 ![image](https://user-images.githubusercontent.com/64076952/211427480-66f2ec30-c5f9-4c68-ad2f-981597229e6c.png)
vm2 ![image](https://user-images.githubusercontent.com/64076952/211427543-fc27b80c-e00a-4a81-89b8-a019c0612af6.png)
vm3 ![image](https://user-images.githubusercontent.com/64076952/211427726-0cfa53cc-1bbb-4d5f-ab45-c62f557c5ec9.png)
vm4 ![image](https://user-images.githubusercontent.com/64076952/211427760-47fc34db-56db-4138-9034-59225c3206f6.png)
vm5 ![image](https://user-images.githubusercontent.com/64076952/211427891-96113852-dd78-4f20-b0f9-32191c17fb0e.png)
vm6 ![image](https://user-images.githubusercontent.com/64076952/211427933-9f82f9c0-f0c0-46e7-b70f-138627ef0f0a.png)
vm7 ![image](https://user-images.githubusercontent.com/64076952/211427967-36692280-fec0-4b24-8483-64db7f240e82.png)
vm8 ![image](https://user-images.githubusercontent.com/64076952/211428016-12bfbf14-6824-4ab8-97c8-59d05ddffb33.png)
vm9 ![image](https://user-images.githubusercontent.com/64076952/211428082-2416029a-148a-4cd6-ac0d-1f609625f3a8.png)
vm10 ![image](https://user-images.githubusercontent.com/64076952/211428102-f3bd31f5-b485-417e-a0b5-9381bf230d7b.png)

iso1 ![image](https://user-images.githubusercontent.com/64076952/211428569-9d94f45d-35e6-4ef8-97bf-6171e735fa93.png)
iso2 ![image](https://user-images.githubusercontent.com/64076952/211428859-c27c8a12-66a1-4800-8741-2b7750419c82.png)
iso3 ![image](https://user-images.githubusercontent.com/64076952/211428894-a13726f7-3d7f-4c56-82f6-6a48f88575a0.png)
iso4 ![image](https://user-images.githubusercontent.com/64076952/211428960-064ccb1f-c6aa-4719-98ce-654de733bcd3.png)
iso5 ![image](https://user-images.githubusercontent.com/64076952/211428996-a3d8ebe0-b7c4-4c12-b488-57283208e5d0.png)
iso6 ![image](https://user-images.githubusercontent.com/64076952/211429049-08881659-e251-46d4-9696-1527310195c7.png)
iso7 ![image](https://user-images.githubusercontent.com/64076952/211429128-a251e3b4-cc4a-434a-a12e-301796a3c2eb.png)
iso8 ![image](https://user-images.githubusercontent.com/64076952/211429166-858fdc48-7cd0-45b9-aef4-5e9537b9cdd5.png)
iso9 ![image](https://user-images.githubusercontent.com/64076952/211429188-a91c82d9-28ec-4a12-ab32-744a2730d416.png)

set MDP + login

* Activer RDP pour faciliter la mise en place  
rdp1 ![image](https://user-images.githubusercontent.com/64076952/211431608-cf75e5df-9285-4728-a98a-78f041d663ea.png)
![image](https://user-images.githubusercontent.com/64076952/211432456-a945688f-40a3-40a3-b3fd-3dbdd4a3b189.png)
![image](https://user-images.githubusercontent.com/64076952/211432655-3af8466a-653b-482a-a5d5-7585173dfd96.png)



Installer les VMWare Tools pour faciliter l’intégration

![image](https://user-images.githubusercontent.com/64076952/211433324-6d7cfeb0-ad21-4b5b-beeb-aff79a02618b.png)
![image](https://user-images.githubusercontent.com/64076952/211433406-3831a5f0-647b-4d72-8f19-d58536848fbd.png)
![image](https://user-images.githubusercontent.com/64076952/211433493-b497d0a6-e791-4dbd-a69c-20acc630349b.png)  
restart   
</details>


# Configuration DC et Roles  
## Changer le nom du serveur  
<details>  
![image](https://user-images.githubusercontent.com/64076952/211431608-cf75e5df-9285-4728-a98a-78f041d663ea.png)
![image](https://user-images.githubusercontent.com/64076952/211431669-221bce4d-0075-43d1-9d65-d372e1dfaf72.png)
![image](https://user-images.githubusercontent.com/64076952/211431798-0f16f676-69f8-4359-88f4-aad451a1ddbb.png)
</details>  
## Configurer le bon fuseau horaire  
<details>  
![image](https://user-images.githubusercontent.com/64076952/211431854-2f3043c0-0bd9-4aad-90a3-5d44f86816c7.png)
![image](https://user-images.githubusercontent.com/64076952/211431904-3fc5da88-2bd5-458e-8bb9-72e43c77be4b.png)
</details>  
## adressage IP statique
<details>  
![image](https://user-images.githubusercontent.com/64076952/211432011-9276ef31-442b-4213-8d9f-13d499e576f9.png)
![image](https://user-images.githubusercontent.com/64076952/211432054-893523b4-89f9-4367-8b9e-413f676be2eb.png)
![image](https://user-images.githubusercontent.com/64076952/211432075-a8768c6a-40e0-46d1-a826-200dec80d7a3.png)  
![image](https://user-images.githubusercontent.com/64076952/211432210-29d4fc4c-6add-4cfe-a26c-93badf01252e.png)
</details>  

# Ajout de roles  
<details>  
![image](https://user-images.githubusercontent.com/64076952/211433946-2e3b8f76-6372-4e2d-af0a-b8a1397d4fae.png)
![image](https://user-images.githubusercontent.com/64076952/211433991-5d2a133c-d846-461e-98ef-0d8659eeabf3.png)
![image](https://user-images.githubusercontent.com/64076952/211434022-cd33e9c4-73ce-47ca-ab3e-7f005b097956.png)
![image](https://user-images.githubusercontent.com/64076952/211434137-5eb75cd2-7efb-4497-a9d4-64e2981a5ea5.png)
![image](https://user-images.githubusercontent.com/64076952/211434221-8852e213-6e72-476e-9bb9-32875ff2b4c1.png)
![image](https://user-images.githubusercontent.com/64076952/211434278-0217858f-2fb4-4a27-b6db-09ddf2898514.png)
![image](https://user-images.githubusercontent.com/64076952/211434297-beb8c1a3-ab49-478c-9ead-8386c2a0dec9.png)
![image](https://user-images.githubusercontent.com/64076952/211434308-642464c8-2cbe-467a-9430-8ed63514d998.png)
![image](https://user-images.githubusercontent.com/64076952/211434330-7e26e70c-926b-4c68-a97f-26f912209616.png)
![image](https://user-images.githubusercontent.com/64076952/211434651-d73ef46b-4ce0-42a8-a37d-904490638f9a.png)
</details>  
## Promouvoir le serveur en tant que Domain Controller
<details>  
![image](https://user-images.githubusercontent.com/64076952/211434796-b044ca2f-eecd-4f40-99c6-ca0ee4c65b5f.png)

## Active Directory Domain Service
![image](https://user-images.githubusercontent.com/64076952/211435202-5bb595f1-f64b-498e-8451-d1abf32050b7.png)
![image](https://user-images.githubusercontent.com/64076952/211435583-66e18c96-31f2-46d8-8f31-d888c573f8f4.png)
![image](https://user-images.githubusercontent.com/64076952/211435622-75cf7474-d3c9-40af-8fb7-540fda69cce2.png)
![image](https://user-images.githubusercontent.com/64076952/211435676-87fbbb6f-42e6-4464-8a87-ab7c8586b051.png)
![image](https://user-images.githubusercontent.com/64076952/211435709-902ab71f-5917-42ff-aaa6-6ada4c52a588.png)
![image](https://user-images.githubusercontent.com/64076952/211435735-d2986eff-eff1-41bb-9810-3b42c4b2aa21.png)
`#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "L2-5.lab" `
-DomainNetbiosName "L2-5" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true`
![image](https://user-images.githubusercontent.com/64076952/211435861-02743343-2d56-44be-81ec-d6854f251e6c.png)
![image](https://user-images.githubusercontent.com/64076952/211436329-9334d001-6128-489a-8ab2-8cf947a49f27.png)
</details>  
## DNS  
## DHCP  
![image](https://user-images.githubusercontent.com/64076952/211434986-be6b2181-fbb4-4db8-be3b-05ed96a7966d.png)  

## DFS Namespaces  
## DFS Replication  

## Testing DC  
CMD : `dcdiag` =
Analyzes the state of domain controllers in a forest or enterprise and reports any problems to help in troubleshooting.

As an end-user reporting program, dcdiag is a command-line tool that encapsulates detailed knowledge of how to identify abnormal behavior in the system. Dcdiag displays command output at the command prompt.   

<details>  
    <summary>Resulat:</summary>
`
C:\Users\Administrator>dcdiag
Directory Server Diagnosis

Performing initial setup:
   Trying to find home server...
   Home Server = DC-2-5
   * Identified AD Forest.
   Done gathering initial info.

Doing initial required tests

   Testing server: Default-First-Site-Name\DC-2-5
      Starting test: Connectivity
         ......................... DC-2-5 passed test Connectivity

Doing primary tests

   Testing server: Default-First-Site-Name\DC-2-5
      Starting test: Advertising
         ......................... DC-2-5 passed test Advertising
      Starting test: FrsEvent
         ......................... DC-2-5 passed test FrsEvent
      Starting test: DFSREvent
         There are warning or error events within the last 24 hours after the SYSVOL has been shared.  Failing SYSVOL
         replication problems may cause Group Policy problems.
         ......................... DC-2-5 failed test DFSREvent
      Starting test: SysVolCheck
         ......................... DC-2-5 passed test SysVolCheck
      Starting test: KccEvent
         A warning event occurred.  EventID: 0x80000BEB
            Time Generated: 01/10/2023   09:45:11
            Event String:
            The directory has been configured to not enforce per-attribute authorization during LDAP add operations. Warning events will be logged, but no requests will be blocked.
         A warning event occurred.  EventID: 0x80000BEE
            Time Generated: 01/10/2023   09:45:11
            Event String:
            The directory has been configured to allow implicit owner privileges when initially setting or modifying the nTSecurityDescriptor attribute during LDAP add and modify operations. Warning events will be logged, but no requests will be blocked.
         A warning event occurred.  EventID: 0x80000B46
            Time Generated: 01/10/2023   09:45:21
            Event String:
            The security of this directory server can be significantly enhanced by configuring the server to reject SASL (Negotiate, Kerberos, NTLM, or Digest) LDAP binds that do not request signing (integrity verification) and LDAP simple binds that are performed on a clear text (non-SSL/TLS-encrypted) connection.  Even if no clients are using such binds, configuring the server to reject them will improve the security of this server.
         A warning event occurred.  EventID: 0x80000BE1
            Time Generated: 01/10/2023   09:45:21
            Event String:
            The security of this directory server can be significantly enhanced by configuring the server to enforce  validation of Channel Binding Tokens received in LDAP bind requests sent over LDAPS connections. Even if  no clients are issuing LDAP bind requests over LDAPS, configuring the server to validate Channel Binding  Tokens will improve the security of this server.
         A warning event occurred.  EventID: 0x80000734
            Time Generated: 01/10/2023   09:45:57
            Event String:
            The local domain controller could not connect with the following domain controller hosting the following directory partition to resolve distinguished names.
         ......................... DC-2-5 passed test KccEvent
      Starting test: KnowsOfRoleHolders
         ......................... DC-2-5 passed test KnowsOfRoleHolders
      Starting test: MachineAccount
         ......................... DC-2-5 passed test MachineAccount
      Starting test: NCSecDesc
         ......................... DC-2-5 passed test NCSecDesc
      Starting test: NetLogons
         ......................... DC-2-5 passed test NetLogons
      Starting test: ObjectsReplicated
         ......................... DC-2-5 passed test ObjectsReplicated
      Starting test: Replications
         ......................... DC-2-5 passed test Replications
      Starting test: RidManager
         ......................... DC-2-5 passed test RidManager
      Starting test: Services
         ......................... DC-2-5 passed test Services
      Starting test: SystemLog
         A warning event occurred.  EventID: 0x0000002F
            Time Generated: 01/10/2023   09:08:26
            Event String:
            Time Provider NtpClient: No valid response has been received from manually configured peer time.windows.com,0x8 after 8 attempts to contact it. This peer will be discarded as a time source and NtpClient will attempt to discover a new peer with this DNS name. The error was: The peer is unreachable.
         A warning event occurred.  EventID: 0x00002720
            Time Generated: 01/10/2023   09:12:36
            Event String:
            The application-specific permission settings do not grant Local Launch permission for the COM Server application with CLSID
         A warning event occurred.  EventID: 0x0000002F
            Time Generated: 01/10/2023   09:14:54
            Event String:
            Time Provider NtpClient: No valid response has been received from manually configured peer time.windows.com,0x8 after 8 attempts to contact it. This peer will be discarded as a time source and NtpClient will attempt to discover a new peer with this DNS name. The error was: The peer is unreachable.
         A warning event occurred.  EventID: 0x000727A5
            Time Generated: 01/10/2023   09:17:39
            Event String: The WinRM service is not listening for WS-Management requests.
         A warning event occurred.  EventID: 0x00002720
            Time Generated: 01/10/2023   09:18:45
            Event String:
            The application-specific permission settings do not grant Local Launch permission for the COM Server application with CLSID
         A warning event occurred.  EventID: 0x0000002F
            Time Generated: 01/10/2023   09:21:51
            Event String:
            Time Provider NtpClient: No valid response has been received from manually configured peer time.windows.com,0x8 after 8 attempts to contact it. This peer will be discarded as a time source and NtpClient will attempt to discover a new peer with this DNS name. The error was: The peer is unreachable.
         A warning event occurred.  EventID: 0x000003F6
            Time Generated: 01/10/2023   09:43:47
            Event String:
            Name resolution for the name _ldap._tcp.dc._msdcs.L2-5.lab. timed out after none of the configured DNS servers responded.
         A warning event occurred.  EventID: 0x000003F6
            Time Generated: 01/10/2023   09:45:20
            Event String:
            Name resolution for the name _ldap._tcp.dc._msdcs.L2-5.lab. timed out after none of the configured DNS servers responded.
         A warning event occurred.  EventID: 0x000003F6
            Time Generated: 01/10/2023   09:45:38
            Event String:
            Name resolution for the name _ldap._tcp.dc._msdcs.L2-5.lab. timed out after none of the configured DNS servers responded.
         A warning event occurred.  EventID: 0x000727AA
            Time Generated: 01/10/2023   09:45:44
            Event String: The WinRM service failed to create the following SPNs: WSMAN/DC-2-5.L2-5.lab; WSMAN/DC-2-5.
         A warning event occurred.  EventID: 0x00002724
            Time Generated: 01/10/2023   09:45:55
            Event String:
            This computer has at least one dynamically assigned IPv6 address.For reliable DHCPv6 server operation, you should use only static IPv6 addresses.
         A warning event occurred.  EventID: 0x0000000C
            Time Generated: 01/10/2023   09:45:54
            Event String:
            Time Provider NtpClient: This machine is configured to use the domain hierarchy to determine its time source, but it is the AD PDC emulator for the domain at the root of the forest, so there is no machine above it in the domain hierarchy to use as a time source. It is recommended that you either configure a reliable time service in the root domain, or manually configure the AD PDC to synchronize with an external time source. Otherwise, this machine will function as the authoritative time source in the domain hierarchy. If an external time source is not configured or used for this computer, you may choose to disable the NtpClient.
         An error event occurred.  EventID: 0x00000423
            Time Generated: 01/10/2023   09:45:55
            Event String: The DHCP service failed to see a directory server for authorization.
         An error event occurred.  EventID: 0x00000416
            Time Generated: 01/10/2023   09:45:55
            Event String:
            The DHCP/BINL service on the local machine, belonging to the Windows Administrative domain L2-5.lab, has determined that it is not authorized to start.  It has stopped servicing clients.  The following are some possible reasons for this:
         An error event occurred.  EventID: 0x00000423
            Time Generated: 01/10/2023   09:45:55
            Event String: The DHCP service failed to see a directory server for authorization.
         A warning event occurred.  EventID: 0x0000000C
            Time Generated: 01/10/2023   09:46:39
            Event String:
            Time Provider NtpClient: This machine is configured to use the domain hierarchy to determine its time source, but it is the AD PDC emulator for the domain at the root of the forest, so there is no machine above it in the domain hierarchy to use as a time source. It is recommended that you either configure a reliable time service in the root domain, or manually configure the AD PDC to synchronize with an external time source. Otherwise, this machine will function as the authoritative time source in the domain hierarchy. If an external time source is not configured or used for this computer, you may choose to disable the NtpClient.
         A warning event occurred.  EventID: 0x00001796
            Time Generated: 01/10/2023   09:47:47
            Event String:
            Microsoft Windows Server has detected that NTLM authentication is presently being used between clients and this server. This event occurs once per boot of the server on the first time a client uses NTLM with this server.
         A warning event occurred.  EventID: 0x00002720
            Time Generated: 01/10/2023   09:48:13
            Event String:
            The application-specific permission settings do not grant Local Launch permission for the COM Server application with CLSID
         ......................... DC-2-5 failed test SystemLog
      Starting test: VerifyReferences
         ......................... DC-2-5 passed test VerifyReferences


   Running partition tests on : ForestDnsZones
      Starting test: CheckSDRefDom
         ......................... ForestDnsZones passed test CheckSDRefDom
      Starting test: CrossRefValidation
         ......................... ForestDnsZones passed test CrossRefValidation

   Running partition tests on : DomainDnsZones
      Starting test: CheckSDRefDom
         ......................... DomainDnsZones passed test CheckSDRefDom
      Starting test: CrossRefValidation
         ......................... DomainDnsZones passed test CrossRefValidation

   Running partition tests on : Schema
      Starting test: CheckSDRefDom
         ......................... Schema passed test CheckSDRefDom
      Starting test: CrossRefValidation
         ......................... Schema passed test CrossRefValidation

   Running partition tests on : Configuration
      Starting test: CheckSDRefDom
         ......................... Configuration passed test CheckSDRefDom
      Starting test: CrossRefValidation
         ......................... Configuration passed test CrossRefValidation

   Running partition tests on : L2-5
      Starting test: CheckSDRefDom
         ......................... L2-5 passed test CheckSDRefDom
      Starting test: CrossRefValidation
         ......................... L2-5 passed test CrossRefValidation

   Running enterprise tests on : L2-5.lab
      Starting test: LocatorCheck
         ......................... L2-5.lab passed test LocatorCheck
      Starting test: Intersite
         ......................... L2-5.lab passed test Intersite`
</details>

`dcdiag/test:DNS`   
<details>
   <summary>Resultat</summary>
`
Directory Server Diagnosis

Performing initial setup:
   Trying to find home server...
   Home Server = DC-2-5
   * Identified AD Forest.
   Done gathering initial info.

Doing initial required tests

   Testing server: Default-First-Site-Name\DC-2-5
      Starting test: Connectivity
         ......................... DC-2-5 passed test Connectivity

Doing primary tests

   Testing server: Default-First-Site-Name\DC-2-5

      Starting test: DNS

         DNS Tests are running and not hung. Please wait a few minutes...
         ......................... DC-2-5 passed test DNS

   Running partition tests on : ForestDnsZones

   Running partition tests on : DomainDnsZones

   Running partition tests on : Schema

   Running partition tests on : Configuration

   Running partition tests on : L2-5

   Running enterprise tests on : L2-5.lab
      Starting test: DNS
         ......................... L2-5.lab passed test DNS
`
</details>



# Gestion de l'AD via l'ADUC (Active Directory Users and Computer)

![image](https://user-images.githubusercontent.com/64076952/211439563-87386b75-da21-4b9a-8c88-f14f5fb6404d.png)
![image](https://user-images.githubusercontent.com/64076952/211439741-ff9fa080-0361-4340-af69-b57fe47a25b7.png)

user creation  
![image](https://user-images.githubusercontent.com/64076952/211439904-8f796ffc-4007-4d8b-b370-4d96d96a5c91.png)
![image](https://user-images.githubusercontent.com/64076952/211439917-ec16b315-c85a-4518-9979-ef776fe12c64.png)

group creation  
![image](https://user-images.githubusercontent.com/64076952/211440034-641e8b8d-e218-4302-8a2f-8926072ce631.png)
![image](https://user-images.githubusercontent.com/64076952/211440057-e5577f5d-3a9e-41bb-b086-a7fbd6ad538c.png)
![image](https://user-images.githubusercontent.com/64076952/211440133-10d8aebe-1283-437d-a0e9-07fb1704672f.png)
![image](https://user-images.githubusercontent.com/64076952/211440165-da71ed75-836d-43e2-a729-16d57dcf741a.png)
![image](https://user-images.githubusercontent.com/64076952/211440204-c6330d32-89ce-4d8d-92b4-9ac089e355cc.png)
![image](https://user-images.githubusercontent.com/64076952/211440222-6a5afa3a-63d6-4d63-a93c-e81bc8b76d60.png)
![image](https://user-images.githubusercontent.com/64076952/211440240-b136bf28-ee49-43ad-ba81-d5ca221401e1.png)
![image](https://user-images.githubusercontent.com/64076952/211440265-6f1a52f6-1f52-45e2-a17a-f12d40e46974.png)
![image](https://user-images.githubusercontent.com/64076952/211440279-b05497e4-1010-4018-8ad9-86121495804c.png)

add computer to OU
![image](https://user-images.githubusercontent.com/64076952/211440388-08a3180d-2773-4900-8525-756d55f9f88a.png)
![image](https://user-images.githubusercontent.com/64076952/211440455-745f6052-c7a6-40a3-91d0-c95a8f857b19.png)










# on hold
![image](https://user-images.githubusercontent.com/64076952/211404045-cba88053-d20f-49cb-9fbb-c148f2790dcc.png)
![image](https://user-images.githubusercontent.com/64076952/211421945-75b48967-1fd9-441c-b1da-126bfce9eeb3.png)
![image](https://user-images.githubusercontent.com/64076952/211439822-0ed36de7-8edf-466a-86f7-98753ac47117.png)



# Erreurs
## Impossible de cree une VM
### Explication du probleme
Impossible de lancer une VM dans l'hote ESXI. Meme sans ISO la machine ne se lance pas
### Message :   
`Cet hôte ne prend pas en charge la technologie Intel VT-x. Échec du démarrage de la machine virtuelle. Échec de la mise sous tension du module « MonitorMode ». VMware ESX ne prend pas en charge la surveillance de niveau utilisateur sur cet hôte. Cet hôte semble être exécuté dans une machine virtuelle sur laquelle VHV est désactivé. Vérifiez que VHV est activé dans le fichier de configuration de la machine virtuelle. Cet hôte ne prend pas en charge la virtualisation MMU assistée du matériel « Intel EPT ».`  

### Solution : 
Allez dans vSphere, editer les parametres machines, activer l'option `Hardware Virtualisation` - Expose hardware assisted virtualization to the guest OS  
![image](https://user-images.githubusercontent.com/64076952/211426496-17e0b209-562b-4cc1-9979-92823fee9ec3.png)


