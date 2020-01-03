### Example for r1

* sudo vi /etc/network/interfaces

```
# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet dhcp

# Place port "swp1" in vlan 10 
auto swp1
iface swp1

auto vlan10
iface vlan10
    bridge-ports swp1
    bridge-vlan-aware no
    address 10.10.10.1/24

# r1 point to point link to r2
auto swp2
iface swp2
    address 10.10.250.1/30

# r1 point to point link to r3
auto swp3
iface swp3
    address 10.10.250.5/30
```
* sudo ifreload -a

### Example for r2

### Example for r3

### Example for r4

### Verification commands
* ifconfig 
* ifconfig -a

