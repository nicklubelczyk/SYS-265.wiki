### Creating an OU via powershell
* New-ADOrganizationalUnit -Name '**OU_NAME**' -ProtectedFromAccidentalDeletion $FALSE
### Deleting an OU via powershell
* Remove-ADOrganizationalUnit -Identity "OU=**OU_NAME**,DC=**DOMAIN**,DC=local" -Recursive -Confirm:$false

If you choose "Protection from accidential deletion" or set -ProtectedFromAccidentalDeletion $True
### Moving Items to a new OU
* Move-ADobject 'CN=**OBJECT_NAME**,OU=**OU_NAME**,DC=**DOMAIN**,DC=local' -TargetPath 'OU=**NEW_OU**,DC=**DOMAIN**,DC=local'
### Searching the Event Log using Powershell
* Get-EventLog -LogName System
* Get-EventLog -LogName System -InstanceID **NUMBER**