**OSPF Packet:**

1. Hello
2. Database Description (DBD)
3. Link State Request (LSR)
4. Link State Update (LSU)
5. L.S. Acknowledgement (LSAck)

### Hello
* Używany do wykrywania i utrzymywania sąsiedztwa między routerami.
* Zawiera m.in . ID routera, czas trwania relacji, maskę sieciową, listę znanych sąsiadów.
* Wysyłany na multicats 224.0.0.5
* Wysyłany cyklicznie (domyślnie co 10 sekund na Ethernet).