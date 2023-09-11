# Creating DHCP Pools

**Below are the commands to create DHCP Pools, however you can also just do it on the gui**

1. Open Packet Tracer and load your network topology.

2. Access the router or DHCP server where you want to configure DHCP.

3. Enter global configuration mode:

**configure terminal**

4. Define a DHCP pool and specify the network, subnet mask, and IP address range:

**ip dhcp pool <pool_name>**

**network <network_address> <subnet_mask>**

**range <start_ip> <end_ip>**

# Working with serverPool

Use the ip dhcp excluded-address command to exclude specific IP addresses from the pool:

**ip dhcp excluded-address <start_ip> <end_ip>**

# Assigning IP Helper Addresses

Access the interface configuration mode for the router interface connected to the subnet where the DHCP clients are located:

**interface <interface>**

Add the IP helper address to direct DHCP requests to the DHCP server's IP address:

**ip helper-address <dhcp_server_ip>**

# Troubleshooting

The only problem I had during this lab was that I accidentally typed in the wrong address when using the "ip helper-address" command, however I quickly realized my mistake and fixed it right away by using the correct DHCP server address. 
