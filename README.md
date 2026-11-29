This is Project for migrating Domain Controller hosted in Hyper-V to Azure. First, we will create Nested VM inside Hyper-V hosted in Azure VM .
Then Promote VM there to Domain Controller for corp.local. 
Create vnet peering of Nested VM in Azure Hyper-VM with Azure Hub vnet and allow below Communication required for DC replication.
Ensure both Windows Defender Firewall on the Hyper-V host/guests and your Azure Network Security Groups (NSGs) allow traffic between 192.168.100.0/24 and your Hub subnet (10.1.0.0/24) for core AD ports:


• DNS: TCP/UDP 53

• Kerberos & Password Change: TCP/UDP 88, 464

• LDAP / Global Catalog: TCP/UDP 389, TCP 636, 3268, 3269

• RPC & Dynamic Replication Ports: TCP 135 and Dynamic RPC 49152–65535

• SMB / SYSVOL (DFSR): TCP 445

• ICMP (Ping): Allow Echo Request so you can quickly verify routing with Test-NetConnection.

• Point Hub VNet DNS to DC1 First. Before joining DC2 to the domain, 
update your Hub VNet's custom DNS server setting in Azure to 192.168.100.10 (DC1), 
then restart DC2's NIC or run ipconfig /registerdns.

• Cross-Point DNS After Promotion. Once DC2 is promoted and running DNS, configure both DCs to use each other as primary DNS and 127.0.0.1 as secondary DNS:
	• DC1 (192.168.100.10): Primary DNS 10.1.0.10, Secondary DNS 127.0.0.1
	• DC2 (10.1.0.10): Primary DNS 192.168.100.10, Secondary DNS 127.0.0.1
