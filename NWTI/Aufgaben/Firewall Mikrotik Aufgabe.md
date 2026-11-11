
```routeros
/ip address
add address=192.168.10.1/24 comment=User interface=ether1 network=192.168.10.0
add address=192.168.20.1/24 comment=IT-Admins interface=ether2 network=192.168.20.0
add address=10.0.10.1/24 comment=Webserver interface=ether3 network=10.0.10.0

/ip firewall filter
add action=accept chain=forward dst-address=10.0.10.10 dst-port=80,443 protocol=tcp src-address=192.168.10.0/24
add action=accept chain=forward dst-address=10.0.10.10 dst-port=80,443 protocol=tcp src-address=192.168.20.0/24
add action=accept chain=forward dst-address=10.0.10.10 icmp-options=8:0 protocol=icmp src-address=192.168.10.0/24
add action=accept chain=forward dst-address=10.0.10.10 icmp-options=8:0 protocol=icmp src-address=192.168.20.0/24
add action=accept chain=forward connection-state=established,related
add action=reject chain=input
add action=reject chain=output
add action=reject chain=forward
```
