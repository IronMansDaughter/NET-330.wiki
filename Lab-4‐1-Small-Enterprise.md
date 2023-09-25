# Lab Prep :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

<img width="518" alt="Screenshot 2023-09-20 at 3 25 52 PM" src="https://github.com/IronMansDaughter/NET-330/assets/90567442/563fc508-7fc9-40a0-88fe-bd3d5b3e910b">
<img width="563" alt="Screenshot 2023-09-20 at 3 26 56 PM" src="https://github.com/IronMansDaughter/NET-330/assets/90567442/78b242a4-5d25-4335-b1d4-d80fdeef70bf">

<img width="482" alt="Screenshot 2023-09-20 at 3 31 09 PM" src="https://github.com/IronMansDaughter/NET-330/assets/90567442/635c287a-e6b1-40db-92f7-53be4c564909">

# Configuring MLS :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

## Set the Hostname for the MLS:

To set the hostname for the MLS use the following commands in the Cisco CLI:  -- Example name will be West-MLS

MLS> **enable**

MLS# **configure terminal**

MLS(config)# **hostname West-MLS**

West-MLS(config)# **end**

Replace "West-MLS" with the desired hostname for your MLS.

## Enable Layer 3 Routing (ip routing):

To enable Layer 3 routing on the MLS, use the following command:

West-MLS> **enable**

West-MLS# **configure terminal**

West-MLS(config)# **ip routing**

West-MLS(config)# **end**

This command activates routing functionality on the MLS.

## Define Appropriate VLANs Using the CLI:

To define VLANs, you can use the vlan command. For example, to create VLAN 100 with the name "West Clinic," use the following commands:

West-MLS> **enable**

West-MLS# **configure terminal**

West-MLS(config)# **vlan 100**

West-MLS(config-vlan)# **name West_Clinic**

West-MLS(config-vlan)# **end**

Repeat these commands for each VLAN you want to create.

## Create VLAN Interfaces for Default Gateways:

To create VLAN interfaces for default gateways, use the interface vlan command. For example, to create a VLAN interface for VLAN 100 (West Clinic) with the IP address 192.168.10.1/24, use these commands:

West-MLS> **enable**

West-MLS# **configure terminal**

West-MLS(config)# **interface vlan 100**

West-MLS(config-if)# **ip address 192.168.10.1 255.255.255.0**

West-MLS(config-if)# **end**

Repeat these commands for each VLAN interface you need to create.

## Configure Trunk Ports to the Edge Switches:

To configure trunk ports, identify the specific interfaces connecting to the edge switches and use the switchport mode trunk command. For example, if interface GigabitEthernet1/0/1 connects to an edge switch, configure it as a trunk port:

West-MLS> **enable**

West-MLS# **configure terminal**

West-MLS(config)# **interface GigabitEthernet1/0/1**  (or the relevant trunk interface)

West-MLS(config-if)# **switchport mode trunk**

West-MLS(config-if)# **end**

Repeat these commands for each trunk port.

## Configure Trunk Encapsulation (dot1q): - May need to do before the step above

To configure the trunk encapsulation as "dot1q," use the switchport trunk encapsulation command on the trunk interfaces:

West-MLS> **enable**

West-MLS# **configure terminal**

West-MLS(config)# **interface GigabitEthernet1/0/1**  (or the relevant trunk interface)

West-MLS(config-if)# **switchport trunk encapsulation dot1q**

West-MLS(config-if)# **end**

Save the Configuration: 

To save the configuration, use the write memory command or its shorthand version, wr:

West-MLS# **write memory**

This command will save the running configuration to the startup configuration, ensuring that your changes persist after a reboot.

# Configure North and South edge switches ::::::::::::::::::

Set the Hostname for the Edge Switches:

To set the hostname for the edge switches (e.g., "hostname North-West-Wing-SW"), use the following commands in the Cisco CLI:

Switch> **enable**

Switch# **configure terminal**

Switch(config)# **hostname North-West-Wing-SW**

North-West-Wing-SW(config)# **end**

Replace "North-West-Wing-SW" with the desired hostname for your edge switch.

## Define Appropriate VLANs:

To define VLANs on the edge switches, use the vlan command. For example, to create VLAN 100 with the name "West Clinic," use the following commands:

North-West-Wing-SW> **enable**

North-West-Wing-SW# **configure terminal**

North-West-Wing-SW(config)# **vlan 100**

North-West-Wing-SW(config-vlan)# **name West_Clinic**

North-West-Wing-SW(config-vlan)# **end**

Repeat these commands for each VLAN you want to create.

## Assign Access Ports for Both VLANs:

To assign access ports for both VLANs on the switch, you need to configure individual interface settings. For example, to configure access ports on GigabitEthernet1/0/1 and GigabitEthernet1/0/2 for VLAN 100 (West Clinic) and VLAN 110 (West Admin), use the following commands:

North-West-Wing-SW> **enable**

North-West-Wing-SW# **configure terminal**

North-West-Wing-SW(config)# **interface GigabitEthernet1/0/1**

North-West-Wing-SW(config-if)# **switchport mode access**

North-West-Wing-SW(config-if)# **switchport access vlan 100**

North-West-Wing-SW(config-if)# **end**

Repeat these commands for each set of access ports and VLANs as needed.

## Configure Trunk Ports:

If there are trunk ports connecting the edge switches to the MLS or other switches, you can configure them similarly to what was done on the MLS. Identify the specific interfaces, set them to trunk mode, and configure the trunk encapsulation. For example:

North-West-Wing-SW> **enable**

North-West-Wing-SW# **configure terminal**

North-West-Wing-SW(config)# **interface GigabitEthernet1/0/3**  (or the relevant trunk interface)

North-West-Wing-SW(config-if)# **switchport mode trunk**

North-West-Wing-SW(config-if)# **switchport trunk encapsulation dot1q**

North-West-Wing-SW(config-if)# **end**

Repeat these commands for each trunk port as needed.

Save the Configuration:

To save the configuration, use the write memory command or its shorthand version, wr:

North-West-Wing-SW# **write memory**

## Cisco - Save Configuration :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

Configuration changes take effect immediately on Cisco - but they are not saved!  If you reboot without saving, the config will be lost.
To save the current configuration, the command is:

**copy running-configuration startup-configuration**     or
**copy run start **

# Pinging Screenshots

<img width="632" alt="Screenshot 2023-09-20 at 3 42 15 PM" src="https://github.com/IronMansDaughter/NET-330/assets/90567442/048a2ec4-25a4-48f0-b110-50cc94e73b50">

<img width="576" alt="Screenshot 2023-09-20 at 3 42 23 PM" src="https://github.com/IronMansDaughter/NET-330/assets/90567442/0c657472-bcb9-4868-8584-f35e6b9edbd6">

# Configuration File Link

https://docs.google.com/document/d/1jAfPrFBkKoWYeFe0GUKJx7vc7237vnAy80y1hFo5fMs/edit

