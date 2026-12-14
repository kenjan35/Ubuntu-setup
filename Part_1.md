## Setup
### Setup host
#### Create the Dockerfile
We use Alpine because it contains busybox by default.

*Note: BusyBox - The Swiss Army Knife of Embedded Linux*

*- Syntax:*
  busybox <applet> [arguments...]

*BusyBox combines tiny versions of many common UNIX utilities into a single small executable.*
*It provides minimalist replacements for most of the utilities you usually find in GNU coreutils, util-linux, etc.*

*You can also invoke BusyBox by issuing a command as an argument on the command line. For example, entering:*
  /bin/busybox ls*

```sh
FROM alpine:3.20.10

RUN apk add --no-cache busybox-extras \
  iputils \
  iproute2 \
  tcpdump \
  curl

CMD ["/bin/sh"]
```

#### Build the Docker image

Use the following command:

```sh
docker build -t alpine-host .
```

Then test it:

```sh
docker run -it alpine-host
```

To see if it's running:

```sh
docker ps
```

*Note: You must remove all container before delete image.*

#### Use it in GNS3

1- Run:

```sh
gns3
```

2- Go to Edit -> Preferences -> Docker -> Docker containers -> New -> Follow steps

*For the container's name, GNS3 add the number automatically*

#### Add inet addr

To add an IP address to interface eth0:

```sh
sudo ip addr add ip_address/mask dev eth0
```

Activate the interface:

```sh
sudo ip link set eth0 up
```

### Setup router
#### Documentation

[Quagga](https://openmaniak.com/fr/quagga_tutorial.php) or [FRRouting](https://frrouting.org/doc/)

*Note: FRR is a fork of Quagga with: active development, better protocol support, bug fixes, modern features.*

#### Create the Dockerfile

```sh
FROM alpine:3.20.10

RUN apk add --no-cache frr \
	tini \
	util-linux \
	iproute2 \
	iputils \
	tcpdump \
	curl

COPY tools/init.sh /usr/lib/frr/docker-start

RUN chmod +x /usr/lib/frr/docker-start

ENTRYPOINT ["/sbin/tini", "--"]

CMD ["/usr/lib/frr/docker-start"]
```

*Note: iproute2 contains: ip, ss(socket statics), tc(trafiic control), bridge(bridge configuration), ip rule.*
*iputils contains: ping, arping, tracepath, clockdiff.*
*tcpdump: network packet capture tool*

#### Create init.sh

```sh
#!/bin/sh

/usr/lib/frr/zebra -d -F traditional -A 127.0.0.1 -s 90000
/usr/lib/frr/bgpd -d -F traditional -A 127.0.0.1
/usr/lib/frr/ospfd -d -F traditional -A 127.0.0.1
/usr/lib/frr/isisd -d -F traditional -A 127.0.0.1
/usr/lib/frr/mgmtd -d

exec tail -f /dev/null
```

**-F** stands for **Features**, so the daemon use all traditional feature with this option. By default, FRR 10 migrated to a modern architecture based on YANG (language for modeling standards datas) and try to use this profile.

**-A** stands for **Address** to specify IP address in which the daemon is listening to. Administrator use localhost to avoid access for external people.

## Working
### BGP

An Autonomous System is usually:
- a cloud provider,
- a large company,
- or a university network.
Examples:
- Cloudflare
- Google
- Orange
Each AS has an **ASN** (Autonomous System Number), like *AS13335* for Cloudflare.

Routers inside a company usually use protocols like:
- OSPF
- IS-IS
- RIP
These are Interior Gateway Protocols (IGP).

But between companies/ISPs on the Internet, we use BGP.

BGP's job is:
"How can I reach network X, and through which ASes?" (Autonomous System)

**Example**

Imagine this:
```
[Your Network AS65001]
          |
      ISP A AS64500
          |
      ISP B AS64510
          |
    Google AS15169
```

Google advertises:

```
8.8.8.0/24 is reachable from AS15169
```

ISP B receives it and adds itself:

```
AS64510 AS15169
```

ISP A receives it:

```
AS64500 AS64510 AS15169
```

Your router finally receives:

```
AS65001 -> AS64500 -> AS64510 -> AS15169
```

This sequence is called the **AS_PATH.**

#### 1. Neighbors establish a session
Two routers become BGP peers (neighbors).

They use:
- TCP
- Port 179
First they exchange:
- ASN
- capabilities
- timers
- route information
Example:

```
Router A <----TCP 179----> Router B
```

#### 2. Routers exchange routes
A router advertises:
- destination prefixes,
- path attributes.
Example:
```
Network: 10.0.0.0/24
AS_PATH: 64500 64510
NEXT_HOP: 192.0.2.1
```

#### 3. Best path selection
A router may receive multiple routes to the same destination.

BGP chooses the "best" one using attributes.

Common order (simplified):
1. Highest LOCAL_PREF
2. Shortest AS_PATH
3. Lowest MED
4. eBGP over iBGP
5. Lowest IGP cost
6. Oldest route
7. Lowest router ID


#### Important BGP attributes
AS_PATH
List of ASes crossed.

Used to:
- avoid loops,
- prefer shorter paths.
Example:
```
64500 64510 15169
```

**NEXT_HOP**

IP address of the next router to reach the destination.
LOCAL_PREF
Used inside an AS.

Higher value = preferred route.

Example:
```
ISP1 LOCAL_PREF 200
ISP2 LOCAL_PREF 100
```

Traffic prefers ISP1.

**MED (Multi Exit Discriminator)**

Suggests which entry point another AS should use.

Lower MED is preferred.

**eBGP vs iBGP**
* eBGP (External BGP)

Between different ASes.

```
AS65001 <-> AS64500
```

* iBGP (Internal BGP)

Inside the same AS.
```
AS65001 router1 <-> AS65001 router2
```

Used so all routers inside an AS know external routes.

#### Why BGP is different from OSPF

OSPF tries to find:
- shortest path,
- fastest convergence.
BGP focuses on:
- policies,
- business decisions,
- scalability.

#### Loop prevention

BGP prevents loops using AS_PATH.

If a router sees its own ASN in the path:
64500 64510 65001 64520

and it is AS65001, it rejects the route.

## Terminology
**FRRouting (FRR)**: IP routing protocol suite for Unix and Linux platforms.
FRR includes protocol daemons for Border Gateway Protocol (BGP), Intermediate System to Intermediate System (IS-IS), Label Distribution Protocol (LDP), Open Shortest Path First (OSPF), Protocol-Independent Multicast (PIM), and Routing Information Protocol (RIP).

**Border Gateway Protocol (BGP)**: set of rules that determine the best network routes for data transmission on the internet.
Border Gateway Protocol (BGP) works using a mechanism called *peering*. Border Gateway Protocol (BGP) makes the internet work through data routing. BGP routing is critical because, at its core, the internet is made of hundreds of thousands of autonomous systems.
An **autonomous system** is a smaller network under the control of a single administrative entity.([AWS doc](https://aws.amazon.com/what-is/border-gateway-protocol/))

**Open Shortest Path First (OSPF)**: interior gateway protocol (IGP) that routes packets within a single autonomous system (AS).
OSPF uses link-state information to make routing decisions, making route calculations using the shortest-path-first (SPF) algorithm (also referred to as the Dijkstra algorithm).([Juniper doc](https://www.juniper.net/documentation/us/en/software/junos/ospf/topics/topic-map/ospf-overview.html))

**Intermediate System to Intermediate System (IS-IS)**: powerful and versatile routing protocol that plays a crucial role in the networking world. IS-IS operates by dividing the network into areas. These areas help manage large networks by limiting the scope of routing updates, which improves efficiency and scalability. ([Spoto doc](https://cciedump.spoto.net/newblog/understanding-is-is:-a-deep-dive-into-intermediate-system-to-intermediate-system-routing-protocol.html))

**Routing Information Protocol (RIP)**: designed to help routers determine the best path for sending data packets across a network. It can be replaced by OSPF.
