# Network Concepts

## IPv4 vs IPv6 
IP addresses allow network resources to be reached through a network interface. Each IP address must be unique on its own network. Networks can be isolated from one another, and they can be bridged and translated to provide access between distinct networks. A system called **Network Address Translation (NAT)**, allows the addresses to be rewritten when packets traverse network borders to allow them to continue on to their correct destination. This allows the same IP address to be used on multiple, isolated networks while still allowing these to communicate with each other if configured correctly.

| IPv4 | IPv6|
| -----|-----|
| IPv4 uses a 32-bit address space which provides 4,294,967,296 (2^32) unique addresses, but large blocks are reserved for special networking methods | IPv6 uses a 128-bit address, theoretically allowing 2^128, or approximately 3.4×10^38 addresses. <br />The actual number is slightly smaller, as multiple ranges are reserved for special use or completely excluded from use |
| IPv4 is a connectionless protocol, and operates on a best-effort delivery model | IPv6 provides other technical benefits in addition to a larger addressing space. In particular, it permits hierarchical address allocation methods that facilitate route aggregation across the internet, and thus limit the expansion of routing tables |
| Represented generally in decimal dot separated format <br /> ex: 192.68.0.10 | IPv6 is generally written out as eight segments of four hexadecimal digits <br /> ex: 1203:8fe0:fe80:b897:8990:8a7c:99bf:323d or ...:18bc::ff... or ...:bc:... |

## Classful Network Architecture

IPv4 addresses were traditionally divided into five different “classes”, named A through E, meant to differentiate segments of the available addressable IPv4 space. These are defined by the first four bits of each address. You can identify what class an IP address belongs to by looking at these bits.

Here is a translation table that defines the addresses based on their leading bits:

| Class &nbsp;&nbsp;&nbsp; | Description |
| ------      | ----------- |
| Class E <img width=50/>| **1111** : This class defines addresses between **240.0.0.0** and **255.255.255.255**. Any address that begins with four “1” bits is included in this class. <br /> Class E addresses are reserved for future and experimental use, and are largely not used |
| Class D  &nbsp;&nbsp;&nbsp;| **1110** : This class includes addresses that have “111” as their first three bits, but a “0” for the next bit. This address range includes addresses from **224.0.0.0** to **239.255.255.255**. <br /> Class D addresses are reserved for multi-casting protocols, which allow a packet to be sent to a group of hosts in one movement |
| Class C  &nbsp;&nbsp;&nbsp;| **110-** : Class C is defined as the addresses ranging from **192.0.0.0** to **223.255.255.255**. This represents all of the addresses with a “1” for their first two bits, but without a “1” for their third bit. <br /> The class C addresses used the first three octets to define the network and the last octet to define hosts within that network |
| Class B &nbsp;&nbsp;&nbsp;| **10--** : Class B includes any address from **128.0.0.0** to **191.255.255.255**. This represents the addresses that have a “1” for their first bit, but don’t have a “1” for their second bit. <br /> The class B addresses used the first two octets (the remainder of the first, and the entire second) to define the network and the rest to define the hosts on each network |
| Class A | **0---** : If the first bit of an IPv4 address is “0”, this means that the address is part of class A. This means that any address from **0.0.0.0** to **127.255.255.255** is in class A. <br /> Class A addresses used the remainder of the first octet to represent the network and the rest of the address to define hosts. This was good for defining a few networks with a lot of hosts each |

**Reserved Private Ranges**
There are also some portions of the IPv4 space that are reserved for specific uses. One of the most useful reserved ranges is the loopback range specified by addresses from **127.0.0.0** to **127.255.255.255**. This range is used by each host to test networking to itself.

Each of the normal classes also have a range within them that is used to designate private network addresses. For instance, for class A addresses, the addresses from **10.0.0.0** to **10.255.255.255** are reserved for private network assignment. For class B, this range is **172.16.0.0** to **172.31.255.255**. For class C, the range of **192.168.0.0** to **192.168.255.255** is reserved for private usage.

Any computer that is not hooked up to the internet directly (any computer that goes through a router or other NAT system) can use these addresses at will. For more details visit [IANA IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml)

### Netmasks and Subnets
The process of dividing a network into smaller network sections is called **subnetting**. By default, each network has only one subnet, which contains all of the host addresses defined within. A **netmask **is basically a specification of the amount of address bits that are used for the network portion. A **subnet mask** is another netmask within used to further divide the network.

For instance, the address `192.168.0.15` can be expressed like this, in binary:

`1100 0000 - 1010 1000 - 0000 0000 - 0000 1111`

As we described above, the network portion for class C addresses is the first 3 octets, or the first 24 bits. Since these are the significant bits that we want to preserve, the netmask would be:

`1111 1111 - 1111 1111 - 1111 1111 - 0000 0000`

This can be written in the normal IPv4 format as `255.255.255.0`

We determine the network portion of the address by applying a bitwise AND operation to between the address and the netmask. A bitwise AND operation will save the networking portion of the address and discard the host portion. The result of this on our above example that represents our network is:

`1100 0000 - 1010 1000 - 0000 0000 - 0000 0000`

This can be expressed as `192.168.0.0`. The host specification is then the difference between these original value and the host portion. In our case, the host is `0000 1111` or `15`.

The idea of subnetting is to take a portion of the host space of an address, and use it as an additional networking specification to divide the address space again.

For instance, a netmask of 255.255.255.0 as we saw above leaves us with 254 hosts in the network (you cannot end in 0 or 255 because these are reserved). If we wanted to divide this into two subnetworks, we could use one bit of the conventional host portion of the address as the subnet mask.

We can use the first bit of our host to designate a subnetwork. We can do this by adjusting the subnet mask from this:

`1111 1111 - 1111 1111 - 1111 1111 - 1000 0000`

In traditional IPv4 notation, this would be expressed as `192.168.0.128`. What we have done here is to designate the first bit of the last octet as significant in addressing the network. This effectively produces two subnetworks. The first subnetwork is from `192.168.0.1` to `192.168.0.127`. The second subnetwork contains the hosts `192.168.0.129` to `192.168.0.255`. Traditionally, the subnet itself must not be used as an address.

If we use more bits out of the host space for networking, we can get more and more subnetworks.

## Classless Inter-Domain Routing (CIDR) Notation
A system called Classless Inter-Domain Routing, or CIDR, was developed as an alternative to traditional subnetting. The idea is that you can add a specification in the IP address itself as to the number of significant bits that make up the routing or networking portion.

For example, we could express the idea that the IP address 192.168.0.15 is associated with the netmask `255.255.255.0` by using the CIDR notation of `192.168.0.15/24`. This means that the first 24 bits of the IP address given are considered significant for the network routing.

This allows us some interesting possibilities. We can use these to reference “supernets”. In this case, we mean a more inclusive address range that is not possible with a traditional subnet mask. For instance, in a class C network, like above, we could not combine the addresses from the networks `192.168.0.0` and `192.168.1.0` because the netmask for class C addresses is `255.255.255.0`.

However, using CIDR notation, we can combine these blocks by referencing this chunk as 192.168.0.0/23. This specifies that there are 23 bits used for the network portion that we are referring to.

So the first network (`192.168.0.0`) could be represented like this in binary:

`1100 0000 - 1010 1000 - 0000 0000 - 0000 0000`

While the second network (`192.168.1.0`) would be like this:

`1100 0000 - 1010 1000 - 0000 0001 - 0000 0000`

The CIDR address we specified indicates that the first 23 bits are used for the network block we are referencing. This is equivalent to a netmask of `255.255.254.0`, or:

`1111 1111 - 1111 1111 - 1111 1110 - 0000 0000`

As you can see, with this block the 24th bit can be either 0 or 1 and it will still match, because the network block only cares about the first 23 digits.

CIDR allows us more control over addressing continuous blocks of IP addresses. This is much more useful than the subnetting we talked about originally.



