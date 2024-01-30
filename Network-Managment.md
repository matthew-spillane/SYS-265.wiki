This week's focus was on SNMP (Simple Network Management Protocol) and its practical applications in network monitoring. Three key areas were particularly enlightening:

 1. Configuring SNMP on CentOS and pfSense
   - The hands-on experience of setting up SNMP on CentOS involved editing the `snmpd.conf` file for access control, highlighting the need for platform-specific knowledge in SNMP configurations. On pfSense, the process was more straightforward, emphasizing the variability in SNMP setup across different systems.

 2. Network Traffic Analysis with tcpdump
   - Using `tcpdump` for capturing SNMP traffic on `web01` provided practical insights into how SNMP communications appear at the packet level. The command used was:
     
     sudo tcpdump -i [interface] -c 10 -A port 161
     
   - This exercise underlined the importance of packet analysis in understanding network protocols and troubleshooting.

 3. Remote Management via PowerShell
   - The lab included using PowerShell for remote management, particularly for restarting the SNMP service on `AD01` from `mgmt01`. This was a valuable lesson in remote server administration.

These experiences have greatly enhanced my understanding of SNMP and its application in network environments.