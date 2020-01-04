### Example for r1

* sudo vi /etc/network/interfaces

```
# The loopback network interface
auto lo
iface lo inet loopback
    address 10.10.254.1/32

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

* sudo vi /etc/network/interfaces

```
# The loopback network interface
auto lo
iface lo inet loopback
    address 10.10.254.2/32

# The primary network interface
auto eth0
iface eth0 inet dhcp

# r2 point to point link to r1
auto swp1
iface swp1
    address 10.10.250.2/30

# r2 point to point link to r4
auto swp2
iface swp2
    address 10.10.250.9/30
```
* sudo ifreload -a

### Example for r3

* sudo vi /etc/network/interfaces

```
# The loopback network interface
auto lo
iface lo inet loopback
    address 10.10.254.3/32

# The primary network interface
auto eth0
iface eth0 inet dhcp

# r3 point to point link to r1
auto swp1
iface swp1
    address 10.10.250.6/30

# r3 point to point link to r4
auto swp2
iface swp2
    address 10.10.250.13/30
```
* sudo ifreload -a

### Example for r4

* sudo vi /etc/network/interfaces

```
# The loopback network interface
auto lo
iface lo inet loopback
    address 10.10.254.4/32

# The primary network interface
auto eth0
iface eth0 inet dhcp

# Place port "swp1" in vlan 10 
auto swp3
iface swp3

auto vlan10
iface vlan10
    bridge-ports swp3
    bridge-vlan-aware no
    address 10.10.250.17/28

# r4 point to point link to r2
auto swp1
iface swp1
    address 10.10.250.10/30

# r4 point to point link to r3
auto swp2
iface swp2
    address 10.10.250.14/30
```
* sudo ifreload -a

### Verification commands
* ifconfig 
* ifconfig -a