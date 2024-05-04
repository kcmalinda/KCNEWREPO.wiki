### Network and Management Lab 

LINK TO DOC: https://docs.google.com/document/d/1GuPsjvPihTpjR_MWo4LdLmInaHBoNvmgdqlnJNBN6LY/edit?usp=sharing


Basic commands used:


* Nslookup 10.0.5.2 = FIREWALL Snmpwalk -Os -c SYS265 -v2c fw01-kc system = shows snmp values of fw01-kc
* RESULTED SNMPWALK ON NMON01-KC using command: snmpwalk -0s -c SYS265 -v2c web01-kc system
* ON NMON01-KC I am doing an snmpwalk while on web01 I am opening a tcpdump session. (web01-kc FIRST before the snmpwalk on nmon01-kc)
* Using command on web01-kc: sudo tcpdump -i ens192 port 161 -c10 -AAA



PROBLEMS: 
Could not snmpwalk web01-kc from nmon01-kc
FIX: restore from capture, re-download SNMP re-do conf file, allow through firewall (161), check the status of SNMP, and verify that firewall was permanently allowed through.



