### ROUTING AND WINDOWS
LINK TO THE GOOGLE DOC: https://docs.google.com/document/d/1rrM78cYnSkqeSK0-pIZGOVfEpAx3cJxq7pHz8OUBZQI/edit?mode=html

This is the configuration of wks01 to the domain. 

To join wks01 to the domain, I need to change the preferred DNS to the IP of ad01 10.0.5.5 (because that is the IP of the domain)

1. Command on PowerShell to query the active directory on the three window computers:** _Get-ADComputer -Filter *_**
2. Two domain users using command:** _Get-ADUser -Filter 'Name -like "kc*"' -Properties MemberOf_**
3. Print DNS server: **_Get-DnsClientServerAddress_**, Display DNS A records: **_Get-DNSServerResourceRecord -ZoneName kc.local -ComputerName ad01-kc -RRType A_**
4. **Test-NetConnection champlain.edu -TraceRoute -Hops 3** = to see first three hops of my route
Tracert -h 3 champlain.edu 
5. _**Get-DnsServerResourceRecord -ZoneName 5.0.10.inaddr.arpa -ComputerName ad01-kc -RRType ptr**_ = was used to show ptr records

