### Creating an OU via powershell
New-ADOrganizationalUnit -Name '**OU_NAME**' -ProtectedFromAccidentalDeletion $FALSE
### Deleting an OU via powershell
Remove-ADOrganizationalUnit -Identity "OU=**OU_NAME**,DC=**DOMAIN**,DC=local" -Recursive -Confirm:$false
### Moving Items to a new OU
### Searching the Event Log using Powershell