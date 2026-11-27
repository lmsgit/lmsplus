## Katalog produktów

Prowadzenie ewidencji magazynowej opiera się na tworzeniu dokumentów magazynowych, które rejestrują przychody i rozchody towarów. Na każdym dokumencie umieszczamy produkty, których dotyczy dana operacja. Produkty wybieramy z katalogu produktów. Jeżeli produktu nie ma w katalogu, nie można go dodać do dokumentu magazynowego.

##### Czym jest produkt w katalogu produktów?

Produkt można traktować jako opis cech towaru, tzw. kartę towaru.

![Informacje o produkcie](https://www.chilan.com/lms-plus/screenshots/warehouse/wh-9.png)

Utworzenie produktu w katalogu oznacza, że zamierzamy prowadzić jego ewidencję. Samo dodanie produktu lub jego egzemplarzy do katalogu nie oznacza jednak przyjęcia ich na stan magazynowy. Ewidencja magazynowa rozpoczyna się od przyjęcia produktu dokumentem PZ (przyjęcie zewnętrzne) lub BO (bilans otwarcia). Wówczas określona ilość produktu, po określonej cenie, zostaje przyjęta do konkretnego magazynu i może podlegać kolejnym operacjom magazynowym.

##### Rodzaje produktów i sposoby ich ewidencjonowania

W Magazynie wyróżniamy dwa typy produktów:

- produkt bez egzemplarzy – ewidencjonujemy ilość towaru, bez rozróżniania poszczególnych sztuk;
- produkt z egzemplarzami – ewidencjonujemy poszczególne egzemplarze towaru, np. urządzenia identyfikowane na podstawie numerów seryjnych.

Produkt z egzemplarzami może dodatkowo być powiązany z osprzętem sieciowym (OS) w LMS+, ale nie musi.

W praktyce mamy więc trzy warianty:

| Wariant | Co ewidencjonujemy? | Przykładowe zastosowanie |
| --- | --- | --- |
| Produkt bez egzemplarzy | Ilość produktu | Kable, złączki, haki |
| Produkt z egzemplarzami niepowiązany z OS | Poszczególne egzemplarze i ich operacje magazynowe | Urządzenia sprzedawane klientom, których nie ewidencjonujemy w OS |
| Produkt z egzemplarzami powiązany z OS | Poszczególne egzemplarze, z możliwością powiązania wybranych egzemplarzy z urządzeniami sieciowymi | Routery, ONT i inne urządzenia ewidencjonowane również w OS |

Przykłady mają charakter pomocniczy. Sposób ewidencjonowania należy dobrać do potrzeb przedsiębiorstwa.

##### Pierwsze przyjęcie produktu na magazyn

**Uwaga!** Pierwsze przyjęcie produktu na magazyn decyduje o sposobie jego dalszego ewidencjonowania:

- Jeśli podczas tworzenia pierwszego dokumentu przyjęcia (PZ lub BO) produkt nie miał przypisanych egzemplarzy, przez cały czas użytkowania w magazynie będzie traktowany jako produkt bez egzemplarzy.
- Jeśli podczas tworzenia pierwszego dokumentu przyjęcia (PZ lub BO) produkt miał przypisane egzemplarze, przez cały czas użytkowania w magazynie będzie traktowany jako produkt z egzemplarzami.

Dlatego, jeżeli chcemy ewidencjonować poszczególne egzemplarze produktu, należy dodać je do katalogu przed pierwszym przyjęciem produktu na stan magazynowy i przyjąć na stan właśnie te egzemplarze.

##### Dlaczego przy produkcie nie ma przycisku „+”?

Przycisk „+” przy produkcie w katalogu produktów służy do dodawania jego egzemplarzy. Jeżeli produkt został przyjęty na magazyn jako produkt bez egzemplarzy, możliwość dodawania egzemplarzy zostaje zablokowana. W takim przypadku brak przycisku „+” wynika z przyjętego sposobu ewidencjonowania produktu.

Samo wyczerpanie stanu magazynowego nie zmienia sposobu ewidencjonowania produktu.

##### Jak rozpocząć ewidencjonowanie egzemplarzy produktu, który był dotychczas ewidencjonowany bez egzemplarzy?

Jeżeli produkt był dotychczas ewidencjonowany bez egzemplarzy, a kolejne dostawy chcemy ewidencjonować z egzemplarzami, zalecane jest następujące postępowanie:

1. Pozostawić dotychczasowy produkt w katalogu bez zmian.
2. Utworzyć nowy produkt, nadając mu nazwę i symbol pozwalające odróżnić go od dotychczasowego produktu (np. dodając do nazwy dopisek „z egzemplarzami”).
3. Dodać egzemplarze nowego produktu za pomocą przycisku „+”, uzupełniając ich dane, np. numery seryjne.
4. Przyjąć utworzone egzemplarze na magazyn odpowiednim dokumentem przyjęcia.
5. Kolejne dostawy przyjmować na nowo utworzony produkt, pamiętając o dodawaniu egzemplarzy.

Towar pozostający na stanie pod dotychczasową pozycją należy wydawać zgodnie z dotychczasowym sposobem ewidencji, czyli bez wskazywania egzemplarzy. Po wyczerpaniu jego stanu nie należy wykorzystywać tej pozycji przy kolejnych dostawach.

**Uwaga!** Po wykorzystaniu produktu w dokumentach magazynowych zmiana jego nazwy i symbolu nie jest możliwa. Z tego względu to nowemu produktowi należy nadać odróżniającą go nazwę i symbol. Takie postępowanie pozwala zachować dotychczasową historię operacji magazynowych.

##### Produkty powiązane z osprzętem sieciowym (produkty z egzemplarzami)

Produkty powiązane z osprzętem sieciowym są zawsze produktami z egzemplarzami. Powiązanie pozwala połączyć ewidencję magazynową z ewidencją urządzeń sieciowych w LMS+, bez konieczności ponownego wprowadzania danych urządzenia przy dodawaniu egzemplarza do OS.

##### Hierarchia powiązań Magazynu z osprzętem sieciowym

Powiązania pomiędzy Magazynem (MAG) a osprzętem sieciowym (OS) występują na trzech poziomach:

| Magazyn (MAG) | Powiązanie | Osprzęt sieciowy (OS) |
| --- | :---: | --- |
| Producent | ↔ | Producent urządzeń |
| Produkt | ↔ | Model urządzenia |
| Egzemplarz produktu | ↔ | Urządzenie sieciowe |

![Hierarchia powiązań MAG i OS](https://www.chilan.com/lms-plus/screenshots/warehouse/hierarchia-mag-os.png)

Powiązania mają charakter hierarchiczny. Możliwość dodania produktu lub egzemplarza do OS zależy od istnienia odpowiedniego powiązania na poziomie nadrzędnym.

**Poziom 1 – producent**

Jeżeli producent w MAG nie jest powiązany z producentem w OS, przy jego pozycji dostępna jest ikona wtyczki („Dodaj do urządzeń sieciowych”). Dodanie producenta do OS umożliwia dodawanie przypisanych do niego produktów jako modeli urządzeń sieciowych. Nie powoduje jednak automatycznego dodania tych produktów do OS.

**Poziom 2 – produkt**

Jeżeli produkt ma przypisanego producenta powiązanego z OS, można powiązać produkt z istniejącym modelem urządzenia sieciowego za pomocą pola „Powiązanie z modelem urządzeń sieciowych” w formularzu produktu lub dodać produkt jako nowy model urządzenia sieciowego za pomocą ikony wtyczki przy produkcie.

Powiązanie produktu z modelem umożliwia dodawanie jego egzemplarzy do OS. Dzięki temu podczas dodawania egzemplarza system może wykorzystać wcześniej wskazany model i producenta urządzenia.

**Poziom 3 – egzemplarz produktu**

Jeżeli produkt jest powiązany z modelem urządzeń sieciowych, przy jego niepowiązanych egzemplarzach dostępna jest ikona wtyczki. Po jej kliknięciu i potwierdzeniu operacji system tworzy urządzenie sieciowe, wykorzystując nazwę i numer seryjny egzemplarza oraz wcześniej zdefiniowane powiązania producenta i modelu. Utworzone urządzenie zostaje powiązane z egzemplarzem w MAG.

W karcie urządzenia sieciowego dostępny jest przycisk „Pokaż w magazynie”, umożliwiający przejście do powiązanego egzemplarza.

**Znaczenie ikon w katalogu produktów**

- Ikona wtyczki – umożliwia dodanie producenta, produktu lub egzemplarza do OS, odpowiednio jako producenta, modelu lub urządzenia sieciowego.
- Ikona urządzenia sieciowego – wskazuje, że dany producent, produkt lub egzemplarz jest już powiązany z OS.

**Uwaga!** Powiązanie produktu z modelem nie powoduje automatycznego dodawania jego egzemplarzy do OS. Użytkownik sam decyduje, które egzemplarze chce dodać do urządzeń sieciowych. Możliwe jest więc ewidencjonowanie wszystkich egzemplarzy produktu w MAG, a jedynie wybranych egzemplarzy również w OS.

Szczegółowe informacje dotyczące powiązań oraz synchronizacji opisują następujące artykuły:

- [Czym jest synchronizacja?](synchronizacja_wyjasnienie.md)
- [Synchronizacja masowa](synchronizacja_masowa.md)
- [Synchronizacja selektywna](synchronizacja_selektywna.md)
- [Tworzenie produktu powiązanego z OS](produkt_z_egz_os.md)

##### Produkty z egzemplarzami

Produkt z egzemplarzami stosujemy, gdy chcemy rejestrować operacje magazynowe dotyczące każdego egzemplarza. Powiązanie z OS nie jest konieczne do prowadzenia takiej ewidencji. Jeżeli w przyszłości chcemy dodawać egzemplarze do OS, należy najpierw zapewnić odpowiednie powiązania producenta i produktu z OS.

[Tworzenie produktu z egzemplarzami niepowiązanego z OS](produkt_z_egz.md)

##### Produkty bez egzemplarzy

[Tworzenie produktu bez egzemplarzy](produkt_bez_egz.md)

Przykład: prowadzimy sprzedaż produktu o nazwie „RouterA”. Nie ma dla nas znaczenia, który egzemplarz otrzyma klient, o ile jest to router „RouterA”. W takim przypadku tworzymy produkt bez egzemplarzy. W ewidencji magazynowej nie będzie informacji o numerze seryjnym konkretnego routera sprzedanego klientowi.

Produkt bez egzemplarzy stosujemy również w przypadku takich towarów jak kable, złączki czy haki.

##### Czy muszę tworzyć oddzielne produkty w katalogu produktów dla różnych firm?

Nie. Katalog produktów jest wspólny dla wszystkich firm. Dopiero podczas tworzenia dokumentu magazynowego określamy, jaka ilość produktu i w jakiej cenie jest wydawana z magazynu lub przyjmowana do magazynu konkretnej firmy.

##### Kiedy stosować produkt z egzemplarzami, który nie jest powiązany z OS?

Przykład: prowadzimy sprzedaż popularnego routera „RouterA”, którego nie ewidencjonujemy w urządzeniach sieciowych LMS+. Klient po dwóch dniach zgłasza reklamację routera. Okazuje się jednak, że przyniósł urządzenie tego samego modelu, zakupione w innej firmie, o innym numerze seryjnym.

- Jeśli „RouterA” był produktem bez egzemplarzy, wiemy jedynie, że sprzedaliśmy klientowi router tego modelu. Nie możemy na podstawie ewidencji magazynowej ustalić numeru seryjnego sprzedanego urządzenia.
- Jeśli „RouterA” był produktem z egzemplarzami, podczas sprzedaży rejestrujemy konkretny egzemplarz i możemy zweryfikować jego numer seryjny. Należy pamiętać, aby przy sprzedaży wydrukować dokument WZ z egzemplarzem, bez cen, i przekazać go klientowi do podpisu. Na fakturze drukowana jest bowiem nazwa produktu, a nie numer seryjny egzemplarza.

Ewidencjonowanie egzemplarzy ułatwia zatem weryfikację reklamacji oraz ustalenie historii operacji dotyczących konkretnego urządzenia, niezależnie od tego, czy jest ono powiązane z OS.

##### Import produktów

W wersjach nowszych niż 1.9.4 możliwy jest import produktów oraz egzemplarzy produktów z pliku CSV ([Import](import.md)).

##### Uwagi

- Usuwanie produktu jest możliwe wyłącznie wtedy, gdy nie posiada przypisanych egzemplarzy ani cen sprzedaży i nie był dodany do dokumentu magazynowego.
- Usuwanie egzemplarza produktu jest możliwe wyłącznie wtedy, gdy nie był dodany do dokumentu magazynowego.
- Po wykorzystaniu produktu w dokumentach magazynowych pola „Nazwa” i „Symbol” nie są dostępne do edycji.
- Jeśli z MAG usuwamy producenta powiązanego z producentem w OS, jest on usuwany wyłącznie z MAG. Producent w OS pozostaje bez zmian. Operacja usuwa jedynie powiązanie.
- Jeśli z MAG usuwamy produkt powiązany z modelem w OS, jest on usuwany wyłącznie z MAG. Model w OS pozostaje bez zmian. Operacja usuwa jedynie powiązanie.
- Jeśli z MAG usuwamy egzemplarz produktu powiązany z urządzeniem sieciowym w OS, jest on usuwany wyłącznie z MAG. Urządzenie sieciowe w OS pozostaje bez zmian. Operacja usuwa jedynie powiązanie.
- Jeśli producent w MAG jest powiązany z producentem w OS, zmiana nazwy producenta po stronie MAG skutkuje zmianą nazwy producenta w OS i odwrotnie.
- Jeśli produkt w MAG jest powiązany z modelem w OS, zmiana nazwy produktu po stronie MAG skutkuje zmianą nazwy modelu w OS i odwrotnie, z uwzględnieniem ograniczeń edycji produktu w MAG. 
- Jeśli egzemplarz produktu w MAG jest powiązany z urządzeniem sieciowym w OS, zmiana nazwy lub numeru seryjnego egzemplarza produktu po stronie MAG skutkuje zmianą odpowiednich danych urządzenia sieciowego w OS i odwrotnie.
- Unikalność nazwy egzemplarza obowiązuje na poziomie produktu, tzn. ta sama nazwa egzemplarza nie może być użyta w ramach jednego produktu, ale może być użyta dla innego produktu. Zalecane jest jednak utrzymywanie unikalności nazw egzemplarzy na poziomie całego magazynu.
- Nazwy producentów, produktów i egzemplarzy w MAG są niewrażliwe na wielkość liter, np. nazwy „device”, „DEVICE” i „Device” są traktowane jako takie same.
