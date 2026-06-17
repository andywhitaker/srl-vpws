# SR Linux VPWS Lab

## Topology
![topology](images/topology.png)

## Lab Description
This lab demonstrates VPWS on SR Linux using EVPN-MPLS Segment Routing. In this lab there are two routers: `srl1` and `srl2` with clients connected which are separated by a layer 3 router. The client ports are joined together using VPWS allowing both clients to behave as if directly connected.

One benefit of VPWS in EVPN is there is no need for mac learning or multiple route types. In an EVPN VPWS environment the type-1 EVPN routes are all that is needed for signaling which devices belong to the same circuit.

> [!IMPORTANT]
> VPWS requires specific hardware platform support. This lab is built using 7250 IXR-X1b devices which do require an SR Linux license file to boot in Containerlab. If you do not have a license file you may obtain one by reaching out to your Nokia Sales Engineer.


## Containerlab Deployment

```
╭─────────┬───────────────────────────────────────────┬─────────┬───────────────────╮
│   Name  │                 Kind/Image                │  State  │   IPv4/6 Address  │
├─────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client1 │ linux                                     │ running │ 172.20.20.4       │
│         │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::4 │
├─────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ client2 │ linux                                     │ running │ 172.20.20.2       │
│         │ ghcr.io/srl-labs/network-multitool:latest │         │ 3fff:172:20:20::2 │
├─────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ core    │ nokia_srlinux                             │ running │ 172.20.20.5       │
│         │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::5 │
├─────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ srl1    │ nokia_srlinux                             │ running │ 172.20.20.3       │
│         │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::3 │
├─────────┼───────────────────────────────────────────┼─────────┼───────────────────┤
│ srl2    │ nokia_srlinux                             │ running │ 172.20.20.6       │
│         │ ghcr.io/nokia/srlinux:26.3.2              │         │ 3fff:172:20:20::6 │
╰─────────┴───────────────────────────────────────────┴─────────┴───────────────────╯
```

## Validation
### Client Pings
You should be able to ping from the `client1` device to the `client2` device.

``` bash
docker exec -it client1 bash
```

``` bash
[*]─[client1]─[/]
└──> ping -c 5 192.168.1.2
PING 192.168.1.2 (192.168.1.2) 56(84) bytes of data.
64 bytes from 192.168.1.2: icmp_seq=1 ttl=64 time=2.58 ms
64 bytes from 192.168.1.2: icmp_seq=2 ttl=64 time=0.953 ms
64 bytes from 192.168.1.2: icmp_seq=3 ttl=64 time=0.958 ms
64 bytes from 192.168.1.2: icmp_seq=4 ttl=64 time=0.778 ms
64 bytes from 192.168.1.2: icmp_seq=5 ttl=64 time=1.20 ms

--- 192.168.1.2 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4016ms
rtt min/avg/max/mdev = 0.778/1.292/2.576/0.655 ms
```
### IS-IS Adjacencies
IS-IS is used to exchange the system0 interface addresses and MPLS labels. You can validate the ISIS adjacencies are formed:

```
--{ running }--[  ]--
A:root@core# show network-instance protocols isis adjacency
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Network Instance: default
Instance        : underlay
Instance Id     : 0
+----------------+--------------------+-----------------+------------+--------------+-------+--------------------------+--------------------+
| Interface Name | Neighbor System Id | Adjacency Level | Ip Address | Ipv6 Address | State |     Last transition      | Remaining holdtime |
+================+====================+=================+============+==============+=======+==========================+====================+
| ethernet-1/1.0 | 0010.0100.1001     | L2              | 10.1.10.1  | ::           | up    | 2026-06-17T06:04:47.900Z | 22                 |
| ethernet-1/2.0 | 0020.0200.2002     | L2              | 10.2.10.2  | ::           | up    | 2026-06-17T06:04:46.800Z | 21                 |
+----------------+--------------------+-----------------+------------+--------------+-------+--------------------------+--------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Adjacency Count: 2
-----------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

### MPLS Tunnels
You can validate the segment-routing tunnel-tables.

```
--{ running }--[  ]--
A:root@core# show network-instance default tunnel-table
-----------------------------------------------------------------------------------------------------------------------------------------------------------
IPv4 tunnel table of network-instance "default"
-----------------------------------------------------------------------------------------------------------------------------------------------------------
+------------------------+----------------+----------+-----+----------+---------+--------------------------+---------------+---------------+
|      IPv4 Prefix       |  Tunnel Type   |  Tunnel  | FIB |  Metric  | Prefere |       Last Update        |   Next-hop    |   Next-hop    |
|                        |                |    ID    |     |          |   nce   |                          |    (Type)     |               |
+========================+================+==========+=====+==========+=========+==========================+===============+===============+
| 1.1.1.1/32             | sr-isis        | 16002    | Y   | 10       | 11      | 2026-06-17T06:04:54.279Z | 10.1.10.1     | ethernet-     |
|                        |                |          |     |          |         |                          | (mpls)        | 1/1.0         |
| 2.2.2.2/32             | sr-isis        | 16003    | Y   | 10       | 11      | 2026-06-17T06:04:54.280Z | 10.2.10.2     | ethernet-     |
|                        |                |          |     |          |         |                          | (mpls)        | 1/2.0         |
+------------------------+----------------+----------+-----+----------+---------+--------------------------+---------------+---------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------
2 SR-ISIS tunnels, 2 active, 0 inactive
-----------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------
IPv6 tunnel table of network-instance "default"
-----------------------------------------------------------------------------------------------------------------------------------------------------------
<no_entries>
-----------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

### BGP Neighbors
EVPN routs are shared using BGP. You can validate the BGP neighbor statuses.

```
--{ running }--[  ]--
A:root@core# show network-instance protocols bgp neighbor
-----------------------------------------------------------------------------------------------------------------------------------------------------------
BGP neighbor summary for network-instance "default"
Peer flags: see legend after the summary when applicable.
-----------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------
+-----------------+-------------------------+-----------------+------+---------+--------------+--------------+------------------------------------+
|    Net-Inst     |          Peer           |      Group      | Flag | Peer-AS |    State     |    Uptime    |      AFI/SAFI [Rx/Active/Tx]       |
|                 |                         |                 |  s   |         |              |              |                                    |
+=================+=========================+=================+======+=========+==============+==============+====================================+
| default         | 1.1.1.1                 | evpn-peer       | S    | 100     | established  | 0d:0h:10m:35 | evpn [1/0/1]                       |
|                 |                         |                 |      |         |              | s            |                                    |
| default         | 2.2.2.2                 | evpn-peer       | S    | 100     | established  | 0d:0h:10m:32 | evpn [1/0/1]                       |
|                 |                         |                 |      |         |              | s            |                                    |
+-----------------+-------------------------+-----------------+------+---------+--------------+--------------+------------------------------------+
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Summary:
2 configured neighbors, 2 configured sessions are established, 0 disabled peers
0 dynamic peers
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Peer flag legend:
  S   Static neighbor

--{ running }--[  ]--
```

### Type-1 EVPN Routes
The VPWS information is exchanged usinig EVPN type-1 routes.

```
--{ running }--[  ]--
A:root@core# show network-instance protocols bgp routes evpn route-type summary
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Show report for the BGP route table of network-instance "*"
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Status codes: u=used, *=valid, >=best, x=stale, b=backup, w=unused-weight-only
Origin codes: i=IGP, e=EGP, ?=incomplete
-----------------------------------------------------------------------------------------------------------------------------------------------------------
BGP Router ID: 10.10.10.10      AS: 100      Local AS: 100
-----------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------
Type 1 Ethernet Auto-Discovery Routes
+--------+---------------------+--------------------------------+------------+---------------------+--------+---------------------+---------------------+
| Status | Route-distinguisher |              ESI               |   Tag-ID   |      neighbor       | Path-  |      Next-hop       |        Label        |
|        |                     |                                |            |                     |   id   |                     |                     |
+========+=====================+================================+============+=====================+========+=====================+=====================+
| *>     | 1.1.1.1:1           | 00:00:00:00:00:00:00:00:00:00  | 1          | 1.1.1.1             | 0      | 1.1.1.1             | 21001               |
| *>     | 2.2.2.2:1           | 00:00:00:00:00:00:00:00:00:00  | 1          | 2.2.2.2             | 0      | 2.2.2.2             | 21001               |
+--------+---------------------+--------------------------------+------------+---------------------+--------+---------------------+---------------------+
2 Ethernet Auto-Discovery routes 0 used, 2 valid, 0 stale
0 MAC-IP Advertisement routes 0 used, 0 valid, 0 stale
0 Inclusive Multicast Ethernet Tag routes 0 used, 0 valid, 0 stale
0 Ethernet Segment routes 0 used, 0 valid, 0 stale
0 IP Prefix routes 0 used, 0 valid, 0 stale
0 Selective Multicast Ethernet Tag routes 0 used, 0 valid, 0 stale
0 Selective Multicast Membership Report Sync routes 0 used, 0 valid, 0 stale
0 Selective Multicast Leave Sync routes 0 used, 0 valid, 0 stale
-----------------------------------------------------------------------------------------------------------------------------------------------------------

--{ running }--[  ]--
```

### Wireshark
When pinging between the clients you may capture the packets using wireshark and validate the MPLS labels on the wire. In this lab there should be one label within the range 16001-16999 used to forward the packets between nodes and a second label within the range of 21001-21999 to indicate the network-instance the traffic belongs to when the packet arrives at the destination router:

![wireshark](images/wireshark.png)