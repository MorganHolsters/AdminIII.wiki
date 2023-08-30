Autheur(s) : 
- Morgan HOLSTERS
- Gregory FALLA



### Prérequis: 
- [x] - Votre Domain Controller mis en place lors du TP précédent  
- [x] - Un poste qui représente le poste de l’administrateur. Vous pouvez soit prendre le CentOS déployé pour tester le vMotion dans votre cluster ESXi, soit le Windows utilisé pour tester votre Active Directory. 
- [x] - Configuration du powershell {Import-Module ActiveDirectory, Get-Command New-ADUser –Syntax

### Choix technologiques:
- [ ] - Python  
- [x] - Powershell  

### Avancement:
- [ ] - Sur base d’un CSV dont vous définissez et documentez la structure, créer
automatiquement des comptes utilisateurs Active Directory  
- [x] - Sur base d’un CSV dont vous définissez et documentez la structure, désactiver
automatiquement des comptes utilisateurs AD  
- [x] - Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
tentatives de login erroné  
- [ ] - Sur base d’un CSV dont vous définissez et documentez la structure, modifier
automatiquement des informations sur des comptes utilisateur  

### Automatisations:
- [ ] - Créez une tâche automatisée sur votre serveur pour que le script de création des utilisateurs
tourne automatiquement toutes les heures. Ce script devra automatiquement récupérer le
CSV à un emplacement défini par vos soins et créer les utilisateurs définis par ce CSV.  

# Scripts:
## Création compte utilisateurs:
### Préambule:
* Parametres utiles :
> 1. `-SamAccountName`  Utiliser pour s'identifier dans l'AD
> 2. `-Password` Mot de passe – fourni avec une chaîne sécurisée
> 3. `-Description` Descriptif du compte
> 4. `-AccountExpires` Objet DateTime lorsque le compte expire
> 5. `-AccountNeverExpires` Le compte n'expire pas
> 6. `-Disabled` Crée le compte comme désactivé
> 7. `Enabled` Crée le compte comme activé
> 8. `-FullName` Le nom d'affichage du compte
> 9. `-PasswordNeverExpires` Le mot de passe n'expire pas
> 10. `-UserMayNotChangePassword` L'utilisateur ne peut pas changer le mot de passe
> 12. `-Path` Ex. "OU=Managers,DC=enterprise,DC=com"
> 13. `Add-ADGroupMember` 
> 14. ``
> 15. ``
> 16. ``
> 17. ``
> 18. ``
* Configuration du fichier CSV :
"Username", "Name", "GivenName", "Surname", "DisplayName", "Email", "OU", and "Password"

### Code:
1. Script to create a local user
```<#
.SYNOPSIS
Create AD account based on CSV file with headers "Username", "Prenom", "Nom", "Password".
  The file path has to be "C:\ps\files\" and named "Users2Add.csv" (case sensitive)
.DESCRIPTION
  Creates a AD account. Requires RunAsAdministrator permissions to run
.OUTPUTS
  1. If username has been created without errors : Création de l'utilisateur : xxx
  2. If username exists : L'identifiant $UtilisateurUsername existe déjà dans l'AD
#>
Import-Module ActiveDirectory
$CSVFile = "C:\ps\files\Users2Add.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username
    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurPassword = $Utilisateur.Password

   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername})
   {
      # Error in case the user is already present
      Write-Warning "L'identifiant $UtilisateurUsername existe déjà dans l'AD"
   }
   else
   {
             # Else creates user
             New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurUsername `
                    -Path "OU=utilisateurs,DC=EPHEC,DC=local" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurPassword -AsPlainText -Force) `
                    -ChangePasswordAtLogon $false `
                    -PasswordNeverExpires $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurUsername ($UtilisateurNom $UtilisateurPrenom)"
   }
}

<#
Note: The above script assumes that the CSV file has columns with headers named "Username", "Prenom", "Nom", "Password". 
#>

```
### Explication:
Ce script importera le fichier CSV, bouclera sur chaque utilisateur, vérifiera si l'utilisateur existe déjà dans AD et créera un nouvel objet utilisateur AD avec les propriétés spécifiées si l'utilisateur n'existe pas. Il définira également le mot de passe pour qu'il n'expire jamais et activera le compte, puis il ajoute l'utilisateur dans l'OU utilisateurs. Si le nom d'utilisateur existe déjà dans l'AD, l'utilisateur sera ajouté au tableau des utilisateurs ayant échoué. À la fin du script, il vérifiera si des utilisateurs n'ont pas été ajoutés, et si c'est le cas, il affichera les noms des utilisateurs ayant échoué.
## Désactivation compte utilisateurs:
### Préambule:
### Code:
```
<#
.SYNOPSIS
  Disable accounts based on CSV file with header "Username".
  The file path has to be "C:\ps\files\" and named "Users2Disable.csv" (case sensitive)
.DESCRIPTION
  Disables an AD account. Requires RunAsAdministrator permissions to run
.OUTPUTS
  IF user has been disabled or IF username not found or is already disabled 
#>

Import-Module ActiveDirectory
$users = Import-Csv C:\ps\files\Users2Disable.csv

foreach ($user in $users)
{
    $username = $user.Username
    $ADUser = Get-ADUser -Filter "SamAccountName -eq '$($user.Username)'" -Properties Enabled
    if ($ADUser.Enabled -eq $true)
    {
        Set-ADUser -Identity $ADUser -Enabled $false
        Write-Output "User $username has been disabled"
    }
    else
    {
        Write-Output "Error: either $username was not found or it is already disabled"
    }D
}
<#
Note: The above script assumes that the CSV file has a column with a header named "Username". 
#>
```
### Explication:
Le script lit un fichier CSV sur `C:\ps\files\Users2Disable.csv` et pour chaque utilisateur répertorié dans le CSV, il récupère son objet utilisateur dans l'Active Directory à l'aide de la commande `Get-ADUser`. Il vérifie ensuite si l'utilisateur est actuellement activé, si l'utilisateur est déjà désactivé ou s'il est introuvable, un message d'erreur est émis. Le cas échéant, il utilise la commande `Set-ADUser` pour désactiver l'utilisateur. 
## Déblocage de compte utilisateurs:
### Préambule:
### Code:
```
<#
.SYNOPSIS
  Unlock accounts based on CSV file with header "Username".
  The file path has to be "C:\ps\files\" and named "Users2Unlock.csv" (case sensitive)
.DESCRIPTION
  Unlocks an AD account that is locked due to too many failed login attempts. Requires RunAsAdministrator permissions to run
.OUTPUTS
  If the operation is successful, it displays a success message with the username that was unlocked. Otherwise, it displays an error message with the username.
#>

Import-Module ActiveDirectory
$users = Import-Csv -Path 'C:\ps\files\Users2Unlock.csv'

foreach ($user in $users) {
    $username = $user.Username

    try {
        Unlock-ADAccount -Identity $username
        Write-Host "Successfully unlocked user account: $username"
    } catch {
        Write-Host "Error unlocking user account: $username"
    }
}

<#
Note: The above script assumes that the CSV file has a column with a header named "Username". 
#>
```
### Explication:
Ce script lit les noms d'utilisateur à partir d'un fichier CSV situé dans `C:\ps\files\Users2Unlock.csv`. Le fichier CSV doit contenir une colonne nommée "Username" qui contient les noms d'utilisateur dans l'AD et reactive les comptes bloqués. Le script parcourt ensuite chaque utilisateur dans le fichier CSV et utilise l'applet de commande `Unlock-ADAccount` pour déverrouiller le compte d'utilisateur. Si l'exécution de la commande réussit, elle affiche un message de réussite ; sinon, il affiche un message d'erreur  
## Modification compte utilisateurs:
### Préambule:
Ce script est utilisé pour gérer les changements de compte d'utilisateur dans un fichier CSV.
La structure du fichier CSV est la suivante: "Username", "NewFirstName", "NewLastName", "NewUsername"
### Code:
Import-Module ActiveDirectory

$CSVFile = "C:\ps\files\Users2Modify.csv"

$users = Import-Csv -Path $CSVFile -Delimiter ";" -Header "Username", "NewFirstName", "NewLastName", "NewUsername"

Foreach($user in $users) {
    $Username= $user.Username
    $NewFirstName= $user.NewFirstName
    $NewLastName= $user.NewLastName
    $NewUsername= $user.NewUsername

    if (Get-ADUser -Filter {SamAccountName -eq $Username}) {
        try {
            Set-ADUser -Identity (Get-ADUser -Filter {SamAccountName -eq $Username}) -GivenName $NewFirstName -Surname $NewLastName -SamAccountName $NewUsername
            Write-Host "$Username has been modified"
        }
        catch {
            Write-Host "An error occurred while modifying $Username"
        }
    }
    else {
        Write-Host "No user: $Username"
    }
}
### Explication:
Ce script PowerShell utilise un fichier CSV pour mettre à jour les comptes d'utilisateurs dans Active Directory. Le fichier CSV doit contenir les colonnes "Username" (nom d'utilisateur actuel), "NewFirstName" (nouveau prénom), "NewLastName" (nouveau nom de famille), et "NewUsername" (nouveau nom d'utilisateur). Il importe les données du fichier, vérifie si chaque utilisateur existe dans Active Directory, et tente de mettre à jour leurs informations en utilisant la commande Set-ADUser. En cas de succès, il affiche un message de confirmation, sinon, il signale une erreur. Si un utilisateur n'est pas trouvé dans Active Directory, le script en informe également. En résumé, ce script simplifie la gestion des modifications de comptes d'utilisateurs dans Active Directory à partir d'un fichier CSV.

# Automatisation
Allez dans le Planificateur de tâches.
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/e6debc4b-d378-4dae-935c-5de0be86504f)
Dans 'Actions', allez sur 'Créer une tâche...'
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/9c3830f4-0210-468c-82c7-c346a800c40c)
Ensuite dans 'Général', donnez un nom à la tâche, de préférence un nom en rapport avec la tâche et ajoutez une description si nécessaire, et enfin sélectionnez 'Exécuter même si l'utilisateur n'est pas connecté'.
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/1923f60d-608b-4e39-a482-3f56b23281b2)
Mettez les paramètres pour votre tâche (dire ce qu'on a mis???) et cliquez sur 'OK'.
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/6fe7466a-3297-4a40-9ff5-fb6e70a2b42f)
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/a21a9788-564f-4f91-90ea-287654ad180f)
Allez dans 'Actions' et cliquez sur 'Nouveau...', choisissez l'action à exécuter et ensuite ajoutez le chemin vers le bon script. Attention dans 'Programme/script' le chemin doit être celui du PowerShell et dans 'Ajouter des arguments (facultatifs)', mettez le chemin absolu du script en question. Après tout cela, cliquez sur 'OK'.
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/eec38a92-cca0-4b9f-9992-5d9d1343c29a)
Allez dans 'Paramètres' et décochez 'Arrêter la tâche si elle s'exécute plus'. Cliquez sur 'OK' si le reste convient.
![image](https://github.com/MorganHolsters/AdminIII/assets/64076952/dfca9a39-4e94-4117-a031-f684722e9438)
Il vous sera demandé d'entrer votre identifiant admin et votre mot de passe.
Vérifiez dans le résumé du 'Planificateur de tâches' si votre tâche s'y trouve et est active.

# Erreurs
La premiere fois que le script va se lancer si on as pas   
![image](https://user-images.githubusercontent.com/64076952/211466840-f0fcef6f-2ad5-4b75-a3d1-630e50239616.png)
Il faut donc le lancer manuellement une premiere fois, et taper A puis enter, afin d'eviter se prompt plus tard. 

# Sources:
* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ee617195(v=technet.10)  
* https://social.technet.microsoft.com/wiki/contents/articles/12031.active-directory-powershell-ad-module-properties.aspx  
* https://openclassrooms.com/fr/courses/6344196-planifiez-vos-taches-avec-des-scripts-powershell-sur-windows-server/6527998-automatisez-la-configuration-d-active-directory-avec-powershell  
* https://www.it-connect.fr/cours/administrer-active-directory-avec-powershell/  
* https://lazyadmin.nl/powershell/create-local-user/#:~:text=To%20create%20a%20new%20local%20user%20we%20are%20going%20to,an%20account%20without%20a%20password.&text=This%20small%20PowerShell%20script%20will,created%20with%20the%20given%20password.  
* https://blog.netwrix.com/2018/06/07/how-to-create-new-active-directory-users-with-powershell/  
* https://woshub.com/new-aduser-create-active-directory-users-powershell/  
