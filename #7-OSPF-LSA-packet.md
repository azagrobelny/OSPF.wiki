### LSA (Link-State Advertisement) 
W protokole OSPF to pakiety zawierające informacje o topologii sieci, takie jak interfejsy routera, sąsiedzi i połączenia sieciowe, które są rozsyłane przez routery w tym samym obszarze OSPF


### Router-link (LSA typ 1)
zawiera informacje o wszystkich połączeniach routera oraz listę wszystkich sąsiadów. Ten rodzaj LSA jest rozsyłany tylko w obrębie obszaru i jest wysyłany przez każdego routera uczestniczącego w procesie OSPF.

### Network-link (LSA typ 2)
Wysyłany przez router DR, zawiera listę wszystkich routerów w danym obszarze, dla których działa jako DR i z którymi nawiązał sąsiedztwo. Ten rodzaj LSA jest rozsyłany tylko w obrębie obszaru.

### Summary link (LSA typ 3) 
przekazywane między obszarami, podsumowują informacje o sieciach w danym obszarze. Są tworzone przez ABR.

### ASBR Summary (LSA typ 4)
przekazywane między obszarami, zawierają informacje o lokalizacji ASBR. W pakiecie LSA 4 znajdują się informacje o ABR, który wysłał pakiet, oraz o ASBR, do którego można dotrzeć dzięki niemu.

### External link (LSA typ 5) 
zawiera informacje o sieciach redystrybuowanych z innych protokołów lub innych instancji OSPF. Rozsyłane są przez ASBR. Wyróżniamy 2 podtypy:
* Typ 1 – metryka jest sumą kosztu dojścia po OSPF oraz metryki zewnętrznego protokołu;
* Typ 2 – metryka obejmuje jedynie koszt zewnętrznego protokołu;

### Multicast LSA (LSA typ 6)
nieobsługiwane i nieużywane

### NSSA External Link (LSA typ 7)
to specjalny typ stworzony dla obszarów NSSA i służy do przekazywania informacji o sieciach redystrybuowanych. Podobnie jak LSA 5, ma 2 typy. Tworzone są przez ASBR.