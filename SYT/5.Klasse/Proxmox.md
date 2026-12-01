Proxmox bietet einen Free to use Hypervisor aus Österreich.

Zentraler Punkt: Storage, wo sollen die Festplatten der virtuellen Gräte liegen und in welcher Form.
1 Möglichkeit: Storage im Server selbst.
2 Möglichkeit: Storage getrennt vom Server (SAN Storage Area Network, Festplatte über Glasfaser = fiber channel), Schwierigkeit die art wie die Daten gespeichert sind, muss shared filesystem sein, weil mehrere Maschinen gleichzeitig zugreifen. Es muss also culster aware sein. 

Level: stellt es dem hypervisor Blöcke (wie eine wirkliche Festplatte) oder file (Also Dateien)
Shared: ist es dafür gedacht, dass mehrere gleichzeitig darauf zugreifen
Snapshots: Kann man den zustand einer virtuellen Maschine speichern

festplatten auf raid none
zfs mit der Option RAID 1

LACP auf linux (nic0, nic1)
virtuellen switch der vlan aware ist
2 virtuelle Maschinen (in unterschiedlichen vlans)

Arten Netzwerkschnittstellen zu managen:

- NetworkManager (grafisch oder /etc/NetworkManager)
- ifup /etc/network/interfaces
- netplan

local-zfs: ist für die virtuellen Maschinen 


Cluster - Create Cluster - Cluster Name: studit-cluster - Cluster Network (sollte produktiv eine eigene physische Verbindung sein)

Join information kopieren, und bei anderem server verwenden um cluster zu joinen

in einem storage - iso images - download from url


uefi - gespeichert auf zfs; para virt; 10 gig; 2 Corse; 2gig ram; bridge vmbr0; vlan 17 (ist unter Hardware - Netzwerk ...);
network console plugin: nach netzwerk config kann man "continue installation using ssh"
Qemu guest agent: aktiv
Start at boot (Wenn cluster startet, startet auch die vm): no

bevor man installation fertigstelt: execute shell; pubkey in authorized_keys kopieren; CTRL + D zu verlassen der Shell

RMB - Migrate - auf anderen server
RMB - Convert to template - RMB - clone: Linked Clone (arbeitet von snapshoot weiter, kann bei großen Daten sinnvoll sein), Full Clone (Macht volle Kopie)

vim /etc/hostname