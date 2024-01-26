In this lab we used wireshark to capture ping packets. The ipconfig /all command was useful for finding the default gateway.
What is a MAC address and what are its components?
How to get a MAC address.
What is Wireshark and how to use it. 
How to find a protocol in Wireshark.

A MAC address is assigned to each NIC card to help identify devices on a network. It is comprised of 12 hexadecimal numbers. The MAC address comes with your NIC card, so it doesn't need to be assigned like an IPv4 address. 

Wireshark is a packet sniffing tool that allows you to view and analyze the traffic flowing through a network interface. You simply turn it on, let it record however much traffic you want, and then you stop it. You can analyze the packets in real time, or after the fact. You can find a specific protocol in Wireshark simply by using a filter. For example, if you wanted to look for packets using the ICMP protocol, you'd type 'icmp' into the filter bar.