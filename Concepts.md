# Network Concepts

## IPv4 vs IPv6 
| IPv4 | IPv6|
| -----|-----|
| IPv4 uses a 32-bit address space which provides 4,294,967,296 (2^32) unique addresses, but large blocks are reserved for special networking methods | IPv6 uses a 128-bit address, theoretically allowing 2^128, or approximately 3.4×10^38 addresses. <br />The actual number is slightly smaller, as multiple ranges are reserved for special use or completely excluded from use |
| IPv4 is a connectionless protocol, and operates on a best-effort delivery model | IPv6 provides other technical benefits in addition to a larger addressing space. In particular, it permits hierarchical address allocation methods that facilitate route aggregation across the internet, and thus limit the expansion of routing tables |

## Classful Network Architecture vs Classless Inter-Domain Routing

IPv4 addresses were traditionally divided into five different “classes”, named A through E, meant to differentiate segments of the available addressable IPv4 space. These are defined by the first four bits of each address. You can identify what class an IP address belongs to by looking at these bits.

Here is a translation table that defines the addresses based on their leading bits:

* **Class A**

  * 0--- : If the first bit of an IPv4 address is “0”, this means that the address is part of class A. This means that any address from **0.0.0.0** to **127.255.255.255** is in class A.

* **Class B**

  * **10--** : Class B includes any address from **128.0.0.0** to **191.255.255.255**. This represents the addresses that have a “1” for their first bit, but don’t have a “1” for their second bit.

* **Class C**

  * **110-** : Class C is defined as the addresses ranging from **192.0.0.0** to **223.255.255.255**. This represents all of the addresses with a “1” for their first two bits, but without a “1” for their third bit.

* **Class D**

  * **1110** : This class includes addresses that have “111” as their first three bits, but a “0” for the next bit. This address range includes addresses from **224.0.0.0** to **239.255.255.255**.

* **Class E**

  * **1111** : This class defines addresses between **240.0.0.0** and **255.255.255.255**. Any address that begins with four “1” bits is included in this class.


The process of dividing a network into smaller network sections is called subnetting.

