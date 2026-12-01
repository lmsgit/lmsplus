## Katalog produktów

Dokumenty magazynowe rejestrują przychody i rozchody towarów. Na dokumentach można umieszczać wyłącznie produkty z katalogu produktów.

##### Czym jest produkt w katalogu produktów?

Produkt można traktować jako opis cech towaru, tzw. kartę towaru.

![Informacje o produkcie](https://www.chilan.com/lms-plus/screenshots/warehouse/wh-9.png)

Utworzenie produktu w katalogu oznacza, że zamierzamy prowadzić jego ewidencję. Samo dodanie produktu lub jego egzemplarzy do katalogu nie oznacza przyjęcia ich na stan magazynowy. Ewidencja magazynowa rozpoczyna się od przyjęcia produktu dokumentem [PZ (przyjęcie zewnętrzne)](dokument_pz.md) lub [BO (bilans otwarcia)](bilans_otwarcia.md). Wówczas określona ilość produktu, po określonej cenie, zostaje przyjęta do konkretnego magazynu.

##### Rodzaje produktów i sposoby ich ewidencjonowania

W Magazynie wyróżniamy dwa typy produktów:

- produkt bez egzemplarzy – ewidencjonujemy ilość towaru, bez rozróżniania poszczególnych sztuk;
- produkt z egzemplarzami – ewidencjonujemy poszczególne egzemplarze towaru, np. urządzenia identyfikowane na podstawie numerów seryjnych.

Produkt z egzemplarzami może dodatkowo być powiązany z osprzętem sieciowym (OS) w LMS+, ale nie musi.

| Wariant | Co ewidencjonujemy? | Przykładowe zastosowanie |
| --- | --- | --- |
| Produkt bez egzemplarzy | Ilość produktu | Kable, złączki, haki |
| Produkt z egzemplarzami niepowiązany z OS | Poszczególne egzemplarze | Urządzenia sprzedawane klientom, których nie ewidencjonujemy w OS |
| Produkt z egzemplarzami powiązany z OS | Poszczególne egzemplarze, z możliwością powiązania ich z urządzeniami sieciowymi | Routery, ONT i inne urządzenia ewidencjonowane również w OS |

Przykłady mają charakter pomocniczy. Ten sam rodzaj towaru (np. router) może być ewidencjonowany na różne sposoby, zależnie od potrzeb przedsiębiorstwa.

Instrukcje tworzenia produktów:

- [Tworzenie produktu bez egzemplarzy](produkt_bez_egz.md)
- [Tworzenie produktu z egzemplarzami niepowiązanego z OS](produkt_z_egz.md)
- [Tworzenie produktu powiązanego z OS](produkt_z_egz_os.md)

Producentów, grupy, jednostki miar i prefiksy opisuje artykuł [Słowniki](slowniki.md). Zasady definiowania cen dla produktu opisuje artykuł [Ceny sprzedaży produktów](ceny_sprzedazy.md).

##### Pierwsze przyjęcie produktu na magazyn

**Uwaga!** Pierwsze przyjęcie produktu na magazyn decyduje o sposobie jego dalszego ewidencjonowania:

- Jeśli podczas tworzenia pierwszego dokumentu przyjęcia (PZ lub BO) produkt nie miał przypisanych egzemplarzy, przez cały czas użytkowania w magazynie będzie traktowany jako produkt bez egzemplarzy.
- Jeśli podczas tworzenia pierwszego dokumentu przyjęcia (PZ lub BO) produkt miał przypisane egzemplarze, przez cały czas użytkowania w magazynie będzie traktowany jako produkt z egzemplarzami.

Dlatego, jeżeli chcemy ewidencjonować poszczególne egzemplarze produktu, należy dodać je do katalogu przed pierwszym przyjęciem produktu na stan magazynowy i przyjąć na stan właśnie te egzemplarze.

##### Dlaczego przy produkcie nie ma przycisku „+”?

Przycisk „+” przy produkcie w katalogu produktów służy do dodawania jego egzemplarzy. Jeżeli produkt został przyjęty na magazyn jako produkt bez egzemplarzy, możliwość dodawania egzemplarzy zostaje zablokowana. Samo wyczerpanie stanu magazynowego nie zmienia sposobu ewidencjonowania produktu.

##### Jak rozpocząć ewidencjonowanie egzemplarzy produktu, który był dotychczas ewidencjonowany bez egzemplarzy?

Jeżeli kolejne dostawy produktu chcemy ewidencjonować z egzemplarzami, zalecane jest następujące postępowanie:

1. Pozostawić dotychczasowy produkt w katalogu bez zmian.
2. Utworzyć nowy produkt z odróżniającą nazwą i symbolem (np. z dopiskiem „z egzemplarzami” w nazwie).
3. Dodać egzemplarze nowego produktu za pomocą przycisku „+”, uzupełniając ich dane, np. numery seryjne.
4. Przyjąć utworzone egzemplarze na magazyn odpowiednim dokumentem przyjęcia.
5. Kolejne dostawy przyjmować na nowo utworzony produkt, pamiętając o dodawaniu egzemplarzy.

Towar pozostający na stanie pod dotychczasową pozycją należy wydawać bez wskazywania egzemplarzy. Po wyczerpaniu jego stanu nie należy wykorzystywać tej pozycji przy kolejnych dostawach. Pozwala to zachować dotychczasową historię operacji magazynowych.

**Uwaga!** Symbol produktu nie podlega edycji po jego zapisaniu, a po wykorzystaniu produktu w dokumentach magazynowych jego nazwa również nie jest dostępna do edycji w MAG. Dlatego odróżniającą nazwę i symbol należy nadać nowemu produktowi.

##### Produkty powiązane z osprzętem sieciowym (OS)

Produkty powiązane z OS są zawsze produktami z egzemplarzami. Powiązanie pozwala połączyć ewidencję magazynową z ewidencją urządzeń sieciowych w LMS+.

Indywidualne dodawanie pozycji i tworzenie powiązań jest możliwe zarówno z Magazynu (MAG) do OS, jak i z OS do MAG. Nie trzeba rozpoczynać ewidencji urządzenia po określonej stronie. Po zapewnieniu wymaganych powiązań producenta i modelu można dodać egzemplarz produktu do OS jako urządzenie sieciowe lub urządzenie sieciowe do MAG jako egzemplarz produktu, wykorzystując jego dane identyfikacyjne.

##### Hierarchia powiązań Magazynu z osprzętem sieciowym

| Magazyn (MAG) | Powiązanie | Osprzęt sieciowy (OS) |
| --- | :---: | --- |
| Producent | ↔ | Producent urządzeń |
| Produkt | ↔ | Model urządzenia |
| Egzemplarz produktu | ↔ | Urządzenie sieciowe |

![Hierarchia powiązań MAG i OS](https://www.chilan.com/lms-plus/screenshots/warehouse/hierarchia-mag-os.png)

Powiązania mają charakter hierarchiczny: najpierw należy zapewnić powiązanie producenta, następnie produktu z modelem, a dopiero później egzemplarza z urządzeniem sieciowym. Można je tworzyć podczas dodawania pozycji lub później, z uwzględnieniem wymagań systemu.

Przykładowo, jeżeli producent i model są już zdefiniowani i powiązani w obu częściach LMS+, kolejne urządzenie tego modelu można wprowadzić w OS i dodać do egzemplarzy odpowiedniego produktu w MAG. Można również rozpocząć od dodania egzemplarza w MAG i utworzyć na jego podstawie urządzenie w OS.

Jeżeli opcja dodania urządzenia do MAG nie jest dostępna, przyczynę można sprawdzić w formularzu Magazyn → Synchronizacja. Szczegóły opisuje instrukcja [Synchronizacja selektywna](synchronizacja_selektywna.md).

**Znaczenie ikon w katalogu produktów:**

- Ikona wtyczki („Dodaj do urządzeń sieciowych”) – umożliwia dodanie produktu jako modelu lub egzemplarza jako urządzenia sieciowego do OS.
- Ikona urządzenia sieciowego („Pokaż w urządzeniach sieciowych”) – informuje o istniejącym powiązaniu produktu lub egzemplarza z OS.

**Uwaga!** Powiązanie produktu z modelem nie powoduje automatycznego dodania jego egzemplarzy do OS ani wszystkich urządzeń danego modelu do MAG. Użytkownik może ewidencjonować wszystkie egzemplarze produktu w MAG, a jedynie wybrane również w OS.

Zmiany określonych danych już powiązanych pozycji są odzwierciedlane w obu kierunkach. Nie oznacza to jednak, że wszystkie mechanizmy synchronizacji są dwukierunkowe: synchronizacja masowa działa wyłącznie w kierunku OS → MAG. Szczegółowe zasady aktualizacji danych oraz usuwania powiązanych pozycji opisuje artykuł [Czym jest synchronizacja?](synchronizacja_wyjasnienie.md).

Dodanie urządzenia do egzemplarzy produktu w MAG nie jest przyjęciem na stan magazynowy – nadal potrzebny jest odpowiedni dokument przyjęcia.

Procedury:

- MAG → OS: [Tworzenie produktu powiązanego z OS](produkt_z_egz_os.md), [Słowniki](slowniki.md) (producenci).
- OS → MAG: [Synchronizacja selektywna](synchronizacja_selektywna.md), [Synchronizacja masowa](synchronizacja_masowa.md).

##### Czy muszę tworzyć oddzielne produkty w katalogu produktów dla różnych firm?

Nie. Katalog produktów jest wspólny dla wszystkich firm. Dopiero podczas tworzenia dokumentu magazynowego określamy, jaka ilość produktu i w jakiej cenie jest wydawana z magazynu lub przyjmowana do magazynu konkretnej firmy. Również poszczególne egzemplarze tego samego produktu mogą być ewidencjonowane w różnych firmach, zgodnie z zasadami przyjęcia opisanymi w artykule [Bilans otwarcia](bilans_otwarcia.md).

##### Kiedy warto ewidencjonować poszczególne egzemplarze produktu?

Przykład: prowadzimy sprzedaż popularnego routera „RouterA”, którego nie ewidencjonujemy w urządzeniach sieciowych LMS+. Klient po dwóch dniach zgłasza reklamację routera. Okazuje się jednak, że przyniósł urządzenie tego samego modelu, zakupione w innej firmie, o innym numerze seryjnym.

- Jeśli „RouterA” był produktem bez egzemplarzy, wiemy jedynie, że sprzedaliśmy klientowi router tego modelu. Nie możemy na podstawie ewidencji magazynowej ustalić numeru seryjnego sprzedanego urządzenia.
- Jeśli „RouterA” był produktem z egzemplarzami, podczas sprzedaży rejestrujemy konkretny egzemplarz i możemy zweryfikować jego numer seryjny. Należy pamiętać, aby przy sprzedaży wydrukować dokument WZ z egzemplarzem, bez cen, i przekazać go klientowi do podpisu. Na fakturze drukowana jest bowiem nazwa produktu, a nie numer seryjny egzemplarza.

Ewidencjonowanie egzemplarzy ułatwia zatem weryfikację reklamacji oraz ustalenie [historii operacji magazynowych](historia_dokumentow.md) dotyczących konkretnego urządzenia, niezależnie od tego, czy jest ono powiązane z OS.

##### Import produktów

W wersjach nowszych niż 1.9.4 dostępny jest [Import](import.md) produktów i egzemplarzy z plików CSV, XLS, ODS i XLSX.

##### Uwagi

- Usuwanie produktu jest możliwe wyłącznie wtedy, gdy nie posiada przypisanych egzemplarzy ani cen sprzedaży i nie był dodany do dokumentu magazynowego.
- Usuwanie egzemplarza produktu jest możliwe wyłącznie wtedy, gdy nie był dodany do dokumentu magazynowego.
- Symbol produktu nie podlega edycji po zapisaniu produktu. Po wykorzystaniu produktu w dokumentach magazynowych również jego nazwa nie jest dostępna do edycji w MAG.
- Nazwa egzemplarza musi być unikalna w ramach produktu. Zalecana jest unikalność nazw egzemplarzy w całym magazynie.
- Nazwy producentów, produktów i egzemplarzy w MAG są niewrażliwe na wielkość liter, np. „device”, „DEVICE” i „Device” są traktowane jako takie same.
