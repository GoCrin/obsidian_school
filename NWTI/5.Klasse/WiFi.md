# Geschichte
Verschiedenen Netzwerktopologien
die 1. Lans waren Bustopologien mit dem Koax-Standard (Ethernet). Wurde thinwire ethernet genannt. Es wurde 10BASE2 ethernet verwendet (2 für 2 Drähtigeverbindung) (T für twisted pair).

Bei der Bustopologie empfängt jeder alle Daten (behandelt sie aber in der Regel, nur wenn es seine Mac-Adresse betrifft. im promiscuous Modus hört der Rechner alles).

## CSMA/CD 
Steht für das Verfahren: **Carrier Sense Multiple Access/Collision Detection**

Wurde früher bei Koaxial-Kabeln verwendet. Heute wird nicht mehr verwendet, weil die Anzahl der Teilnehmer stark limitiert ist. Es ist fehleranfällig z.B. wenn jemand seinen Rechner absteckt entstehen Reflexionen und dadurch Kollisionen.

Der Ablauf ist wie folgt:
Während man sendet, hört man zu und wenn man nicht genau das "hört" was man schickt, schickt jemand anderes auch und es enstehen Kollisionen (oder Interferenz). Eine Nachricht muss mindestens so lang sein, dass sie das Kabelende erreicht, damit man entfernte Kollisionen während dem Senden erkennen kann. Erkennt man eine Kollision, hört man auf zu senden und schickt ein jam signal, damit alle im Netz wissen, dass eine Kollision stattgefunden hat. Sie warten zufällig lang und senden dann weiter

_TL:DR_ Alle Busteilnehmer können mitbekommen, dass eine Kollision stattgefunden hat


Twisted pair hat 4 Paare, wobei 2 verwendet wurden. Eines für Senden und eines für Empfangen. Man muss die Kabel auskreuzen, weil sonst 2 Rechner am selben Kabelpaar senden, und nichts empfangen. 

# WiFi
## CSMA/CA

CA: Collision Avoidance 

Es werden Elektromagnetische Wellen und es ist ein shared Medium (Alle Teilen es sich). Im WLAN verbindet ein Accesspoint (AP) alle Teilnehmer. Die Wellen haben eine begrenzte Reichweite (abhängig von: Sendeleistung, Frequenz, Umgebung). 

Im unterschied zum Beispiel mit Koaxial-Kabel, weiß hier nur der AP ob das Medium frei ist.

Der Client schaut ob aus seiner Sicht das Medium frei ist, wenn das so ist schickt der Client ein RTS (Request to send) an den AP. Der AP schickt (wenn das Medium frei ist) ein CTS (Clear to send). Der Client wartet auf dieses CTS, wenn er das nicht bekommt, fängt er nach einer Zeit wieder mit RTS an.


Moduliert: änderung einer physikalische größe um Informationen zu übertragen.
Um Daten zu übertragen werden z.B. die Frequenz geändert (Frequenz modulation), die Amplitude (Amplituden modulation), ...
Meistens werden Amplitude und Phase moduliert

![Image 1](Pasted_image_20261119124001.png)
_Abbildung 1 \[2,4 GHz Kanäle\]_

Ein Kanal ist 20MHz breit.
4 gleichzeitig verwenbare Kanäle 1, 5, 9, 13

## Standards (die relevanten / verbreiteten)
802.11 - WLAN

| IEEE Standard | 2,4GHz | 5GHz | 6GHz | Kanalbreite | Bruto<br>Datenübertragunsrate | wichtige<br>Features | Name     |
| ------------- | ------ | ---- | ---- | ----------- | ----------------------------- | -------------------- | -------- |
| 802.11a       |        | x    |      |             |                               |                      |          |
| ==🟡802.11b== | x      |      |      | 22MHz       | 11MBit/s                      |                      |          |
| ==🟡802.11g== | x      |      |      | 20MHz       | 54MBit/s                      |                      |          |
| 802.11n       | x      | x    |      | 20-40MHz    |                               | Kanalbüdelung, MiMo  | WiFi4    |
| 802.11ac      |        | x    |      | 160MHz      |                               | --\|\|--             | WiFi5    |
| 802.11ax      | x      | x    | x    | 160MHz      |                               | --\|\|--             | WiFi6(E) |
| 802.11be      | x      | x    | x    | 320MHz      |                               | --\|\|--             | WiFi7    |
802.11b & 802.11g, wenn möglich nicht mehr anbieten / verwenden.
Bei neueren standards ist die maximale Datenübertragunsrate utopisch hoch und deshalb quasi immer unwichtig.
Kanalbündelung macht höhere Datenübertragunsraten möglich; muss sowohl AP als auch Client unterstützen, sie machen es sich dynamisch aus; einer ist der Kontrollkanal.
Der Kontrollkanal ist der eine Kanal, der immer sichtbar ist, auch wenn der Client keine Kanalbündelung kann. Über diesen Kanal läuft auch aller WiFi overhead.

802.11n: eine Kanalbreite von 40MHz macht bei 2,4GHz kaum Sinn und wird deshalb eher bei 5GHz eingesetzt.
Bei 5GHz hat man 25 Kanäle zu verfügung, deshalb mach dort Kanalbündelung Sinn.
MiMo: mehrere Antennen die auf der gleichen Frequenz trotzdem gleichzeitig übertragen. Es müssen AP und Client unterstützen. 4x4 MiMo -> AP & Client brauchen 4 Antennen.

QAM Quatratur Amplituden Modulation ist die modernste Modulationsart: Man ändert Amplitude & Phasenverschiebung; definiert 4 Punkte für Amplitude & 4 Punkte für Phase; Man sendet diese modulierte Welle und der Empfänger berechnet welche Punkt gewählt (& gesendet) wurde;  4x4 QAM ist nur ein Beispiel in echt verwendet mehrere Punkte wie 64x64
[mcs index](https://mcsindex.com/)

Bei einem verkabelten netzwerk kann man sich physisch absichern, also das zugesperrte Gebäude damit nicht jeder seinen laptop ans Netzwerk anschließen können.
Bei WLAN kann man nicht (leicht) physisch verhindern, dass jemand ins Netz kommt, also verwendet man ein Protokoll namens **WPA** (Wi-Fi Protected Access).
Macht 2 dinge. Regelt / limitiert wer am Netzwerk teilnehmen kann zugangskontrolle. 2. Verschlüsselung nur zwischen client und AP; diese funktstrecke.
Man kann entweder mit Passwort (pre shared key oder passphrase), ist nicht praktikabel für anstallten wie Schulen, weil man das Passwort einfach teilen kann. Man kann auch nicht erkennen, wer sich verbindet.
**EAP** (Extensible Authentication Protocol) zum authentifizieren auf layer 2; wraper protokoll: es gibt viele arten wie man sich authentifieziert (Username password, ...). AP kommuniziert mit radius server.

Was man am AP kofigurieren muss:
SSID (Service Set Identifier)

Alles was man in mikrotik braucht ist unter `/interface/wifi`, alles andere ist FALSCH (oder komplett veraltet). 

wenn man viele oder keine Frequenz bei einem Channel angibt, sucht sich der AP die "beste" frequenz.
**DFS** (dynamic frequency selection) ist nicht für WiFi reserviert und wird von anderen Sachen auch verwendet. Diese Sachen haben Vorrang, weshalb man einen DFS-Check machen muss um zu erkennen, ob die Frequenzen frei sind.
```

# sollte 2 wifi's anzeigen
/interface/wifi/print


/interface/wifi/monitor wifi1

# zeigt funkeigenschaften an
/interface/wifi/radio/print

# zeigt: unterstützte Frequenzen, Kanalbreiten (bands) 
/interface/wifi/radio/print detail

# erstellt channel
/interface/wifi/channel/add band=5ghz-ax frequency=5180 width=20mhz name=Ch36_20MHz

/interface/wifi/channel/add band=2ghz-ax frequency=2412 width=20mhz name=Ch01_20MHz

/interface/wifi/security/add authentication-type=wpa2-psk passphrase=Letmein name=SecurityPSK

# wohin soll der AP traffic; auf welche bridge 
/interface/wifi/datapath/add bridge=br vlan-id=10 name=VL10

/interface/wifi/configuration/add country=Austria channel=Ch36_20MHz datapath=VL10 installation=indoor mode=ap manager=local security=SecurityPSK ssid=SOMEWLAN tx-power=1 name=ConfSome5Ghz

/interface/wifi/configuration/add country=Austria channel=Ch01_20MHz datapath=VL10 installation=indoor mode=ap manager=local security=SecurityPSK ssid=SOMEWLAN tx-power=1 name=ConfSome2Ghz

/interface/wifi/set configuration=ConfFIMI2Ghz wifi2 disabled=no
/interface/wifi/set configuration=ConfFIMI5Ghz wifi1 disabled=no

/interface/wifi/monitor wifi1,wifi2

#5ghz breiteren kanal verwenden

/interface/wifi/channel/set Ch36_20MHz width=20/40/80mhz

# 2 SSID's austrahlen
/interface/wifi/datapath/add bridge=br vlan-id=20 name=VL20
# vlan auf der Bridge erstellen
# /ip/address/add interface=VL20 address=192.168.20.1/24

/interface/wifi/configuration/add name=ConfGaeste ssid=Gaeste datapath=VL20

# wichtig: virtuelles sub-interface von wifi1
/interface/wifi/add name=wifi1-Gaeste configuration=ConfGaeste master-interface=wifi1


```
tx-power ist in [dbm](https://inst.santec.com/mw-to-dbm-conversion-calculator)

2 SSID's auszustrahlen ist relevant, wenn man VLAN's verwendet (z.B. Gästenetzwerk)

---

# Quellen

- Abbildung 1: 2,4 GHz Kanäle ([rtr.at](https://www.rtr.at/TKP/was_wir_tun/telekommunikation/spectrum/bands/2400MHz/Spektrum2400MHz.en.html) - 19.11.2026)