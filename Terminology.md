**FRRouting (FRR)**: IP routing protocol suite for Unix and Linux platforms.
FRR includes protocol daemons for Border Gateway Protocol (BGP), Intermediate System to Intermediate System (IS-IS), Label Distribution Protocol (LDP), Open Shortest Path First (OSPF), Protocol-Independent Multicast (PIM), and Routing Information Protocol (RIP).

**Border Gateway Protocol (BGP)**: set of rules that determine the best network routes for data transmission on the internet.
Border Gateway Protocol (BGP) works using a mechanism called *peering*. Border Gateway Protocol (BGP) makes the internet work through data routing. BGP routing is critical because, at its core, the internet is made of hundreds of thousands of autonomous systems.
An autonomous system is a smaller network under the control of a single administrative entity.([AWS doc](https://aws.amazon.com/what-is/border-gateway-protocol/))

**Open Shortest Path First (OSPF)**: interior gateway protocol (IGP) that routes packets within a single autonomous system (AS).
OSPF uses link-state information to make routing decisions, making route calculations using the shortest-path-first (SPF) algorithm (also referred to as the Dijkstra algorithm).([Juniper doc](https://www.juniper.net/documentation/us/en/software/junos/ospf/topics/topic-map/ospf-overview.html))

**Intermediate System to Intermediate System (IS-IS)**: powerful and versatile routing protocol that plays a crucial role in the networking world. IS-IS operates by dividing the network into areas. These areas help manage large networks by limiting the scope of routing updates, which improves efficiency and scalability. ([Spoto doc](https://cciedump.spoto.net/newblog/understanding-is-is:-a-deep-dive-into-intermediate-system-to-intermediate-system-routing-protocol.html))

**Virtual Extensible Local-Area Networks (VXLAN)**: Internet Engineering Task Force (IETF) network virtualization technology standard. They allow a single physical network to be shared by multiple different organizations, or "tenants", without any one tenant being able to see the network traffic of any other. ([HPE doc](https://www.hpe.com/emea_europe/en/what-is/vxlan.html))

**Routing Information Protocol (RIP)**: designed to help routers determine the best path for sending data packets across a network. It can be replaced by OSPF.
