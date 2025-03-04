### Creating an OU via powershell
New-ADOrganizationalUnit -Name '**OU_NAME**' -ProtectedFromAccidentalDeletion $FALSE
### Deleting an OU via powershell
Remove-ADOrganizationalUnit -Identity "OU=**OU_NAME**,DC=**DOMAIN**,DC=local" -Recursive -Confirm:$false
### Moving Items to a new OU
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
### Searching the Event Log using Powershell