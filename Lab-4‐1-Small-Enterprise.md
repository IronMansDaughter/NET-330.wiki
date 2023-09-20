# Configuring MLS

## Set the Hostname for the MLS:

To set the hostname for the MLS use the following commands in the Cisco CLI:  -- Example name will be West-MLS

MLS> **enable**

MLS# **configure terminal**

MLS(config)# **hostname West-MLS**

West-MLS(config)# **end**

Replace "West-MLS" with the desired hostname for your MLS.

Enable Layer 3 Routing (ip routing):

To enable Layer 3 routing on the MLS, use the following command:

shell
Copy code
West-MLS> enable
West-MLS# configure terminal
West-MLS(config)# ip routing
West-MLS(config)# end
This command activates routing functionality on the MLS.

Define Appropriate VLANs Using the CLI:

To define VLANs, you can use the vlan command. For example, to create VLAN 100 with the name "West Clinic," use the following commands:

shell
Copy code
West-MLS> enable
West-MLS# configure terminal
West-MLS(config)# vlan 100
West-MLS(config-vlan)# name West_Clinic
West-MLS(config-vlan)# end
Repeat these commands for each VLAN you want to create.

Create VLAN Interfaces for Default Gateways:

To create VLAN interfaces for default gateways, use the interface vlan command. For example, to create a VLAN interface for VLAN 100 (West Clinic) with the IP address 192.168.10.1/24, use these commands:

shell
Copy code
West-MLS> enable
West-MLS# configure terminal
West-MLS(config)# interface vlan 100
West-MLS(config-if)# ip address 192.168.10.1 255.255.255.0
West-MLS(config-if)# end
Repeat these commands for each VLAN interface you need to create.

Configure Trunk Ports to the Edge Switches:

To configure trunk ports, identify the specific interfaces connecting to the edge switches and use the switchport mode trunk command. For example, if interface GigabitEthernet1/0/1 connects to an edge switch, configure it as a trunk port:

shell
Copy code
West-MLS> enable
West-MLS# configure terminal
West-MLS(config)# interface GigabitEthernet1/0/1  (or the relevant trunk interface)
West-MLS(config-if)# switchport mode trunk
West-MLS(config-if)# end
Repeat these commands for each trunk port.

Configure Trunk Encapsulation (dot1q):

To configure the trunk encapsulation as "dot1q," use the switchport trunk encapsulation command on the trunk interfaces:

shell
Copy code
West-MLS> enable
West-MLS# configure terminal
West-MLS(config)# interface GigabitEthernet1/0/1  (or the relevant trunk interface)
West-MLS(config-if)# switchport trunk encapsulation dot1q
West-MLS(config-if)# end
Save the Configuration:

To save the configuration, use the write memory command or its shorthand version, wr:

shell
Copy code
West-MLS# write memory
This command will save the running configuration to the startup configuration, ensuring that your changes persist after a reboot.