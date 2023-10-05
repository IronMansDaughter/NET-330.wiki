# Configuring Router Interfaces:

**On Router 1:**

Configure FastEthernet0/0 with IP address 192.168.0.1/24:

       R1(config)# interface FastEthernet0/0

       R1(config-if)# ip address 192.168.0.1 255.255.255.0

       R1(config-if)# no shutdown

Configure Serial0/0/0 with IP address 30.0.0.1/8:

       R1(config)# interface Serial0/0/0

       R1(config-if)# ip address 30.0.0.1 255.0.0.0

       R1(config-if)# no shutdown

**On Router 2:**

Configure FastEthernet0/0 with IP address 20.0.0.1/8:

       R2(config)# interface FastEthernet0/0

       R2(config-if)# ip address 20.0.0.1 255.0.0.0

       R2(config-if)# no shutdown

Configure Serial0/0/0 with IP address 30.0.0.2/8:

       R2(config)# interface Serial0/0/0

       R2(config-if)# ip address 30.0.0.2 255.0.0.0

       R2(config-if)# no shutdown

## Configuring Routing on Router 1:

**Set the Default Route (Gateway of Last Resort) to Router 2:**

       R1(config)# ip route 0.0.0.0 0.0.0.0 30.0.0.2

## Configure PAT on Router 1:

**Define "Inside" and "Outside" interfaces:**

For the "Inside" interface (e.g., FastEthernet0/0):

      Router1(config)# interface FastEthernet0/0

      Router1(config-if)# ip nat inside

      Router1(config-if)# exit

For the "Outside" interface (e.g., Serial0/0/0):

      Router1(config)# interface Serial0/0/0

      Router1(config-if)# ip nat outside

      Router1(config-if)# exit

Create an Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120):

      R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

Create an access-list that defines which internal IP's can use the Public IP pool "test":

      R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255

Assign the pool and access rule to the interface with a nat statement 

      R1(config)# ip nat inside source list 1 pool test overload

To verify PAT, go to R1 and use the show ip nat translations command:

      R1# sh ip nat translations