**OSPF Packet:**

1. Hello
2. Database Description (DBD)
3. Link State Request (LSR)
4. Link State Update (LSU)
5. Link-State Acknowledgment (LSAck)

### Hello
* Używany do wykrywania i utrzymywania sąsiedztwa między routerami.
* Zawiera m.in . ID routera, czas trwania relacji, maskę sieciową, listę znanych sąsiadów.
* Wysyłany na multicats 224.0.0.5
* Wysyłany cyklicznie (domyślnie co 10 sekund na Ethernet).

### Database Description (DBD)
* Przesyła zsumowane informacje o zawartości LSDB (Link-State Database).
* Używany podczas synchronizacji baz danych między sąsiadami.
* Zawiera nagłówki LSA, ale nie pełne informacje.

### Link State Request (LSR)
* Żądanie pełnych informacji o konkretnych LSA, które router chce poznać.
* Wysyłany po otrzymaniu DBD, gdy router zauważy brakujące lub starsze wpisy.

### Link State Update (LSU)
* Przesyła pełne informacje o LSA.
* Może zawierać wiele LSA w jednym pakiecie.
* Używany do aktualizacji LSDB u sąsiadów

### Link-State Acknowledgment (LSAck)
* Potwierdzenie odbioru LSA.
* Zapobiega retransmisji tych samych danych.
* Może potwierdzać wiele LSA jednocześnie.

