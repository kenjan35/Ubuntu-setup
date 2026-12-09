## Setup
#### Add inet addr

To add an IP address to interface eth0:

```sh
sudo ip addr add ip_address/mask dev eth0
```

Activate the interface:

```sh
sudo ip link set eth0 up
```

#### Set up the bridge and vxlan

Create bridge

```sh
ip link add br0 type bridge
```

Activate br0 interface

```sh
ip link set br0 up
```

Create vxlan in eth0

```sh
/sbin/ip link add vxlan10 type vxlan id 10 dev eth0 remote ip_address_other/mask dstport 4789
```
*Note: We need to specify /sbin/ip because busybox contains an old version and incomplete, which can't set id into 10 and dstport into 4789.*

Activate vxlan10 interface

```sh
ip link set vxlan10 up
ip link set vxlan10 master br0
```

To show some details about interface

```sh
ip -d show link
```

## Terminology
**Virtual Extensible Local-Area Networks (VXLAN)**: Internet Engineering Task Force (IETF) network virtualization technology standard. They allow a single physical network to be shared by multiple different organizations, or "tenants", without any one tenant being able to see the network traffic of any other. ([HPE doc](https://www.hpe.com/emea_europe/en/what-is/vxlan.html))
