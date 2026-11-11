
Arbeitet von OSI Layer 2-7

![[Pasted image 20250331081154.png]]
![[Pasted image 20250331082228.png]]

# Software Firewall (aka. personal Firewall)

Rennt auf Endgerät

Arbeitet typischer weiße auf OSI-Layer 5 aufwärts

# Hardware Firewall

Auch bekannt als: externe Firewall, vorgelagerte Firewall, **dedizierte Firewall**

Arbeitet typischer weiße auf OSI-Layer 3 und 4

## Was schaut die Firewall an?

Meist wird nur der Header analysiert, da Daten meist verschlüsselt sind und sie so groß sind, dass es zu teuer (zeit intensiv) wäre um Daten sinnvoll zu analysieren.
### stateless inspection / packet filtering 
Schaut jedes Paket ohne Kontext an
### stateful inspection
kann Kontext, wie z.B. Antworten auf von innen gesendete Pakete, erkennen.

### deep packet inspection (Nutzdaten analyse)

Analysiert nicht nur Header sondern auch Daten des Pakets.
Ist bei verschlüsselten Daten wie eine Man-in-the-Middle-Angriff.
Der Client muss wissen, dass eine Firewall im Weg ist, damit keine Man-in-the-Middle-Attacke anschlägt. Dafür darf die Firewall nicht transparent sein und dem Client muss ein Zertifikat zu Verfügung gestellt werden das die Firewall auch hat.
**IP-Packet hat ca. 1,5 kByte**

# Transparenz

Ist die Firewall transparent, sieht ein Prozess, dass die Firewall "im Weg" ist.
Sonst sieht der Prozess nichts


# Firewall-Regeln

Meist wird etwas blockiert durchgelassen oder weiter geleitet
Meist wird alles "gelogged" aber es kann auch Regel oder Port abhängig "gelogged" werden

Regeln werden meist untereinander Sortiert die erste Regel die blockieren würde blockiert. Darunter liegende Regeln werden meist nicht weitergeleitet.
	Dies ist Hardware schonender

Bei neuerer Hardware können auch alle Einträge durchlaufen werden 

## White- vs. Blacklist

### Whitelist

* lässt grundsätzlich nichts durch außer Listeneinträge

### Blacklist


Was schaut sich die an

stateful - inspection vs stateless inspection 

das der versteht was eine verbindung ist

---

# Take 2


| Src | Dest | Von VLAN         | Zu VLAN          | Protocol |
| --- | ---- | ---------------- | ---------------- | -------- |
| Any | 80   | User / IT-Admins | Server           | TCP      |
| Any | 443  | User / IT-Admins | Server           | TCP      |
| 80  | Any  | Server           | User / IT-Admins | TCP      |
| 443 | Any  | Server           | User / IT-Admins | TCP      |
| 8   | 0    | User / IT-Admins | Server           | ICMP     |
| 0   | 0    | Server           | User / IT-Admins | ICMP     |
| Any | 22   | IT-Admins        | Server           | TCP      |
| 22  | Any  | Server           | IT-Admins        | TCP      |

# Stateful-Firewall

Verwendet IP, Port und TCP Header Daten um aufgebaute Verbindungen zu erkennen.

mikrotik
```
/system/identity/set name=Router1
/ip/firewall/filter/add action=reject chain=input
/ip/firewall/filter/add action=reject chain=output
/ip/firewall/filter/add action=reject chain=forward
/ip/firewall/filter/add action=accept chain=input src-address=192.168.20.0/24 in-interface=ether3 protocol=icmp icmp-options=8:0

/ip/firewall/filter/move numbers=4 destination=0
/ip/firewall/filter/add action=accept chain=output connections-state=established,related
```

cisco?
```
int gi3/0
ip address 10.0.10.1
no shut

! wiederholen für die anderen interfaces
! 0-99 Standard Acl (Source address filtering only)
! >=100 Extendend Acl (+ Ports und so)

end
ip access-list extended 101
do show ip acce 101
deny ip any any ! gilt so noch nicht, man muss acl noch an interface hängen
permit ip 192.168.10.0 0.0.0.255 host 10.0.10.10 eq 80
permit ip 192.168.10.0 0.0.0.255 host 10.0.10.10 eq 443

access-list 101 permit ip 192.168.10.0 0.0.0.255 host 10.0.10.10 established

6 permit icmp host 10.0.10.10 192.168.0.0 0.0.255.255 
```


IP-Tables (Im Router)
Input: Was mich selbst als Ziel hat 
Output: Alles was von mir Ausgeht
Forward: Alles was durch den Router durchgeht

Wenn man als Steam-Server Firewall regeln umgehen will, kann man z.B. seinen Server auf einem well known port (der wahrscheinlich nicht gesperrt ist) wie Port 80 anbieten, und seine eigenen Protokolle auf dem Port verwenden.