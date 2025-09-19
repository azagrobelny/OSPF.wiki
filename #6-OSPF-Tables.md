### Neighbor Table
* Zawiera informacje o sąsiadujących routerach OSPF, z którymi nawiązano relację
* Zawiera listę tylko directly connected OSPF Router
* Używana do monitorowania stanu sąsiadów i wymiany informacji LSDB.
* Każdy wpis zawiera m.in ID sąsiada, stan relacji (np. Full, Init), adres IP sąsiada.

<img width="390" height="190" alt="obraz" src="https://github.com/user-attachments/assets/700b2c36-ab23-454b-b5a6-8f1c70272b21" />
<img width="554" height="186" alt="obraz" src="https://github.com/user-attachments/assets/853d06ed-e310-46c5-a3dd-c0e56f92f93f" />


### Topology Table (LSDB)
* Zawiera pełną topologię sieci OSPF w obrębie danego obszaru (area).
* Tworzona na podstawie LSA (Link-State Advertisements), czyli ogłoszeń o stanie łączy.
* Wszystkie routery w tym samym obszarze mają identyczną LSDB.
<img width="438" height="237" alt="obraz" src="https://github.com/user-attachments/assets/dd806dbe-92d8-42f1-84e4-90604504b51c" />


### Routing Table
* Zawiera najlepsze trasy do wszystkich znanych sieci docelowych.
* Tworzona na podstawie wyników obliczeń algorytmu SPF.
* Używana do faktycznego przesyłania pakietów IP.
* Może zawierać trasy z różnych źródeł (OSPF, statyczne, RIP, itd.), ale OSPF ma swój własny typ wpisów.
<img width="488" height="141" alt="obraz" src="https://github.com/user-attachments/assets/475b2f6a-e26e-4211-800f-2156ac1f7739" />
