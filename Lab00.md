### ROUTING AND WINDOWS
LINK TO THE GOOGLE DOC: https://docs.google.com/document/d/1rrM78cYnSkqeSK0-pIZGOVfEpAx3cJxq7pHz8OUBZQI/edit?mode=html

This is the configuration of wks01 to the domain. 

1. To join wks01 to the domain, I need to change the preferred DNS to the IP of ad01 10.0.5.5 (because that is the IP of the domain)
2. Command on PowerShell to query the active directory on the three window computers: _Get-ADComputer -Filter *_
3. Two domain users using command: _Get-ADUser -Filter 'Name -like "kc*"' -Properties MemberOf_
4. Print DNS server: _Get-DnsClientServerAddress = display DNS Server ADDRESS_, Display DNS A records: _Get-DNSServerResourceRecord -ZoneName kc.local -ComputerName ad01-kc -RRType A_
