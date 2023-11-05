All of the configuration commands and text below are based off of Homework Lab 11-1 Cisco Access-List Assignment: https://champlain.instructure.com/courses/2088102/assignments/31053526

# Configuring a Standard ACL:

Here are the commands for configuring a Standard ACL on router R3:

Access Router R3:

          enable

          configure terminal

          Create a standard named ACL called STND-1:

          ip access-list standard STND-1

Add a statement that denies any packets with a source address of 192.168.11.0/24:

          deny 192.168.11.0 0.0.0.255

Permit all other traffic (since there's an implicit "deny all" at the end of the ACL):

          permit any

Apply the ACL STND-1 as a filter on packets entering R3 through Serial interface 0/0/0 (adjust the interface as needed):

          interface Serial0/0/0

          ip access-group STND-1 in

Save the configuration on router R3:

          end

          write memory

# Configuring an extended ACL:

Here are the commands for configuring an Extended ACL on router R2 to block traffic from the 192.168.10.0/24 network to the host 200.200.200.1:

Access Router R2:

          enable

          configure terminal

Create a named extended ACL called EXTEND-1:

          ip access-list extended EXTEND-1

In extended ACL configuration mode, create the necessary statements to block traffic from the 192.168.10.0/24 network to the host 200.200.200.1:

          deny ip source 192.168.10.0 0.0.0.255 host 200.200.200.1

Permit all other traffic (since there's an implicit "deny all" at the end of the ACL):

          permit ip any any

Apply the ACL EXTEND-1 as a filter on outbound packets leaving R2 through Serial interface 0/0/0 (adjust the interface as needed):

          interface Serial0/0/0

          ip access-group EXTEND-1 out

Save the configuration on router R2:

          end

          write memory


# Creating an extended ACL that denies access from the ISP to the File Server, allows Mail access to the Mail Server, and allows Web access to the Web Server. Here are the commands:

Access Router R1:

          enable

          configure terminal

Create a named extended ACL (You can use a different name):

          ip access-list extended BONUS-ACL-ACTIVITY

          Deny all access from the ISP to the File Server (192.168.20.210):

          deny ip any host 192.168.20.210

Allow access to the Mail Server (192.168.20.200) for SMTP (port 25) traffic:

          permit tcp any host 192.168.20.200 eq 25

Allow access to the Web Server (192.168.20.201) for HTTP (port 80) traffic:

          permit tcp any host 192.168.20.201 eq 80
 
Permit all other traffic (optional, as there's an implicit "deny all" at the end of the ACL):

          permit ip any any

Apply the ACL as a filter on the Serial 0/0/0 interface (connecting to the ISP) as inbound:

          interface Serial0/0/0

          ip access-group BONUS-ACL-ACTIVITY in

Save the configuration on router R1:

          end

          write memory