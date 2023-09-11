# Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

To enter privileged EXEC mode: **enable** 

To enter global configuration mode: **configure terminal or config t**

To enter interface configuration mode: **interface <interface> (e.g., interface GigabitEthernet0/1)**

To exit from a configuration mode and return to the previous mode: **exit**

To exit to the initial EXEC mode: **end or exit**

You can determine your current mode by looking at the router's or switch's prompt. **For example, # means you are in privileged EXEC mode. If the prompt ends in (config)#, you are in global configuration mode.**

# Commands to create VLANs on a switch

To enter VLAN configuration mode: **vlan <vlan_id>**

To name a VLAN: **name <vlan_name>**

To assign interfaces to a VLAN: **interface range <interface_range> and switchport access vlan <vlan_id>**

# Setting access and trunk ports on a switch

To set an access port: **switchport mode access and switchport access vlan <vlan_id>**

To set a trunk port: **switchport mode trunk and switchport trunk allowed vlan <vlan_list>**

# Configure interfaces in "ranges"

To configure multiple interfaces at once: **interface range <interface_range>**

For example: **interface range GigabitEthernet0/1 - 24**