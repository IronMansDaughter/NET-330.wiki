# Small Enterprise Configuration 
- all commands are provided below to make future set up easier

## 1. Configure Hospital Router

      enable

      configure terminal

**Enable routing**

      ip routing

**Add VLANs to Router**

      vlan 2

      name Clinic

      vlan 3

      name Visitor

      vlan 4

      name Office

      vlan 5

      name Counseling

**Add IP addresses to VLAN interfaces**

      interface Vlan2

      ip address 10.2.0.1 255.255.255.0

      no shutdown

      interface Vlan3

      ip address 10.3.0.1 255.255.255.0

      no shutdown

      interface Vlan4

      ip address 10.4.0.1 255.255.255.0

      no shutdown

      interface Vlan5

      ip address 10.5.0.1 255.255.255.0

      no shutdown

**Configure trunk ports to connect to core switches**

      interface GigabitEthernet0/1

      switchport mode trunk

      switchport trunk allowed vlan all

      end

## 2. Configure North-Core Switch (similar for South-Core)

      enable

      configure terminal

**Add VLANs**

      vlan 2

      name Clinic

      vlan 3

      name Visitor

      vlan 4

      name Office

      vlan 5

      name Counseling

**Configure trunk ports to connect router and edge switch**

      interface GigabitEthernet0/1

      switchport mode trunk

      switchport trunk allowed vlan all

      end

## 3. Configure North Wing Edge Switch (similar for South Wing)

      enable

      configure terminal

**Assign ports to Clinic VLAN**

      interface range FastEthernet0/1 - 6

      switchport mode access

      switchport access vlan 2

**Assign ports to Visitor VLAN**

      interface range FastEthernet0/7 - 10

      switchport mode access

      switchport access vlan 3

**Assign ports to Office VLAN**

      interface range FastEthernet0/11 - 16

      switchport mode access

      switchport access vlan 4

**Configure trunk port to connect core switch**

      interface GigabitEthernet0/1

      switchport mode trunk

      switchport trunk allowed vlan all

      end

## 4. Configure Data-Center-Core Switch

      enable

      configure terminal

**Only uses VLAN 1, so minimal config required**

      end

## 5. Configure DHCP Server

      enable

      configure terminal

**Assign DHCP server proper address**

      interface Vlan1

      ip address 10.1.0.2 255.255.255.0

      no shutdown

**Create DHCP pools for the client VLANs**

      ip dhcp pool Clinic

      network 10.2.0.0 255.255.255.0

      default-router 10.2.0.1

      dns-server [DNS_IP]

      exit



      ip dhcp pool Visitor

      network 10.3.0.0 255.255.255.0

      default-router 10.3.0.1

      dns-server [DNS_IP]

      exit



      ip dhcp pool Office

      network 10.4.0.0 255.255.255.0

      default-router 10.4.0.1

      dns-server [DNS_IP]

      exit



      ip dhcp pool Counseling

      network 10.5.0.0 255.255.255.0

      default-router 10.5.0.1

      dns-server [DNS_IP]

      exit

**To get DHCP working, configure the IP Helper address on the router**

     interface Vlan2

     ip helper-address [DHCP_SERVER_IP]

     exit



     interface Vlan3

     ip helper-address [DHCP_SERVER_IP]

     exit



     interface Vlan4

     ip helper-address [DHCP_SERVER_IP]

     exit



     interface Vlan5

     ip helper-address [DHCP_SERVER_IP]

     exit


     end

## 6. Configure Clients in North Wing Edge (similar for other VLANs)

- Ensure that the client PCs are set to obtain IP addresses automatically (DHCP) and connected to the correct ports for their respective VLANs.

## 7. Configure DNS

      enable

      configure terminal

**Assign appropriate IP address to the DNS server**

      interface Vlan1

      ip address [DNS_SERVER_IP] 255.255.255.0

      no shutdown

**Enable DNS services**

      ip dns server

**Create A Records for your two servers**

      ip host ns.station-number-word.com [DNS_SERVER_IP]

      ip host dhcp.station-number-word.com [DNS_SERVER_IP]

      end