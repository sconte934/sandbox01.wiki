### Example on r1

* sudo vi /etc/hosts
```
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

127.0.1.1	r1
```
* sudo vi /etc/hostname
```
r1
```
* sudo hostname r1
* sudo vi /etc/frr/daemons
```
# This file tells the frr package which daemons to start.
#
# Entries are in the format: <daemon>=(yes|no|priority)
#   0, "no"  = disabled
#   1, "yes" = highest priority
#   2 .. 10  = lower priorities
# Read /usr/share/doc/frr/README.Debian for details.
#
# Sample configurations for these daemons can be found in
# /usr/share/doc/frr/examples/.
#
# ATTENTION:
#
# When activation a daemon at the first time, a config file, even if it is
# empty, has to be present *and* be owned by the user and group "frr", else
# the daemon will not be started by /etc/init.d/frr. The permissions should
# be u=rw,g=r,o=.
# When using "vtysh" such a config file is also needed. It should be owned by
# group "frrvty" and set to ug=rw,o= though. Check /etc/pam.d/frr, too.
#
# The watchfrr daemon is always started. Per default in monitoring-only but
# that can be changed via /etc/frr/daemons.conf.
#
zebra=yes
bgpd=yes
ospfd=yes
ospf6d=no
ripd=no
ripngd=no
isisd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
vrrpd=no
```
* systemctl restart frr
* sudo vtysh
```
Hello, this is FRRouting (version 4.0+cl3u15).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

r1# configure terminal
r1(config)# interface swp2
r1(config-if)#  ip ospf network point-to-point
r1(config-if)# interface swp3
r1(config-if)#  ip ospf network point-to-point
r1(config-if)# router bgp 10
r1(config-router)#  neighbor 10.10.254.2 remote-as 10
r1(config-router)#  neighbor 10.10.254.2 update-source 10.10.254.1
r1(config-router)#  neighbor 10.10.254.3 remote-as 10
r1(config-router)#  neighbor 10.10.254.3 update-source 10.10.254.1
r1(config-router)#  neighbor 10.10.254.4 remote-as 10
r1(config-router)#  neighbor 10.10.254.4 update-source 10.10.254.1
r1(config-router)#  address-family ipv4 unicast
r1(config-router-af)#   network 10.10.10.0/24
r1(config-router-af)#   neighbor 10.10.254.2 next-hop-self
r1(config-router-af)#   neighbor 10.10.254.3 next-hop-self
r1(config-router-af)#   neighbor 10.10.254.4 next-hop-self
r1(config-router-af)#  exit-address-family
r1(config-router)# router ospf
r1(config-router)#  passive-interface default
r1(config-router)#  no passive-interface swp2
r1(config-router)#  no passive-interface swp3
r1(config-router)#  network 0.0.0.0/0 area 0
r1(config-router)# end
r1# write memory
Note: this version of vtysh never writes vtysh.conf
Building Configuration...
Integrated configuration saved to /etc/frr//frr.conf
[OK]
r1# 
```
### Example on r2

* sudo vi /etc/hosts
```
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

127.0.1.1	r2
```
* sudo vi /etc/hostname
```
r2
```
* sudo hostname r2
* sudo vi /etc/frr/daemons
```
# This file tells the frr package which daemons to start.
#
# Entries are in the format: <daemon>=(yes|no|priority)
#   0, "no"  = disabled
#   1, "yes" = highest priority
#   2 .. 10  = lower priorities
# Read /usr/share/doc/frr/README.Debian for details.
#
# Sample configurations for these daemons can be found in
# /usr/share/doc/frr/examples/.
#
# ATTENTION:
#
# When activation a daemon at the first time, a config file, even if it is
# empty, has to be present *and* be owned by the user and group "frr", else
# the daemon will not be started by /etc/init.d/frr. The permissions should
# be u=rw,g=r,o=.
# When using "vtysh" such a config file is also needed. It should be owned by
# group "frrvty" and set to ug=rw,o= though. Check /etc/pam.d/frr, too.
#
# The watchfrr daemon is always started. Per default in monitoring-only but
# that can be changed via /etc/frr/daemons.conf.
#
zebra=yes
bgpd=yes
ospfd=yes
ospf6d=no
ripd=no
ripngd=no
isisd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
vrrpd=no
```
* systemctl restart frr
* sudo vtysh
```
Hello, this is FRRouting (version 4.0+cl3u15).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

r2# configure terminal
r2(config)# interface swp1
r2(config-if)#  ip ospf network point-to-point
r2(config-if)# interface swp2
r2(config-if)#  ip ospf network point-to-point
r2(config-if)# router bgp 10
r2(config-router)#  neighbor 10.10.254.1 remote-as 10
r2(config-router)#  neighbor 10.10.254.1 update-source 10.10.254.2
r2(config-router)#  neighbor 10.10.254.3 remote-as 10
r2(config-router)#  neighbor 10.10.254.3 update-source 10.10.254.2
r2(config-router)#  neighbor 10.10.254.4 remote-as 10
r2(config-router)#  neighbor 10.10.254.4 update-source 10.10.254.2
r2(config-router)# router ospf
r2(config-router)#  passive-interface default
r2(config-router)#  no passive-interface swp1
r2(config-router)#  no passive-interface swp2
r2(config-router)#  network 0.0.0.0/0 area 0
r2(config-router)# end
r2# write memory
Note: this version of vtysh never writes vtysh.conf
Building Configuration...
Integrated configuration saved to /etc/frr//frr.conf
[OK]
r2# 
```
### Example on r3

* sudo vi /etc/hosts
```
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

127.0.1.1	r3
```
* sudo vi /etc/hostname
```
r3
```
* sudo hostname r3
* sudo vi /etc/frr/daemons
```
# This file tells the frr package which daemons to start.
#
# Entries are in the format: <daemon>=(yes|no|priority)
#   0, "no"  = disabled
#   1, "yes" = highest priority
#   2 .. 10  = lower priorities
# Read /usr/share/doc/frr/README.Debian for details.
#
# Sample configurations for these daemons can be found in
# /usr/share/doc/frr/examples/.
#
# ATTENTION:
#
# When activation a daemon at the first time, a config file, even if it is
# empty, has to be present *and* be owned by the user and group "frr", else
# the daemon will not be started by /etc/init.d/frr. The permissions should
# be u=rw,g=r,o=.
# When using "vtysh" such a config file is also needed. It should be owned by
# group "frrvty" and set to ug=rw,o= though. Check /etc/pam.d/frr, too.
#
# The watchfrr daemon is always started. Per default in monitoring-only but
# that can be changed via /etc/frr/daemons.conf.
#
zebra=yes
bgpd=yes
ospfd=yes
ospf6d=no
ripd=no
ripngd=no
isisd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
vrrpd=no
```
* systemctl restart frr
* sudo vtysh
```
Hello, this is FRRouting (version 4.0+cl3u15).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

r3# configure terminal
r3(config)# interface swp1
r3(config-if)#  ip ospf network point-to-point
r3(config-if)# interface swp2
r3(config-if)#  ip ospf network point-to-point
r3(config-if)# router bgp 10
r3(config-router)#  neighbor 10.10.254.1 remote-as 10
r3(config-router)#  neighbor 10.10.254.1 update-source 10.10.254.3
r3(config-router)#  neighbor 10.10.254.2 remote-as 10
r3(config-router)#  neighbor 10.10.254.2 update-source 10.10.254.3
r3(config-router)#  neighbor 10.10.254.4 remote-as 10
r3(config-router)#  neighbor 10.10.254.4 update-source 10.10.254.3
r3(config-router)# router ospf
r3(config-router)#  passive-interface default
r3(config-router)#  no passive-interface swp1
r3(config-router)#  no passive-interface swp2
r3(config-router)#  network 0.0.0.0/0 area 0
r3(config-router)# end
r3# write memory
Note: this version of vtysh never writes vtysh.conf
Building Configuration...
Integrated configuration saved to /etc/frr//frr.conf
[OK]
r3# 
```
### Example on r4

* sudo vi /etc/hosts
```
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

127.0.1.1	r4
```
* sudo vi /etc/hostname
```
r4
```
* sudo hostname r4
* sudo vi /etc/frr/daemons
```
# This file tells the frr package which daemons to start.
#
# Entries are in the format: <daemon>=(yes|no|priority)
#   0, "no"  = disabled
#   1, "yes" = highest priority
#   2 .. 10  = lower priorities
# Read /usr/share/doc/frr/README.Debian for details.
#
# Sample configurations for these daemons can be found in
# /usr/share/doc/frr/examples/.
#
# ATTENTION:
#
# When activation a daemon at the first time, a config file, even if it is
# empty, has to be present *and* be owned by the user and group "frr", else
# the daemon will not be started by /etc/init.d/frr. The permissions should
# be u=rw,g=r,o=.
# When using "vtysh" such a config file is also needed. It should be owned by
# group "frrvty" and set to ug=rw,o= though. Check /etc/pam.d/frr, too.
#
# The watchfrr daemon is always started. Per default in monitoring-only but
# that can be changed via /etc/frr/daemons.conf.
#
zebra=yes
bgpd=yes
ospfd=yes
ospf6d=no
ripd=no
ripngd=no
isisd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
vrrpd=no
```
* systemctl restart frr
* sudo vtysh
```
Hello, this is FRRouting (version 4.0+cl3u15).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

r4# configure terminal
r4(config)# interface swp1
r4(config-if)#  ip ospf network point-to-point
r4(config-if)# interface swp2
r4(config-if)#  ip ospf network point-to-point
r4(config-if)# router bgp 10
r4(config-router)#  neighbor 10.10.254.1 remote-as 10
r4(config-router)#  neighbor 10.10.254.1 update-source 10.10.254.4
r4(config-router)#  neighbor 10.10.254.2 remote-as 10
r4(config-router)#  neighbor 10.10.254.2 update-source 10.10.254.4
r4(config-router)#  neighbor 10.10.254.3 remote-as 10
r4(config-router)#  neighbor 10.10.254.3 update-source 10.10.254.4
r4(config-router)#  address-family ipv4 unicast
r4(config-router-af)#   neighbor 10.10.254.1 next-hop-self
r4(config-router-af)#   neighbor 10.10.254.2 next-hop-self
r4(config-router-af)#   neighbor 10.10.254.3 next-hop-self
r4(config-router-af)#  exit-address-family
r4(config-router)# router ospf
r4(config-router)#  passive-interface default
r4(config-router)#  no passive-interface swp1
r4(config-router)#  no passive-interface swp2
r4(config-router)#  network 0.0.0.0/0 area 0
r4(config-router)# end
r4# write memory
Note: this version of vtysh never writes vtysh.conf
Building Configuration...
Integrated configuration saved to /etc/frr//frr.conf
[OK]
r4# 
```
### Verification Commands
* show ip route
* show ip route connected
* show ip route ospf
* show ip ospf neighbor
* show ip route bgp
* show ip bgp summary
