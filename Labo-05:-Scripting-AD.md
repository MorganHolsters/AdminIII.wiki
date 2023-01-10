Autheur(s) : 
- Morgan HOLSTERS
- Gr&gory FALLA



### Prérequis: 
- [x] - Votre Domain Controller mis en place lors du TP précédent  
- [x] - Un poste qui représente le poste de l’administrateur. Vous pouvez soit prendre le CentOS déployé pour tester le vMotion dans votre cluster ESXi, soit le Windows utilisé pour tester votre Active Directory. 
- [x] - Configuration du powershell {Import-Module ActiveDirectory, Get-Command New-ADUser –Syntax

### Choix technologiques:
- [ ] - Python  
- [x] - Powershell  

### Avancement:
- [x] - Sur base d’un CSV dont vous définissez et documentez la structure, créer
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
> 13. `-AccountPassword` 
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
  Create AD account based on CSV file with headers "Username", "Name", "GivenName", "Surname", "DisplayName", "Email", "OU", and "Password".
  The file path has to be "C:\ps\files\" and named "Users2Add.csv" (case sensitive)
.DESCRIPTION
  Creates a AD account. Requires RunAsAdministrator permissions to run
.OUTPUTS
  1. If username has been created without errors : User Created successfully
  2. If username exists : The username already exists + no account creation
#>
# Import 
Import-Module ActiveDirectory

#Use the Import-Csv cmdlet to read the CSV file and store the data in a variable.
$users = Import-Csv C:\ps\files\Users2Add.csv

# Loop through the data in the variable and use the New-ADUser cmdlet to create a new user account for each record.
foreach ($user in $users)
{
    $username = $user.Username
    if (!(Get-ADUser -Filter "SamAccountName -eq '$username'"))
    {
        New-ADUser -SamAccountName $username -Name $user.Name -GivenName $user.GivenName -Surname $user.Surname -DisplayName $user.DisplayName -EmailAddress $user.Email -OrganizationalUnit $user.OU -Enabled $true -AccountPassword (ConvertTo-SecureString $user.Password -AsPlainText -Force) -ChangePasswordAtLogon $false
        Write-Output "User Created successfully : $username ($user.Name $user.Surname)
    }
    else
    {
        Write-Warning "The username: $username already exists. Please find a new one for this user: $user.Surname $user.GivenName
    }
}
<#
Note: The above script assumes that the CSV file has columns with headers named "Username", "Name", "GivenName", "Surname", "DisplayName", "Email", "OU", and "Password". 
#>
```
### Explication:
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

# Import
Import-Module ActiveDirectory
$users = Import-Csv C:\ps\files\Users2Disable.csv

#Loop through the data in the variable and use the Get-ADUser cmdlet to retrieve the user object for each username. Then, use the Set-ADUser cmdlet to disable the user account if it is not already disabled. 
foreach ($user in $users)
{
    $username = $user.Username
    $ADUser = Get-ADUser -Filter "SamAccountName -eq '$username'" -Properties Enabled
    if ($ADUser.Enabled -eq $true)
    {
        Set-ADUser -Identity $ADUser -Enabled $false
        Write-Output "User $username has been disabled"
    }
    else
    {
        Write-Output "Error: either $username was not found or it is already disabled"
    }
}
<#
Note: The above script assumes that the CSV file has a column with a header named "Username". 
#>
```
### Explication:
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

# Import the user names from the CSV file
Import-Module ActiveDirectory
$users = Import-Csv -Path 'C:\ps\files\Users2Unlock.csv'

# Loop through each user in the CSV file
foreach ($user in $users) {
    $username = $user.Username

    # Unblock the user account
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
Ce script lit les noms d'utilisateur à partir d'un fichier CSV situé dans `C:\ps\files\Users2Unlock.csv`. Le fichier CSV doit contenir une colonne nommée "Username" qui contient les noms d'utilisateur dans l'AD et reactive les comptes bloqués. Le script parcourt ensuite chaque utilisateur dans le fichier CSV et utilise l'applet de commande `Unlock-ADAccount` pour déverrouiller le compte d'utilisateur. Si l'exécution de l'applet de commande réussit, elle affiche un message de réussite ; sinon, il affiche un message d'erreur  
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
