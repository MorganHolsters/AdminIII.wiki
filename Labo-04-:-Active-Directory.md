MH

* DC 10.128.3.144
* WinClient 10.128.3.145
* Linux 10.128.3.146
* Reserved 10.128.3.147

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


