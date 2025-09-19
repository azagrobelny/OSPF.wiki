Rodzaje obszarów w OSPF
* Backbone Area
* Standard Area
* Stub Area
* Totally Stub Area
* Not So Stubby Area (NSSA)


### Backbone Area 
Nazywany również obszarem 0. Wszystkie obszary muszą przylegać bezpośrednio do tego obszaru lub poprzez wirtualne łącze. W nim rozsyłane są wszystkie rodzaje pakietów LSA, a pakiet typu 7 LSA jest konwertowany na typ 5 LSA.

### Standard Area
obszar dołączony do obszaru 0. Każdy router posiada pełną wiedzę o topologii obszaru, do którego należy, oraz bazę topologii.

### Stub Area
bszar, w którym nie akceptuje się informacji o podsieciach pochodzących z redystrybucji poprzez zablokowanie pakietów typu 5 LSA. Dozwolona jest wymiana informacji z innymi obszarami w ramach jednej instancji OSPF. Aby wysłać pakiety do innych podsieci spoza OSPF, stosujemy trasę domyślną. W obszarze stub nie powinien występować ASBR.

### Totally Stub Area 
obszar, który nie akceptuje żadnych pakietów LSA zawierających zsumaryzowane informacje o innych podsieciach (pakietów LSA 3, 4, 5) spoza obszaru TSA. Pakiety kierowane do podsieci spoza obszaru OSPF są przesyłane za pomocą trasy domyślnej.

### Not So Stubby Area (NSSA)
obszary te nie akceptują informacji z redystrybucji, co oznacza blokadę pakietów typu 4 i 5 LSA. Dozwolone są jednak informacje sumaryczne. Informacje o trasach z innych obszarów są rozpowszechniane wewnątrz obszaru NSSA za pomocą pakietów LSA 7. Informacje o trasach z obszaru NSSA do innych obszarów są przesyłane tylko przez routery ABR po konwersji na typ 5 LSA. W przeciwieństwie do obszaru stub, w NSSA może występować ASBR. 