# Generic Configuration Steps for Routers

These steps are based off of Lab 9-2: https://champlain.instructure.com/courses/2088102/assignments/31053490?module_item_id=100526301

These configurations need to be repeated and maybe slightly tampered with on different routers

## Set Default route:

          Router(config-router)#ip route 0.0.0.0 0.0.0.0 192.168.2.1

## Configure your port interfaces and make sure they're up:

Replace the ip address and mask with whatever yours is for that port

         Router enable 

         Router#conf t

         Router(config)#interface FastEthernet 0/1

         Router(config-if)#ip address 192.168.2.2 255.255.255.252

         Router(config-if)#no shutdown

## On to OSPF:

         Router(config-if)#router ospf 1

         Router(config-router)#log-adjacency-changes

Sometimes this is optional - I didn't do this for couple routers and it still worked

         Router(config-router)#network 172.16.10.0 0.0.0.255 area 0

         Router(config-router)#network 172.16.10.0 0.0.0.3 area 0

         Router(config-router)#default-information originate

## Finally onto BGP:

         Router(config-router)#router bgp 3033

         Router(config-router)#bgp log-neighbor-changes

         Router(config-router)#no synchronization

Aight so the address is the one that belongs to the port that you are going to next(aka the opposite from the router you are programming rn) and then the "1010" is just the network [AS] number

         Router(config-router)#neighbor 192.168.2.1 remote-as 1010

         Router(config-router)#redistribute ospf 1
