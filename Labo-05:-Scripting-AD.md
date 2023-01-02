Autheur(s) : Morgan HOLSTERS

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
- [ ] - Sur base d’un CSV dont vous définissez et documentez la structure, désactiver
automatiquement des comptes utilisateurs AD  
- [ ] - Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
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
> 13. `-AccountPassword` 
> 14. ``
> 15. ``
> 16. ``
> 17. ``
> 18. ``

### Code:
1. Script to create a local user
```<#
.SYNOPSIS
  Create local user acc
.DESCRIPTION
  Creates a local user account. Requires RunAsAdministrator permissions to run
.OUTPUTS
  none
#>
# Configuration
$username = ""   # UserName
$fullName = "" # Full name
$logFile = "\\path\path\log.txt"
Function Write-Log {
  param(
      [Parameter(Mandatory = $true)][string] $message,
      [Parameter(Mandatory = $false)]
      [ValidateSet("INFO","WARN","ERROR")]
      [string] $level = "INFO"
  )
  # Create timestamp
  $timestamp = (Get-Date).toString("yyyy/MM/dd HH:mm:ss")
  # Append content to log file
  Add-Content -Path $logFile -Value "$timestamp [$level] - $message"
}
Function Create-LocalUser {
    process {
      try {
        New-LocalUser "$username" -Password $password -FullName "$fullname" -Description "local user" -ErrorAction stop
        Write-Log -message "$username local user created"
        # Add new user to administrator group
        Add-LocalGroupMember -Group "Users" -Member "$username" -ErrorAction stop
        Write-Log -message "$username added to the local users group"
      }catch{
        Write-log -message "Creating local account failed" -level "ERROR"
      }
    }    
}
# Enter the password
Write-Host "Enter the password for the local user account" -ForegroundColor Cyan
$password = Read-Host -AsSecureString
Write-Log -message "#########"
Write-Log -message "$env:COMPUTERNAME - Create local user account"
Create-LocalUser
Write-Log -message "#########" 
```

### Explication:
## Désactivation compte utilisateurs:
### Préambule:
### Code:
### Explication:
## Déblocage de compte utilisateurs:
### Préambule:
### Code:
### Explication:
## Modification compte utilisateurs:
### Préambule:
### Code:
### Explication:

# Sources:
* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ee617195(v=technet.10)  
* https://social.technet.microsoft.com/wiki/contents/articles/12031.active-directory-powershell-ad-module-properties.aspx  
* https://openclassrooms.com/fr/courses/6344196-planifiez-vos-taches-avec-des-scripts-powershell-sur-windows-server/6527998-automatisez-la-configuration-d-active-directory-avec-powershell  
* https://www.it-connect.fr/cours/administrer-active-directory-avec-powershell/  
* https://lazyadmin.nl/powershell/create-local-user/#:~:text=To%20create%20a%20new%20local%20user%20we%20are%20going%20to,an%20account%20without%20a%20password.&text=This%20small%20PowerShell%20script%20will,created%20with%20the%20given%20password.  
* https://blog.netwrix.com/2018/06/07/how-to-create-new-active-directory-users-with-powershell/  
* https://woshub.com/new-aduser-create-active-directory-users-powershell/  
