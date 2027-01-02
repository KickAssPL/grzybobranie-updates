# Grzybobranie v6.0 — instrukcja obsługi

Wersja aplikacji: **6.0** (versionCode 60) • Data instrukcji: 2 stycznia 2027 r. • Przygotowała: **Doda** dla Konrada • Wymaga: Android 8.0 lub nowszy, GPS, internet do wymiany pozycji i pobierania map.

![Ekran główny Grzybobrania v4.4](img/01-ekran-glowny.jpg)

## Spis treści

**1.** Instalacja, pierwsze uruchomienie i aktualizacje

**2.** Ekran główny — co jest co

**3.** Menu ☰ i przyciski na dole mapy

**4.** Mapa: podkłady, warstwy BDL, obrót i limbus

**5.** Grupa i klucze dostępu (Technikalia)

**6.** Start, Stop, autostart i wymuszenie odczytu

**7.** Osoby i panel „Śledzę…”

**8.** Punkty POI: dodawanie i numeracja

**9.** Menu punktu, nawigacja i dymki


**10.** Mapa offline i praca bez zasięgu

**11.** Układ poziomy i scenariusze

**12.** Typowe problemy i FAQ

**13.** Bezpieczeństwo, glosariusz i ściąga

**Do czego służy aplikacja?** Grzybobranie pokazuje na mapie lasu Twoją pozycję oraz pozycje osób z Twojej zamkniętej grupy — z odległością i azymutem (kierunkiem) do każdej osoby i do wspólnych punktów, np. auta. Pozycje wymieniane są tylko w czasie sesji (Start–Stop, u większości osób startującej automatycznie) i są szyfrowane kodem grupy.

Uwaga o ilustracjach: rysunki ekranów są wizualizacjami odwzorowanymi z interfejsu wersji 4.4, a nie zrzutami z konkretnego telefonu. Nazwy przycisków i komunikatów są zgodne z aplikacją, dane na rysunkach są przykładowe, a wygląd mapy może się lekko różnić zależnie od telefonu i podkładu.

## 1. Instalacja, pierwsze uruchomienie i aktualizacje

### Instalacja

- Otwórz plik **Grzybobranie-v4.0.apk** na telefonie (albo nowszy z GitHub Releases).

- Jeśli Android zapyta o zgodę na instalowanie z tego źródła — zezwól. To normalne poza Sklepem Play.

- Kolejne wersje instalują się jako aktualizacja, bez utraty ustawień, kluczy grup i punktów.

### Pierwsze uruchomienie

- **Zezwól na lokalizację** — najlepiej dokładną, podczas używania aplikacji. Bez niej Start nie zadziała („Najpierw zezwól na lokalizację”).

- Na Androidzie 13+ zezwól też na **powiadomienia** — pokazują trwającą sesję, meldunki o punktach i gotową aktualizację.

- Bez nazwy i klucza aplikacja otworzy **Technikalia** na sekcji „Grupa i klucze”: wpisz nazwę i kod grupy (rozdział 5).

- W górnej belce pojawi się nazwa aktywnego klucza i dokładność, np. „GPS ±5 m” (bez pozycji „GPS —”).

### Aktualizacje same się pilnują

Od v2.0 aplikacja aktualizuje się z GitHub Releases (repozytorium KickAssPL/grzybobranie-updates; tylko plik aktualizacji i APK, źródła zostają prywatne). Tryb cichy: sprawdzenie najwyżej **raz na 24 godziny** przy starcie, pobranie w tle, komunikat dopiero gdy aktualizacja jest gotowa. **ZAINSTALUJ** instaluje, **PÓŹNIEJ** ucisza tę wersję na **7 dni**. Ręcznie sprawdzisz w Technikaliach przyciskiem **„Sprawdź aktualizację”** — bez limitu. Pobrany plik jest weryfikowany sumą kontrolną i podpisem; raz trzeba zezwolić na instalowanie nieznanych aplikacji.

![Dialog aktualizacji gotowej do instalacji](img/11-aktualizacja.jpg)

*Rys. 1. Aktualizacja pobrana w tle i gotowa do instalacji. „Później” daje tydzień ciszy dla tej wersji.*

## 2. Ekran główny — co jest co

- **Górna belka:** kropka połączenia (zielona = połączony, bursztynowa = łączenie, szara = rozłączony), **nazwa aktywnego klucza** i **dokładność GPS**. Po prawej Start (zielony trójkąt) / Stop (czerwony kwadrat), ▾ **Praca w tle** i ✕ **Zamknij**.

- **Na dole po prawej:** menu **☰**, a obok — gdy są potrzebne — **celownik** (powrót do mojej pozycji) i **dopasowanie widoku** do śledzonych.

- **Dolna belka:** „Śledzę N osób/obiektów” — dotknięcie rozwija panel azymutów.

### Znaczniki na mapie

- **Niebieska kropka** — Ty; jasny okrąg to dokładność GPS, stożek pokazuje kierunek telefonu.

- **Kolorowe kółko z inicjałem** — osoba; przerywana linia z grotem i odległością prowadzi do niej. Szary znacznik = pozycja starsza niż 2 minuty.

- **Ikona punktu** — punkt POI pokazuje przypisaną ikonę emoji z menu zakładania (bez białego okręgu), wyśrodkowaną środkiem ikony dokładnie w namiarze punktu; pod ikoną nazwa, a pod nazwą właściciel punktu albo w białym **dymku** „nazwa • odległość”, gdy punkty się nakładają. Dotknięcie ikony, dymka, etykiety osoby albo wskaźnika krawędzi otwiera menu tego obiektu.

- Obiekt **poza ekranem** dostaje strzałkę przy krawędzi mapy, między górną a dolną belką, z etykietą „nazwa • odległość” w całości widoczną na ekranie (też na tablecie i bez własnej pozycji GPS — wtedy sama nazwa).

- Na dole: podziałka skali i źródła map.

### Gesty

- **Przeciąganie** przesuwa mapę i wyłącza podążanie — pojawia się czerwony krzyżyk i celownik; po **30 s** bez dotykania mapa sama wraca do Ciebie.

- **Szczypanie** i dwuklik zmieniają powiększenie, **skręcenie dwoma palcami** obraca mapę (rozdział 4).

![Ekran główny v3.9](img/01-ekran-glowny.jpg)

*Rys. 2. Ekran główny: 1 — belka z kluczem „Rodzina”, GPS i Start/Stop, 2 — menu i dopasowanie widoku, 3 — dolna belka. Dymek AUTO przy pinezce, limbus wokół kropki.*

## 3. Menu ☰ i przyciski na dole mapy

Kliknięcie **☰** rozwija kolumnę ikon po prawej. Po bezczynności chowa się sama — domyślnie po **10 s** (5/10/20/30 s albo nigdy; ustawienie w Technikaliach, sekcja Aplikacja). Dłuższe przytrzymanie ikony pokazuje podpowiedź.

| Ikona | Działanie |
|---|---|
| Warstwy | Podkład, warstwy BDL, limbus, mapa offline. |
| Pinezka | Punkty na mapie: lista i dodawanie. |
| Osoby | Kogo pokazywać, aktywność, usuwanie. |
| Radar | Wymuś odczyt lokalizacji grupy (rozdział 6). |
| Celownik | Moja pozycja: wróć i podążaj. |
| + / − | Powiększ / pomniejsz mapę. |
| Zębatka | Technikalia: informacje, grupa i klucze, aplikacja. |

### Przyciski przy ☰

- **Celownik** pokazuje się tylko, gdy przesunąłeś mapę; gdy jesteś w centrum, jest ukryty.

- **Dopasowanie widoku** (ramka z kropkami) pokazuje się tylko, gdy śledzona osoba lub punkt jest poza ekranem. Kliknięcie oddala widok tak, by objąć wszystkich śledzonych i Ciebie; drugie kliknięcie wraca do poprzedniego widoku. Ręczne przesunięcie mapy kasuje ten powrót.

- ▾ **Praca w tle** chowa aplikację, sesja i wysyłka działają dalej. ✕ **Zamknij** pyta „Zamknąć aplikację i zatrzymać sesję?” i dopiero po potwierdzeniu kończy sesję.

![Rozwinięte menu](img/02-menu.jpg)

*Rys. 3. Rozwinięte menu ☰: Warstwy, Punkty, Osoby, radar, Moja pozycja, +/− i Technikalia. Na dole dopasowanie widoku, celownik i ☰.*

## 4. Mapa: podkłady, warstwy BDL, obrót i limbus

Menu ☰ → **Warstwy** otwiera „Warstwy mapy”. Ustawienia zapisują się na stałe.

### Limbus busoli

Przełącznik **„Limbus busoli (styl Garmin) przy mojej pozycji”** (domyślnie włączony): przejrzysty pierścień wokół kropki, kreski co 30°, kropki co 10°, liczby, N/E/S/W, czerwone N, trójkąt kierunku telefonu i odczyt kursu (np. 038°). Przy obrocie mapy limbus obraca się z nią — N zawsze pokazuje prawdziwą północ.

### Obrót mapy

**Skręć dwoma palcami**, jak w Mapach Google; blisko północy mapa sama się do niej przykleja. Po obrocie w prawym górnym rogu pojawia się **znaczek kompasu** — kliknięcie płynnie wraca północą do góry. Sam obrót i zoom nie zrywają podążania za GPS, przeciągnięcie jednym palcem tak.

### Podkład (jeden) i warstwy BDL (kilka)

- Podkłady: OpenStreetMap, Topograficzna, Ortofotomapa Geoportal, Zdjęcia satelitarne Esri, Bez podkładu.

- 11 warstw BDL jak w mBDL: podstawowa, drzewostanowa, formy własności, siedliska, zbiorowiska roślinne, turystyczna, zakazy wstępu, zagrożenie pożarowe, łowiecka, kategorie ochronności, dojazdy pożarowe. Suwak **„Krycie warstw BDL”** 20–100%, domyślnie 75%.

W lesie zwykle najlepiej: OpenStreetMap + BDL podstawowa i drzewostanowa. Przed wejściem sprawdź **zakazy wstępu** — odświeżają się co dobę.

![Okno Warstwy mapy](img/03-warstwy.jpg)

*Rys. 4. „Warstwy mapy”: limbus, podkład, warstwy BDL, krycie i pobieranie mapy offline.*

## 5. Grupa i klucze dostępu (Technikalia)

Menu ☰ → zębatka **Technikalia** ma trzy sekcje: **Informacje** (wersja, połączenie i brokery, GPS, aktywny klucz — na żywo), **Grupa i klucze** oraz **Aplikacja** (aktualizacja, czas menu, bateria).

### Nazwane klucze grup

Jednej aplikacji używasz w różnych grupach — każda ma własny **nazwany klucz** (np. Rodzina, Znajomi):

- **Moja nazwa** — wspólna dla grup, tak widzą Cię inni. Każdy telefon inna nazwa.

- **+ Dodaj klucz grupy**: nazwa klucza + kod (wpisany albo wygenerowany). Edycja nazwy i usuwanie klucza są przy liście; usunięcie pyta o potwierdzenie.

- Zaznaczenie klucza czyni go **aktywnym** — przełączenie przełącza grupę i reconnectuje sesję. Nazwa aktywnego klucza widać w górnej belce.

- **Izolacja:** punkty i osoby są zapisywane osobno per klucz. Zmiana klucza nie przenosi punktów ani osób do nowej grupy; powrót do klucza przywraca jego dane.

### Kod grupy

- **Generuj** tworzy nowy kod, **Zapisz** zapisuje nazwę i kod.

- **Wyślij** przy kluczu albo aktywnym kodzie otwiera systemowe udostępnianie z gotową wiadomością z kodem i instrukcją wpisania — wybierasz aplikację i odbiorcę, aplikacja sama niczego nie wysyła.

- **„Wysyłaj moją pozycję do grupy”** odznaczone = tylko odbiór: widzisz innych, sam jesteś niewidoczny.

**Kod działa jak hasło.** Kto go zna, widzi aktywne pozycje i wspólne punkty tej grupy. Pozycje i punkty są szyfrowane kodem; serwer pośredniczący widzi tylko zaszyfrowane dane.

![Dialog Technikalia](img/04-technikalia.jpg)

*Rys. 5. Technikalia: informacje, grupa i klucze z przyciskami Wyślij, kod aktywnego klucza i sekcja Aplikacja. Kod zamaskowany.*

## 6. Start, Stop, autostart i wymuszenie odczytu

### Sesja grupy

- **Start** (zielony trójkąt): łączy z grupą i wysyła Twoją pozycję — po przejściu co najmniej **5 m** (nie częściej niż co 5 s), bez ruchu co **60 s** jako sygnał „żyję”. Działa przy zgaszonym ekranie, z trwałym powiadomieniem i przyciskiem Stop.

- **Autostart:** dla wszystkich **oprócz użytkownika o nazwie „Konrad”** sesja startuje sama po uruchomieniu aplikacji, jeśli nazwa i kod są wpisane. Konrad startuje ręcznie. Ręczny Stop wyłącza autostart do końca tej sesji aplikacji.

- **Stop** (czerwony kwadrat): kończy sesję i wysyła status „nieaktywny”. Pozycja jest wysyłana tylko między Start a Stop. Zgoda z Map Google tu nie działa — Google nie udostępnia pozycji innym aplikacjom.

- Status połączenia sprawdzisz w Technikaliach → Informacje. Normalny widok to **„Połączony (2 brokery)”**: dwa główne brokery na stałe, zapasowe śpią i budzą się przy awarii. Wystarczy nawet jeden broker.

### Radar — wymuszenie odczytu lokalizacji grupy

Ikona **radaru** w menu wysyła do grupy żądanie świeżych pozycji. Telefony z v3.1+ odpowiadają od razu świeżym fixem GPS (bez fixa — ostatnią znaną pozycją), niezależnie od progów wysyłki; Ty też odświeżasz własną. Osoba w trybie „tylko odbiór” nie odpowiada. Żądanie można wysłać raz na **10 s**; bez sesji zobaczysz „Grupa nie jest połączona — najpierw naciśnij Start”, po wysłaniu „Wysłano żądanie odświeżenia lokalizacji”.

**Bateria:** bez ciągłego czuwania procesora, GPS w tle co 5 s / 5 m, kompas co 200 ms i tylko dwa brokery na stałe — sesja zużywa wyraźnie mniej baterii, ale GPS z danymi przy zgaszonym ekranie nadal kosztuje. Jeśli pozycja zamiera w kieszeni: Technikalia → „Ustawienia baterii aplikacji” → zezwól na działanie w tle.

## 7. Osoby i panel „Śledzę…”

Osoby pojawiają się **automatycznie**, gdy mają aktywny ten sam klucz i działającą sesję. Po dołączeniu od razu widać ostatnią znaną pozycję każdej osoby.

Menu ☰ → **Osoby**: checkbox pokazuje/ukrywa osobę na mapie i w panelu, pod nazwą odległość, azymut, aktywność i wiek pozycji, **Usuń** zdejmuje z listy (wróci, gdy znów wyśle pozycję). Dotknięcie etykiety osoby na mapie otwiera jej menu: **➤ NAWIGUJ**, POKAŻ OSOBĘ, UKRYJ/POKAŻ OSOBĘ, USUŃ Z LISTY.

Ostatnie pozycje zapisują się per klucz grupy — po przełączeniu klucza widzisz tylko osoby aktywnej grupy.

![Okno Osoby w grupie](img/13-osoby.jpg)

*Rys. 6. „Osoby w grupie”: widoczność, odległość, azymut i aktywność.*

### Panel azymutów

Dolna belka: **„Śledzę 1 osobę / 2 osoby / 5 osób”**, z punktami **„Śledzę N obiektów”**. Dotknięcie rozwija listę, ponowne zwija; rozwiniętą listę zamyka też kliknięcie w mapę poza belką. Lista ma maks. 2/5 ekranu i dalej się przewija, a środek mapy podnosi się nad belkę. Kolejność: **AUTO/przypięte → osoby** (aktywne alfabetycznie, potem nieaktywne) **→ pozostałe POI** (Pkt wg numeracji, potem nazwy własne alfabetycznie); ukryte oczkiem zostają na miejscu, przyciemnione. Swoje auto przypinasz w jego menu (**PRZYPNIJ NA GÓRZE LISTY**) — przy kilku autach w grupie każdy przypina swoje, przypięcie działa tylko na Twoim telefonie; własne AUTO samo jest na górze. Wszystkie auta mogą nazywać się AUTO (zawsze kapitalikami) — w dymku każdego punktu właściciel jest w linii pod nazwą; kilka AUTO tej samej osoby dostaje wyróżniki AUTO01, AUTO02… Każdy wiersz: **strzałka kierunku** względem telefonu (obracaj się, aż będzie w górę, i idź przed siebie; bez kompasu względem północy), nazwa, odległość, azymut z kierunkiem świata, wiek i dokładność pozycji, „od: nazwa autora” przy cudzym punkcie przycisk **dymka** (po lewej stronie oka), który pokazuje albo ukrywa dymek/etykietę opisu obiektu na mapie — po ukryciu zostaje sama ikona (znacznik osoby albo ikona punktu, bez opisu, wskaźnika krawędzi i linii azymutu; wiersz dopisuje „dymek ukryty”), oraz przycisk **oka**, który pokazuje albo ukrywa obiekt na mapie (ukryty wiersz jest przyciemniony, oko przekreślone; ukrycie działa tylko na Twoim telefonie). Gdy coś jest ukryte, belka dopisuje np. **„Śledzę 2 obiekty (1 ukryta)”**. W górnym wierszu rozwiniętej belki są też zbiorcze ikony **dymka** i **oka** dla wszystkich osób/obiektów naraz: gdy wszystkie są pokazane, klik ukrywa wszystkie, a gdy cokolwiek jest ukryte, klik pokazuje wszystkie. Przejście mapy do obiektu jest w jego menu pod **POKAŻ NA MAPIE** (klik opisu wiersza) i przy okazji odkrywa ukryty obiekt.

![Rozwinięty panel Śledzę](img/05-panel-sledze.jpg)

*Rys. 7. Panel: AUTO, Pkt 01 od Agnieszki i osoba, ze strzałkami i przyciskami oka.*

## 8. Punkty POI: dodawanie i numeracja

Punkty oznaczają miejsca: auto, grzybowe miejsce, obóz, wodę. **Są wspólne dla aktywnej grupy** — dodanie, edycja, nadpisanie i usunięcie widać u wszystkich (offline wyślą się po połączeniu), a usunięcie kasuje punkt także u pozostałych. Przy cudzym punkcie widać „od: nazwa autora”.

### Dodawanie bieżącą pozycją

- Stań w miejscu (np. przy aucie), menu ☰ → pinezka **Punkty na mapie**.

- **Dodaj punkt bieżącą pozycją** — pierwszy punkt proponuje **AUTO** z ikoną auta, kolejne **Pkt 01, Pkt 02…** Nazwę zmienisz, ikonę wybierzesz z zestawu: auto, grzyb, celownik, parking, dom, namiot, drzewo, gwiazdka, ogień, kropla. Wybrana ikona jest widoczna na mapie w miejscu punktu i synchronizuje się z grupą jak pozostałe.

- Komunikat pokaże dokładność, np. „Dodano punkt AUTO ±5 m”. Nazwa punktu, która już istnieje, jest odrzucana komunikatem „Nazwa istnieje. Wybierz inną.” — poza punktem AUTO, który może występować wielokrotnie. Tak samo nazwa użytkownika istniejąca już w grupie. Bez fixa GPS zobaczysz „Brak pozycji GPS — poczekaj na fix…”.

### Numeracja po aktywnych punktach (v3.9)

Propozycja to numer **następny po najwyższym aktywnym**: aktywne Pkt 01, 02, 04 → proponowany Pkt 05, a aplikacja dopisze **„Pkt 03 aktualnie nie istnieje. Czy chcesz go stworzyć?”** z przyciskiem wyboru brakującego numeru. Usunięty najwyższy numer wraca do propozycji. AUTO bez zmian.

### Dodawanie krzyżykiem

Przesuń mapę — na środku pojawi się czerwony krzyżyk „dotknij krzyżyka: nowy punkt”. Ustaw go na miejscu i dotknij; potwierdź **Dodaj w miejscu krzyżyka**. Działa też bez fixa GPS. Celownik wraca do Ciebie i chowa krzyżyk.

![Lista punktów](img/06-lista-punktow.jpg)

*Rys. 8. Lista punktów z odległością i azymutem; dotknięcie opisu otwiera menu.*

![Nowy punkt z luką numeracji](img/09-nowy-punkt.jpg)

*Rys. 9. Nowy punkt Pkt 05 z informacją o braku Pkt 03 i wyborem ikony.*

## 9. Menu punktu, nawigacja i dymki

Menu punktu otworzysz z listy punktów, z panelu oraz **dotykając ikony punktu albo dymka na mapie**. Pokazuje odległość, azymut, czas zaznaczenia i autora oraz:

- **➤ NAWIGUJ** — tryb nawigacji do punktu (też do osoby z jej menu).

- **POKAŻ NA MAPIE** — wyśrodkowuje mapę na punkcie.

- **USUŃ**, **NADPISZ BIEŻĄCĄ POZYCJĄ**, **EDYTUJ NAZWĘ I IKONĘ** — każde po potwierdzeniu „Czy na pewno…? Zmiana będzie widoczna dla całej grupy.”

### Nawigacja

U góry mapy pojawia się baner z dużą czerwoną strzałką obracającą się z kompasem (góra = kierunek marszu), nazwą celu, odległością i azymutem; do celu prowadzi gruba czerwona przerywana linia, a mapa podąża za Tobą. Cel-osoba aktualizuje się na żywo. **✕** na banerze kończy nawigację; usunięcie celu albo zmiana klucza też ją kończy.

### Dymki opisów

Gdy ikony punktów i opisy nakładają się, białe dymki „nazwa • odległość” rozsuwają się wokół skupiska z ogonkami do ikon i nie nakładają się na siebie ani na etykiety osób — także przy obrocie mapy. Samotny punkt ma opis pod ikoną. Dymek jest dotykalny jak ikona.

Punkty nie są prywatne i nie zapisują trasy ani eksportu GPX/KML. **Każdy użytkownik może zmieniać tylko punkty POI, które osobiście założył**: przy cudzym punkcie edycja i nadpisanie pozycji są dostępne wyłącznie właścicielowi. Cudzy punkt usuniesz opcją **USUŃ (ZA ZGODĄ WŁAŚCICIELA)** w jego menu — właściciel dostaje prośbę i zatwierdza albo odrzuca; punkt znika dopiero po zatwierdzeniu, a o decyzji dostaniesz powiadomienie. Próba zmiany cudzego punktu ze starszej wersji aplikacji jest ignorowana przez pozostałe telefony.

![Menu punktu AUTO](img/07-menu-punktu.jpg)

*Rys. 10. Menu punktu z NAWIGUJ na górze.*

![Baner nawigacji do AUTO](img/08-nawigacja.jpg)

*Rys. 11. Nawigacja do AUTO: strzałka, odległość i azymut na banerze.*


## 10. Mapa offline i praca bez zasięgu

### Pobieranie fragmentu mapy

- Menu ☰ → Warstwy → **Pobierz mapę offline (zaznaczony fragment)**.

- Mapa zostaje **zablokowana**, a czerwoną **ramkę** skalujesz uchwytami narożników albo szczypaniem wokół jej środka.

- Kompaktowy panel pokazuje zakres zoomów (domyślnie bieżący ±2, granice 5–19, regulacja min/max), szacunkową liczbę kafelków i rozmiar. Limit bezpieczeństwa: **3000 kafelków** na pobranie.

- **POBIERZ** pobiera w tle bieżący podkład i włączone warstwy BDL, z paskiem postępu i anulowaniem; na końcu wynik: pobrane / z cache / błędy.

### Cache i brak zasięgu

Kafelki podkładów zapisują się na **14 dni**, warstwy BDL na **1 dobę**; po tym czasie bez internetu aplikacja użyje zapisanej kopii. Wczytujący się kafelek zastępuje fragment kafelka rodzica, więc mapa nie błyska i nie ma pasów bez podkładu.

Bez zasięgu działają: GPS, zapisana mapa, limbus, odległości i azymuty wg ostatnich pozycji oraz dodawanie punktów — wyślą się po połączeniu. Nie działa wymiana pozycji na żywo ani radar.

Przed wyjazdem pobierz fragment lasu na Wi-Fi dla podkładu i warstw, których używasz, i sprawdź zakazy wstępu w dniu wyjazdu.

![Ramka pobierania mapy offline](img/10-offline.jpg)

*Rys. 12. Zaznaczanie fragmentu offline: czerwona ramka z uchwytami i kompaktowy panel zoomów, szacunku i postępu.*

## 11. Układ poziomy i scenariusze

![Układ poziomy aplikacji](img/14-uklad-poziomy.jpg)

*Rys. 13. Układ poziomy: belka w jednym wierszu, pasek „Śledzę…” na dole jak w pionie, przyciski dopasowania, celownika i menu na dole po prawej, baner nawigacji w lewym górnym rogu mapy.*

Po obróceniu telefonu belka zostaje jednowierszowa (kropka, klucz, GPS), panel śledzenia jest na dole i zwija się do jednego wiersza do czasu wywołania, a rozwinięta lista ma ograniczoną wysokość i przewija się. Środek mapy zostaje wolny.

### Scenariusz: powrót do auta

- Po zaparkowaniu dodaj punkt AUTO bieżącą pozycją i poczekaj na dokładność kilku metrów.

- W lesie dotknij ikony AUTO albo rozwiń panel i wybierz **NAWIGUJ**.

- Idź tak, by czerwona strzałka banera wskazywała w górę; odległość maleje, azymut prowadzi w linii prostej — wybieraj przejścia po drogach z mapy.

### Scenariusz: dwie grupy

Załóż klucze „Rodzina” i „Znajomi”, wyślij każdy kod tylko właściwym osobom przyciskiem **Wyślij**. Przełączenie aktywnego klucza przełącza osoby i punkty — nic nie migruje między grupami.

## 12. Typowe problemy i FAQ

| Objaw | Co sprawdzić |
|---|---|
| Nie widzimy się w grupie | Ten sam aktywny klucz i kod co do znaku, różne nazwy, sesja działa (autostart albo Start), dane mobilne. Wszyscy na aktualnej wersji — starsze mogą nie zapisywać usunięć punktów i wskrzeszać je po połączeniu. |
| Kropka bursztynowa / szara | Łączenie albo rozłączenie: brak internetu lub słaby zasięg. Status w Technikaliach → Informacje; „1 broker” wystarcza, „2 brokery” to norma. |
| „GPS —” / pozycja skacze | Wyjdź spod gęstych koron, lokalizacja dokładna, poczekaj na fix. ±20–50 m w lesie bywa normalne. |
| Pozycja zamiera w kieszeni | Technikalia → ustawienia baterii: działanie w tle bez ograniczeń, wyłącz oszczędzanie baterii dla aplikacji. |
| Osoba szara, „pozycja nieaktualna” | Starsza niż 2 minuty: zasięg, Stop albo bateria. Użyj radaru, by wymusić świeży odczyt. |
| Radar nie działa | Najpierw Start; limit raz na 10 s; osoba „tylko odbiór” nie odpowiada; telefony starsze niż v3.1 ignorują żądanie. |
| Mapa pusta offline | Fragment nie był pobrany ani obejrzany. Pobierz go w Warstwach (limit 3000 kafelków — zmniejsz ramkę lub zoom). |
| Aktualizacja się nie pokazuje | Automatyczna maks. raz na 24 h i cicha; po „Później” 7 dni ciszy. Sprawdź ręcznie w Technikaliach. |
| Usunięty punkt wraca | Ktoś w grupie ma starą wersję albo był offline. Zaktualizujcie wszystkie telefony. |
| Strzałka nie zgadza się z kierunkiem | Kalibracja kompasu: ósemki telefonem, poziomo, z dala od metalu i magnesów w etui. |

**Czy aplikacja działa bez internetu?** Mapa z cache, GPS, azymuty i punkty tak; wymiana pozycji nie. **Czy punkty są prywatne?** Nie — widzi je aktywna grupa. **Czy trasa się zapisuje?** Nie, aplikacja nie zapisuje śladu ani nie eksportuje GPX/KML.

## 13. Bezpieczeństwo, glosariusz i ściąga

- **Kod = hasło.** Wysyłaj go tylko swojej grupie; po wycieku wygeneruj nowy klucz i przekaż go wszystkim.

- **Sesja tylko na czas wyjścia.** Po powrocie Stop albo ✕ Zamknij; ▾ Praca w tle celowo zostawia wysyłkę włączoną.

- **GPS to nie gwarancja** pod koronami drzew. Ustalcie punkt zbiórki (AUTO) i godzinę powrotu; sprawdź zakazy wstępu, zagrożenie pożarowe i pogodę.

- Idąc za strzałką, patrz pod nogi — azymut prowadzi prosto, także przez bagna i rowy.

### Glosariusz prostym językiem

**Azymut** — kierunek jak na kompasie: 0° północ, 90° wschód, 180° południe, 270° zachód. **POI** — punkt na mapie (miejsce). **Klucz grupy** — nazwana „przepustka” z kodem; każda grupa ma własną. **Broker** — serwer-pośrednik przekazujący zaszyfrowane pozycje. **Kafelek** — mały kwadrat mapy; offline pobierasz ich paczkę. **Cache** — pamięć podręczna telefonu z zapisanymi kafelkami. **Fix GPS** — telefon ustalił pozycję z satelitów. **Limbus** — pierścień busoli wokół Twojej kropki.

### Ściąga

| Element | Działanie |
|---|---|
| Start / Stop, ▾, ✕ | Sesja grupy; praca w tle; zamknięcie z potwierdzeniem. |
| ☰ → Warstwy / Pinezka / Osoby / Radar / Celownik / + − / Zębatka | Mapa i offline; punkty; osoby; wymuszenie odczytu; moja pozycja; zoom; Technikalia. |
| Dopasowanie widoku / celownik przy ☰ | Objąć śledzonych / wrócić do mnie; widoczne tylko, gdy potrzebne. |
| Dolna belka, oko, dymek/ikona | Panel azymutów; pokaż na mapie; menu obiektu z NAWIGUJ. |
| Krzyżyk na środku mapy | Dotknij, aby dodać punkt w tym miejscu. |

Historia w skrócie: v1.7 obrót i offline, v2.0 autoupdate, v2.4 autostart, v2.7 klucze i dymki, v3.1 radar, v3.4 nawigacja i układ poziomy, v3.5 Technikalia, v3.8 dopasowanie widoku, v3.9 numeracja po aktywnych punktach, v4.0 zmiana/usuwanie POI tylko przez właściciela, v4.1 opisy na krawędziach i oczko pokaż/ukryj, v4.2 ikona dymka pokaż/ukryj opis, v4.3 zbiorczy dymek i oczko w górnym wierszu belki, v4.4 ikona punktu na mapie, v4.5 auta i sortowanie listy, v4.6 wyróżniki AUTO01/AUTO02, usuwanie cudzego POI za zgodą właściciela i usunięte ikony militarne, v4.7 optymalizacja działania, v4.8 usprawnienia nawigacji, v4.9 usprawnienia mapy, v5.0–v5.1 optymalizacja, v5.2 synchronizacja nazw POI, v5.3 ikony POI bez białych okręgów, v5.4 właściciel pod nazwą każdego POI, v5.5 osobna ikona azymutu obok dymka i oka, v6.0 optymalizacja pamięci i szybkości. Grzybobranie v6.0 (versionCode 60). Mapy: OpenStreetMap, OpenTopoMap, Geoportal, Esri, Bank Danych o Lasach. Instrukcję przygotowała Doda, 31 grudnia 2026 r.
