
### New Features installed Through Server Manager
* SNMP Service on the active directory, enabling SNMP on designated server
* SNMP-Tools Remote on management, allows you to manage SNMP on other servers in the domain


### New Commands Used
* snmpwalk -Os -c LABEL -v2c HOSTNAME system = Shows the information about the SNMP values on the designated hostname, allowing you to check to see that it is configured
* Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True = enables remote computer management on designated server, allowing it to be remotely controlled.
* tcpdump = allows you to monitor a port for any traffic coming in, used in this lab to capture SNMP traffic being transferred on port 161 (used config: tcpdump -i ens192 port 161 -c10 -AAA).