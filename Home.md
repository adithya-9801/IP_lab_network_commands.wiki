# IP_lab_network_commands
ip lab network commands
1. IPCONFIG:
IPCONFIG command is used to display the IPv4, IPv6, subnet mask, default Gateway of all the network adapters in the system.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/04a42432-8c30-4971-b5fb-f0c0c4bdee0c)

Sub parameters of ipconfig:-
 * IPCONFIG /all :--  Similar to IPCONFIG, it provide extra details like DNS Server Address, DHCP Server Address, IP's expiration Period.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/129fe5eb-2eca-45ff-9dff-ceb5362cc3f8)

* IPCONFIG /release:-- This command is used to erase the current IP Information for a specified network Adapter.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/af780fb9-9af5-4094-9d55-7501473fad21)

*IPCONFIG /renew :-- This command is used to renew the IP Information that is erased using the release command.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/f3c4e1d3-bab5-4ca1-856d-b008cbeb95eb)

*IPCONFIG /displaydns : -- This command is used to display the DNS Information of the websites that is stored in the DNS Resolver Cache.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/53122652-af62-4367-b3fe-4e3147dcf0e6)

* IPCONFIG /flushdns : -- This command is used to clear or fulsh the DNS Information of the Website that is Stored in the DNS Resolver Cache
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/a7bd58a4-c3dd-4954-81ef-e5bf18aac621)

*IPCONFIG /registerdns :-- This command manually registers DNS Record for the specific Network Adapter.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/f22ac759-97a3-43e5-b226-65e30c9ddf20)


2.PING 
PING Command is used to test the reachability of the Host in the IP Network by sending the ICMP Packets.
Parameters of ping:-
 * ping -n :This command is used to test the reachability of the website and including a flag of -n specifies the count of ICMP Packet need to be sent.

* ping -w :This command also serves the same purpose of PING Command, additionally we are adding 3000 ms which specifies the timeout of the packet to drop if there's no reply from the host after the specified time. The Default Value is 1000 millisecond (ie) 1 second

* ping -l : Similar to PING Command,  we are add a flag -l 64 which specifies the size of the ICMP Packets in Bytes. The Default Packet size is 32 Bytes.

* ping -f : Allows fragmentation, mainly used for data loss and checks the receiver's capacity upto which extent it receives the data
  
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/e40988c6-15d6-4ee2-96ef-7448562ae35e)

![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/10ce34f3-68a7-4cd9-a095-98f05c4afaa4)


3. Tracert:
   displays the number of hops/systems between the source and destination (ie) how many devices it traverses during the entire transmission.
   
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/c6d1e279-b682-424c-87df-c33d6bc5c80b)


4. Nslookup:
   Utilized to obtain information about domain names or IP addresses.
   
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/d97b5ff9-edfb-4d73-bd57-5b4e7ecd05b3)

   
5. Netstat: displays network-related information of a system.
    
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/663f1514-c3fb-4a33-af9b-255d9ca06af3)

   Parameters of netstat commands:
*netstat: Displays a list of active connections, both incoming and outgoing.
*netstat -a: Shows all active connections and listening ports.
*netstat -n: Displays numerical addresses and port numbers, instead of resolving them to hostnames.
*netstat -p: Shows the process ID (PID) associated with each network connection.
*netstat -r: Displays the routing table, showing the network routes.
*netstat -s: Provides statistics for various protocols, such as TCP, UDP, IP, and ICMP.
*netstat -e: Displays the detailed information about the network traffic and statistics related to the Ethernet interface.
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/9b44158c-37b3-46a2-92c5-4ada558dcb69)
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/36b2177b-6456-4dd6-8f06-2d5baeb90fdb)
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/5425401a-bd0f-4585-b6b6-8082aeadbade)
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/336bcfe7-d112-4ab2-b926-2661ee1475b2)
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/dc4d3057-bed6-4d4d-b623-4a385010ed83)

6. ARP:
 ARP -a:
    Used to view the current ARP (Address Resolution Protocol) cache on a system. ARP is a protocol used to map IP addresses to MAC (Media Access Control) addresses on a local network. The ARP cache stores the associations between IP addresses and MAC addresses for devices on the same network.
   
![image](https://github.com/adithya-9801/IP_lab_network_commands/assets/103358857/bea2af2f-dfae-4fe5-8f59-3cfa6da42e36)

