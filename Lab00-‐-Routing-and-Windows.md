### The Lab:
This lab is building a similar domain organization setup to what we built last semester, however this one was done mostly through new powershell commands instead of the GUI.

### Commands Used:
* sconfig - change network configs on windows through powershell
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools - install AD services
* Install-ADDSForest -DomainName domainname.local - Install ad forest
* Get-ADComputer -Filter * - displays all the AD computers
* Get-ADUsers -filter 'Name -like "name*"' -Properties MemberOf - displays all users starting with the name "nick"
* Get-DnsClientServerAddress - Shows the ip address for the DNS on each of the adapters.
* Tracert - shows the hops a ping takes
* Get-DnsServerResourceRecord -ZoneName 5.0.10.in–addr.arpa -ComputerName ad01-nick -RRType PTR - shows the PTR reverse records
* Get-DnsServerResourceRecord -ZoneName nick.local -ComputerName ad01-nick -RRType A - shows the A records of the DNS

### Problems I ran into:
I ran into no problems during this lab, which was surprising. The only setback was I was running the deliverable codes on my workstation by accident, which was giving me errors. I learned my mistake pretty quickly and ran them on management.

### New Terms:
* Remote Server Administration Tools - Tools on Windows server that allows you to remotely manage roles and services on other Windows servers that are connected to the domain. This is especially useful for configuring server core windows servers, which don't have a GUI.
* Reverse Lookup Zone - Contains the reverse DNS records specified by their domain names, which is primarily used to resolve ip addresses to their hostnames.
* Tracert - Command used in windows to trace the path that an packet takes from the source to its destination.