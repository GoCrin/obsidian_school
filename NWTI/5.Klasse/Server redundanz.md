```
/interface/bridge
add name=br vlanfiltering=yes "...STP..."
/interface/bridge/port
add bridge=br interface=ether1
# ... mehrere interfaces

/interface/bridge/vlan
add bridge=br vlan-id=17 tagged=br, "uplink"
add bridge=br vlan-id=19 tagged="uplink"
# bei vlan 19 ist bridge nicht in tagged weil nix von 19 gebracut wird
# interface vlan add
```


Welche frames braucht man am router teil, mit vlan information? Jene vlans in denen das gerät selbst ein router interface in dem vlan haben soll. Alle Vlans setzt man meistens auf performance gründen nicht auf Tagged.

Warum sperrt man sich da aus: wenn man an einem Switch port verbunden ist und ein frame schickt. Der switch aktualisiert eine mac address table. Weiß in dem Beispiel schon wo der Router ist. Schaut ob der router port in der eggress liste vom vlan des Nutzers ist.

Es kommt ein Frame mit vlantag 10 zu dem Router; Am Router gibt es nichts, dass mit dem Frame umgehen kann;