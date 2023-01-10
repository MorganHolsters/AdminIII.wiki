Autheur(s): Morgan HOLSTERS, Gregory FALLA

* DC 10.128.3.144
* WinClient 10.128.3.145
* Linux 10.128.3.146
* Reserved 10.128.3.147

#Mise en place du reseau


# Installation **DC** (Win SRV 2022)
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


# Configuration DC et Roles
## Changer le nom du serveur
![image](https://user-images.githubusercontent.com/64076952/211431608-cf75e5df-9285-4728-a98a-78f041d663ea.png)
![image](https://user-images.githubusercontent.com/64076952/211431669-221bce4d-0075-43d1-9d65-d372e1dfaf72.png)
![image](https://user-images.githubusercontent.com/64076952/211431798-0f16f676-69f8-4359-88f4-aad451a1ddbb.png)

## Configurer le bon fuseau horaire
![image](https://user-images.githubusercontent.com/64076952/211431854-2f3043c0-0bd9-4aad-90a3-5d44f86816c7.png)
![image](https://user-images.githubusercontent.com/64076952/211431904-3fc5da88-2bd5-458e-8bb9-72e43c77be4b.png)

## adressage IP statique
![image](https://user-images.githubusercontent.com/64076952/211432011-9276ef31-442b-4213-8d9f-13d499e576f9.png)
![image](https://user-images.githubusercontent.com/64076952/211432054-893523b4-89f9-4367-8b9e-413f676be2eb.png)
![image](https://user-images.githubusercontent.com/64076952/211432075-a8768c6a-40e0-46d1-a826-200dec80d7a3.png)  
![image](https://user-images.githubusercontent.com/64076952/211432210-29d4fc4c-6add-4cfe-a26c-93badf01252e.png)



## Active Directory Domain Service
## DNS
## DHCP
## DFS Namespaces
## DFS Replication
## Promouvoir le serveur en tant que Domain Controller












![image](https://user-images.githubusercontent.com/64076952/211404045-cba88053-d20f-49cb-9fbb-c148f2790dcc.png)
![image](https://user-images.githubusercontent.com/64076952/211421945-75b48967-1fd9-441c-b1da-126bfce9eeb3.png)


# Erreurs
## Impossible de cree une VM
### Explication du probleme
Impossible de lancer une VM dans l'hote ESXI. Meme sans ISO la machine ne se lance pas
### Message :   
`Cet hôte ne prend pas en charge la technologie Intel VT-x. Échec du démarrage de la machine virtuelle. Échec de la mise sous tension du module « MonitorMode ». VMware ESX ne prend pas en charge la surveillance de niveau utilisateur sur cet hôte. Cet hôte semble être exécuté dans une machine virtuelle sur laquelle VHV est désactivé. Vérifiez que VHV est activé dans le fichier de configuration de la machine virtuelle. Cet hôte ne prend pas en charge la virtualisation MMU assistée du matériel « Intel EPT ».`  

### Solution : 
Allez dans vSphere, editer les parametres machines, activer l'option `Hardware Virtualisation` - Expose hardware assisted virtualization to the guest OS  
![image](https://user-images.githubusercontent.com/64076952/211426496-17e0b209-562b-4cc1-9979-92823fee9ec3.png)


