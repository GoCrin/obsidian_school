---
aliases:
---
Link Aggregation Control Protocol, definiert in **802.3ad**

Schafft mehr Bandbreite und Redundanz. Alle Frames nach einer gewissen Hash-policy werden über den gleichen Link, wodurch ein einzelner Client nichts von der "gewonnenen" Bandbreite mitbekommen würde.

Portchannel

Hash-policy:
- Layer 2
- Layer 3
- Layer 2 + 3
- (Ports \[Layer 4\])

Entschieden wie die Frames auf die Links aufgeteilt werden wird mit: 
Hash mod Anzahl der Links

Als 1. dieses bonding von min. 2 ports machen und dann zu einer bridge hinzufügen
```
// sender policy, wenn der switch was bekommt geht er so damit um und sendet es weiter



/interface/bonding/add mode=802.3ad transmit-hash-policy=layer-2-and-3 name=MeinBond slaves=ether1,ether2 lacp-rate=1

/interface/bridge/add name=br
/interface/bridge/port/add bridge=br interface=MeinBond
```

```
enable
conf t

port-channel load-balance src-dst-ip

interface port-channel 10
	switchport mode access
	! oder: switchport trunk encapsulation dot1q
	! switchport mode trunk
end

int gi0/0
channel-group 10 mode active

int gi0/1
channel-group 10 mode active
```

zum Testen 2 clients pro Seite (weil ein client immer dasselbe Kabel verwendet) mit iperf3

```bash
# 1. Gerät
# -s für Server
iperf3 -s


# 2. Gerät
# -c für Client
iperf3 -p 5001 -c 10.0.0.1
```