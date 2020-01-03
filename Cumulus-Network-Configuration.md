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

```

* sudo ifupdown -a