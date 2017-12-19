NAT example is a fully functional network address translation program written entirely in userspace using YANFF. To run it it is necessary to configure two interfaces, one for private network and another for public. NAT example supports multiple private-public interface pairs, but this instruction describes running NAT with just one pair.

The following applies to running YANFF example on two virtual machines which can be brought up using `vagrant up` command in vagrant directory. This command creates two virtual machines yanff-0 and yanff-1 connected with two virtual network cables on interfaces enp0s8 and enp0s9. In DPDK these interfaces are bound on port 0 and 1.

Let our yanff-0 machine interface enp0s8 be private network, yanff-0 machine interface enp0s9 be public network, and yanff-1 be the NAT host. First it is necessary to configure static IP addresses on private and public interfaces on yanff-0. By default VMs are started up with network ports bound to DPDK driver. It is necessary to either reboot yanff-0 or execute command `unbindports` on it. After that command `ifconfig -a` should show interfaces enp0s8 and enp0s9 with unassigned IPs.

Network manager is not installed on VMs by default, so we are using classic Ubuntu network configuration. Create two files in /etc/network/interfaces.d:
File 10-enp0s8.cfg:
> iface enp0s8 inet static
> address 192.168.14.2
> netmask 255.255.255.0
> broadcast 192.168.14.255
and file 10-enp0s9.cfg:
