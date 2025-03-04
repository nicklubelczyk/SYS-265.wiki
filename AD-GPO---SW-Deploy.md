### Problems I had
The only problem I had with this lab was I accidentally left the protect from accidental deletion setting on for my Test OU, solution shown below.
### Tools Used in Server Manager
* File Resource Manager
* Network Shares

### Creating an OU via powershell
* New-ADOrganizationalUnit -Name '**OU_NAME**' -ProtectedFromAccidentalDeletion $FALSE
### Deleting an OU via powershell
* Remove-ADOrganizationalUnit -Identity "OU=**OU_NAME**,DC=**DOMAIN**,DC=local" -Recursive -Confirm:$false

If you choose "Protection from accidential deletion" or set "-ProtectedFromAccidentalDeletion $True", you will have trouble deleting it

In order to delete an OU with this setting on, do this:
1. Open Active Directory Users and Computers
2. Enable the Advanced Features by clicking "View" in the menu bar and then check off advanced features
3. Right click the OU and select properties
4. Go to the "Object" tab and uncheck "Protect object from accidential deletion

### Moving Items to a new OU
* Move-ADobject -Identity 'CN=**OBJECT_NAME**,OU=**OU_NAME**,DC=**DOMAIN**,DC=local' -TargetPath 'OU=**NEW_OU**,DC=**DOMAIN**,DC=local'
### Searching the Event Log using Powershell
Command for looking at every system event log
* Get-EventLog -LogName System

If you know the event log by keywords, you can use this command

* Get-EventLog -LogName "System" -Message "**KEYWORDS**"

Once you find the ID you want, you can display it with this command

* Get-EventLog -LogName System -InstanceID **NUMBER**