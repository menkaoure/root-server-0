#### General Overview (Grafik not correct, to be adapted!) 

         Internet
             |
      Netcup Gateway
         152.53.180.1
             |
             |
     ┌─────────────────┐
     │ Proxmox Host    │
     │ Public NIC:     │
     │ nic0 / vmbr0    │
     │ Host IP:        │
     │ 152.53.181.88/22│
     │                 │
     │ vmbr1 (bridge)  │ <── route 159.195.88.97 → vmbr1
     │                 │
     │ vmbr2 (bridge)  │ ──> private LAN 10.10.10.0/24 NAT
     └─────────────────┘
             |
             |
     ┌───────────────┐
     │ Guest VM      │
     │ Public NIC:   │
     │ ens19 / vmbr1 │
     │ Public IP:    │
     │ 159.195.88.97 │
     │ Default GW:   │
     │ 152.53.180.1  │
     │               │
     │ Private NIC:  │
     │ eth0 / vmbr2  │
     │ 10.10.10.4/24 │
     └───────────────┘

     

     Internet 🌐
                  

#### Host with main public IP, VM with additional IP
```
# host network config
# /etc/network/interfaces

auto lo
iface lo inet loopback

auto nic0
iface nic0 inet static
	address 152.53.181.88/22
	gateway 152.53.180.1

auto vmbr0
iface vmbr0 inet static
	address 152.53.181.88/22
	bridge-ports none
	bridge-stp off
	bridge-fd 0
	up ip route add 159.195.88.97/32 dev vmbr0

auto vmbr1
iface vmbr1 inet manual
	address 10.10.10.1/24
	bridge-ports none
	bridge-stp off
	bridge-fd 0

        post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
	post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o nic0 -j MASQUERADE
	post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o nic0 -j MASQUERADE
source /etc/network/interfaces.d/*
```

```
# Guest VM with additional IP
# /etc/netplan/50-cloud-init.yaml

network:
  version: 2
  ethernets:
    eth0:
      match:
        macaddress: "bc:24:11:1a:0e:66"
      addresses:
      - "10.10.10.4/24"
      nameservers:
        addresses:
        - 46.38.225.230
        search:
        - local
      dhcp6: false
      set-name: "eth0"
    eth1:
      match:
        macaddress: "bc:24:11:36:b7:e2"
      addresses:
      - "159.195.88.97/32"
      nameservers:
        addresses:
        - 1.1.1.1
        - 8.8.8.8 
        search:
        - local
      set-name: "eth1"
      routes:
      - on-link: true
        to: "default"
        via: "152.53.181.88"
```

```sh
# ip route on Host
ip route
default via 152.53.180.1 dev nic0 proto kernel onlink 
10.10.10.0/24 dev vmbr1 proto kernel scope link src 10.10.10.1 
152.53.180.0/22 dev nic0 proto kernel scope link src 152.53.181.88 
152.53.180.0/22 dev vmbr0 proto kernel scope link src 152.53.181.88 
159.195.88.97 dev vmbr0 scope link

# ip route on guest vm
ip route
default via 152.53.181.88 dev eth1 proto static onlink 
10.10.10.0/24 dev eth0 proto kernel scope link src 10.10.10.4
```

In the web interface (:8006), dont forget to associate the internet facing interface of guest VM with the vmbr0 bridge
