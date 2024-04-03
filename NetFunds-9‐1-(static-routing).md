In this lab we used the cisco CLI to create static routing tables for each router. The basic idea behind static routing is that you record the network address you want to advertise, the subnet of said network, and then the gateway IP needed to reach that network.

In practice, routing tables is fairly easy. When you start out in the terminal you'll be privilege 0, so first you want to type 'enable' and then 'config' to reach the configuration interface. After that, you'll be entering in routes using the command format:
> ip route <dest net address> <subnet mask> <next gateway IP>

So for example if I want to advertise the 192.168.13.0 network, which has a router connected to my router with the IP 1.2.3.4 then I'd type:
> ip route 192.168.13.0 255.255.255.0 1.2.3.4

This obviously get difficult quickly the larger your network gets.
The most important troubleshooting detail I picked up is making sure you see 'Router(config)' in front of your input-line. If you don't see that, then exit out to base privilege and enter 'enable' then 'config'.