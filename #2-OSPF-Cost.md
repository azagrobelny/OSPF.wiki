### Cost
Koszt = Referencyjna przepustowość / przepustowość interfejsu


Przykład: Koszt = 100 Mbps / 100 Mbps = 1

### Wybór tras
* Domyślnie OSPF dokonuje wyboru trasy na podstawie metryki przepustowości. OSPF definiuje metrykę przepustowości na podstawie wykorzystywanego medium transmisyjnego. 
* Metryka przepustowości danego łącza jest odwrotnością jego przepustowości. Podstawą do obliczenia metryki przepustowości jest interfejs FDDI, który ma przypisaną wartość 1. Całkowita metryka dla danej trasy jest sumą wszystkich metryk przepustowości poszczególnych łączy tworzących tę trasę. 
* Media transmisyjne zapewniające przepustowość większą niż 100 Mbps (tyle oferuje FDDI) otrzymują domyślnie metrykę 1. W konfiguracjach, w których medium transmisyjne zapewnia przepustowość większą niż FDDI, należy ręcznie przydzielić interfejsom FDDI metrykę przepustowości większą niż 1, żeby router faworyzował szybsze łącza.
