Autheur(s) : Morgan HOLSTERS

# Consignes

- [ ] - Créer deux machines virtuelle sur laquelle esx est installé
- [ ] - Ajouter les deux machines dans datacenter `Cluster-L2.5`
- [ ] - Ping Gateway fonctionnel
- [ ] - Activer DRS
- [ ] - Activer HA

# Informations importantes
- [ ] - Gateway : 10.128.2.1
- [ ] - Subnet : 255.255.255.0
- [ ] - DNS : 10.128.2.1
- [ ] - ESX-L2.5-1 = 10.128.2.136
- [ ] - ESX-L2.5-2 = 10.128.2.137

# Questions

##  Quelle est la différence entre le clone de machines et les templates dans vCenter? Pourquoi les templates n'ont pas été utilisé dans ce cas
### Clonage de machines
Le clonage de machines virtuelles, consiste à créer une copie exacte d'une machine virtuelle existante. Le clonage peut être utile dans les situations où vous voulez créer une copie d'une machine virtuelle pour la modification ou l'utilisation en tant que machine de test. 
### Templates vCenter
Les templates de machines virtuelles sont des modèles de machines virtuelles qui peuvent être utilisés pour créer rapidement de nouvelles machines virtuelles. Ils sont utiles lorsque vous voulez créer plusieurs machines virtuelles similaires, car ils vous permettent de définir la configuration de base et de cloner cette configuration au lieu de devoir configurer chaque machine virtuelle individuellement.

## Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit il?
### vMotion
vMotion est une technologie de VMware qui permet de déplacer en temps réel des machines virtuelles d'un serveur physique à un autre, sans interruption de service pour l'application ou le système d'exploitation hôte. vMotion est utilisé comme base pour deux fonctionnalités clés de VMware vSphere : Distributed Resource Scheduler (DRS) et High Availability (HA). Ensemble, ces fonctionnalités permettent d'améliorer la disponibilité et l'efficacité de l'environnement de virtualisation en gérant de manière automatisée la répartition et le déplacement des machines virtuelles.

### DRS
La fonctionnalité DRS est conçue pour répartir automatiquement la charge de travail sur les différents serveurs physique d'un cluster en fonction de la configuration et des ressources de chaque serveur. Elle utilise vMotion pour déplacer dynamiquement les machines virtuelles d'un serveur à un autre afin d'équilibrer la charge de travail et d'optimiser l'utilisation des ressources.

### HA
La fonctionnalité HA est conçue pour fournir une tolérance aux pannes en redémarrant automatiquement les machines virtuelles sur un autre serveur en cas de panne de serveur ou de perte de connexion réseau. Elle utilise également vMotion pour déplacer les machines virtuelles vers un autre serveur en cas de problème.


# Délivrable
## Pre-requis
**Connexion VPN**
* Telecharger OpenVPN : `https://openvpn.net/client-connect-vpn-for-windows/`
* Importer la connexion via le fichier `[...].ovpn`   
![image](https://user-images.githubusercontent.com/64076952/211263158-0e9e32ce-7533-4078-ae60-ff378be9e08a.png)   
![image](https://user-images.githubusercontent.com/64076952/211263172-17c67e10-b2bc-4df2-be33-f123032b043a.png)   
* Charger le fichier
* Se connecter au VPN 
* S'identifier a l'aide de son matricule (ex: HE666666) et du mot de passe fourni par mail
* Finalement il faut se rendre sur l'interface vSphere : https://vcenter.ephec-ti.lab/




# Sources 
* https://forum.huawei.com/enterprise/en/clone-vs-template-vs-snapshot-how-to-make-the-smart-choice/thread/890775-891
* https://vmarena.com/difference-clone-template-vmware/
* https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.avail.doc/GUID-1D8B1384-59A4-41E2-AF05-697FC06D9EF9.html
* https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.resmgmt.doc/GUID-827DBD6D-08B7-4411-9214-9E126671457F.html
* https://www.mchelgham.com/mise-en-place-dun-cluster-vsan-vsphere-ha-drs-evc-et-fault-tolerance-video/
* https://www.vmware.com/products/vsphere/vmotion.html
* https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.vcenterhost.doc/GUID-D19EA1CB-5222-49F9-A002-4F8692B92D63.html
