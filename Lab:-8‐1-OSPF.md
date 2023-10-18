# How To Configure OSPF
 - This Tech Journal will be based off of Lab 8-1 from Net-330-01:  https://champlain.instructure.com/courses/2088102/assignments/31053568?module_item_id=100526283

## Border Router:

       enable

       configure terminal

       router ospf 1

       network 10.23.1.0 0.0.0.7 area 0

       network 10.23.20.0 0.0.0.255 area 0

       network 10.23.40.0 0.0.0.255 area 0

## Data Center Router:

       enable

       configure terminal

       router ospf 1

       network 10.23.1.0 0.0.0.7 area 0

       network 10.23.1.20 0.0.0.3 area 0

       network 10.23.1.32 0.0.0.3 area 0

## East-Router:

       enable

       configure terminal

       router ospf 1

       network 10.23.1.21 0.0.0.3 area 0

       network 10.23.20.0 0.0.0.255 area 0

## West-Router:

       enable

       configure terminal

       router ospf 1

       network 10.23.1.34 0.0.0.3 area 0

       network 10.23.40.0 0.0.0.255 area 0

These commands configure OSPF on each router, specifying the OSPF instance number as 1. The network commands are used to tell OSPF which networks to advertise in Area 0. Adjust the network addresses and wildcard masks as needed based on your network. Additionally, you may need to save the configurations to make the OSPF settings persistent after a reboot, using the appropriate command for your router's operating system (e.g., write memory on Cisco IOS).