### Stany sąsiedztwa
1. Down 
2. Init
3. Two-way
4. Exstart
5. Exchange
6. Loading
7. Full 


**Down** – Router wysyła pakiety Hello na multicastowy adres 224.0.0.5 (AllSPFRouters), informując o swojej obecności w sieci. Pola adresów DR i BDR w danym obszarze zawierają wartość 0.0.0.0.

**Init** – Router oczekuje na odpowiedź od innych routerów pracujących w tym samym obszarze. Okres oczekiwania zazwyczaj wynosi czterokrotność timera pakietu Hello (na routerach Cisco jest to 10 sekund). Z odebranych pakietów router dowiaduje się o adresach DR i BDR. Jeśli nie otrzyma takiej informacji, rozpoczyna proces wyboru nowego DR i BDR. Router z najwyższym ID zostaje wybrany na DR. Zwycięzca elekcji dodaje nowy router do swojej tablicy topologii oraz wysyła swoje ID wraz z listą wszystkich znanych sąsiadów.

**Two-way** – Nowo dołączony router widzi swoje ID w uzyskanej liście sąsiadów, co powoduje nawiązanie poprawnego sąsiedztwa między routerami.

**Exstart** – Bazując na adresie IP, router o wyższym adresie uzyskuje pierwszeństwo w rozpoczęciu procedury wymiany informacji.

**Exchange** – Routery wymieniają się pakietami DDP (Database Description Packet). Ponieważ nowy router nie ma żadnej wiedzy o topologii obszaru poza bezpośrednio sąsiadującymi urządzeniami, otrzymuje ją od DR, który wysyła serię pakietów DDP zawierających informacje o obszarze. Przyłączone sieci nazywane są linkami.

**Loading** – Ponieważ pakiety DDR zawierają tylko zsumowane informacje o połączeniach, nowy router może potrzebować dodatkowych informacji o konkretnym łączu. Wysyła wtedy żądanie LSR (Link State Request) do DR i oczekuje odpowiedzi w postaci pakietu LSU (Link State Update).

**Full** – Wszystkie routery posiadają taką samą bazę topologii oraz znają wszystkie linki w danym obszarze.