# Projekt zaliczeniowy – Języki Obiektowe (Gra platformowa 2D w C++)

## 1. Opis projektu i architektury

Program realizuje dwuwymiarową grę platformową typu *endless jumper* w czystym C++ z interfejsem graficznym opartym o **WinAPI / GDI** (podwójne buforowanie przez `BitBlt` oraz obsługa przezroczystości postaci przez `TransparentBlt`) i diagnostycznym interfejsem konsolowym. Projekt został podzielony na cztery moduły:

* `cialo/grafika.h` i `cialo/grafika.cpp` – hierarchia platform, ładowanie bitmap, operacje CRUD, generowanie i przesuwanie mapy oraz renderowanie.
* `cialo/ruch.h` i `cialo/ruch.cpp` – fizyka gracza, sterowanie, kolizje AABB oraz system żyć.
* `cialo/punkty.h` i `cialo/punkty.cpp` – system punktacji zliczający unikalne odwiedzone platformy.
* `cialo/main.cpp` – inicjalizacja okna WinAPI, pętla gry, obsługa wejścia i wyjątków.

---

## 2. Szczegółowy opis klas i funkcji

### Moduł `grafika.h` / `grafika.cpp`

#### Funkcje pomocnicze i struktury
* **`struct Szab_graf`** – struktura przechowująca szablon graficzny platformy: uchwyt bitmapy (`HBITMAP bitmap`), wymiary (`float width`, `float height`) oraz kolor zapasowy (`COLORREF kol_zap`).
* **`static HBITMAP wczytajObraz(const std::string& nazwaPliku, int szer, int wys)`** – funkcja pomocnicza (widoczna wyłącznie w `grafika.cpp`) wczytująca bitmapę `.bmp` z katalogu `obrazy/` (sprawdza różne ścieżki względne) za pomocą `LoadImageA`.

#### Klasa bazowa `Platforma`
* **`Platforma()`** – konstruktor domyślny inicjalizujący pola wartościami początkowymi.
* **`Platforma(const std::string& nazwa, float x, float y, float width, float height, HBITMAP bmp, COLORREF kolor)`** – konstruktor parametryczny walidujący wymiary i przypisujący zasoby graficzne.
* **`virtual ~Platforma()`** – destruktor wirtualny zapewniający bezpieczne zwalnianie obiektów klas pochodnych przez wskaźnik do klasy bazowej.
* **`getNazwa()`, `getX()`, `getY()`, `getWidth()`, `getHeight()`** – stałe metody dostępowe (`const`) zwracające właściwości platformy.
* **`setNazwa(const std::string& nazwa)`** – ustawia nazwę platformy; rzuca `std::invalid_argument` dla pustego napisu.
* **`setPozycja(float x, float y)`** – ustawia współrzędne platformy z walidacją granic; rzuca `std::out_of_range` dla błędnej pozycji.
* **`setWymiary(float width, float height)`** – ustawia wymiary platformy; rzuca `std::invalid_argument` dla wartości niedodatnich.
* **`przesunY(float dy)`** – przesuwa platformę w dół o wartość `dy` podczas ruchu kamery w górę (z pominięciem ograniczeń `setPozycja`, aby platformy mogły płynnie zniknąć poza dolną krawędzią ekranu).
* **`virtual void rysuj(HDC memDC) const`** – rysuje teksturę platformy (`BitBlt`) lub kolor zapasowy (`FillRect`) na kontekście urządzenia w pamięci (`memDC`).
* **`virtual void aktualizuj(float dt)`** – aktualizuje stan platformy w oparciu o czas klatki `dt` (w klasie bazowej platforma jest statyczna).
* **`virtual float pob_mno_Skok() const`** – zwraca mnożnik siły skoku (domyślnie `1.0f`).
* **`virtual std::string pob_typ() const`** – zwraca tekstową nazwę typu platformy.
* **`operator==(const Platforma& inne) const`** – porównuje dwie platformy po nazwie lub współrzędnych `(x, y)` w celu wykrywania duplikatów.
* **`operator<(const Platforma& inne) const`** – porównuje platformy po współrzędnej `y` (wykorzystywane przez `std::min_element` do znajdowania najwyższej platformy).
* **`operator<<(std::ostream& os, const Platforma& p)`** – zaprzyjaźniony operator strumieniowy wypisujący parametry platformy do konsoli.

#### Klasa pochodna `Plat_zwykla : public Platforma`
* **`Plat_zwykla(...)`** – konstruktor przekazujący parametry do klasy bazowej `Platforma`.
* **`rysuj(HDC memDC) const override`** – wywołuje bazową metodę rysowania dla standardowej platformy.
* **`pob_mno_Skok() const override`** – zwraca standardowy mnożnik skoku (`1.0f`).
* **`pob_typ() const override`** – zwraca `"Zwykla"`.

#### Klasa pochodna `Plat_ruch : public Platforma`
* **`Plat_ruch(...)`** – konstruktor inicjalizujący dodatkowe pola: mnożnik skoku (`mno_skok`), prędkość poziomą (`pred`) oraz zakres ruchu (`minX`, `maxX`).
* **`setMnoS(float mno)`** – ustawia mnożnik skoku; rzuca `std::invalid_argument`, jeśli wartość jest niedodatnia.
* **`rysuj(HDC memDC) const override`** – wywołuje `Platforma::rysuj(memDC)` i dorysowuje żółty/złoty pasek na górnej krawędzi odróżniający platformę sprężystą.
* **`aktualizuj(float dt) override`** – przesuwa platformę w poziomie i odwraca kierunek ruchu po osiągnięciu granic `minX` lub `maxX`.
* **`pob_mno_Skok() const override`** – zwraca zwiększony mnożnik skoku (domyślnie `1.35f`).
* **`pob_typ() const override`** – zwraca `"Ruchoma"`.

#### Klasa zarządzająca `Main_graf`
* **`Main_graf(int szer, int wys)`** – konstruktor inicjalizujący generator liczb losowych, wczytujący bitmapy (`tlo.bmp`, `tlo2.bmp`, `postac.bmp`, `plat_1.bmp`–`plat_3.bmp`) oraz rejestrujący szablony platform.
* **`~Main_graf()`** – destruktor zwalniający wszystkie dynamiczne obiekty platform (`czysc_Plat()`) oraz uchwyty bitmap GDI (`DeleteObject`).
* **`dodaj_szab_Plat(const std::string& plik, float w, float h, COLORREF kolor)`** – wczytuje teksturę i zapisuje szablon `Szab_graf` w wektorze `grafika`.
* **`czysc_Plat()`** – zwalnia pamięć wszystkich wskaźników w wektorze `platformy` (`delete`) i czyści kontener.
* **`dodaj_Plat(Platforma* plat)`** – (CRUD: Create) dodaje nową platformę; rzuca `std::invalid_argument` dla `nullptr` oraz `std::runtime_error`, gdy wykryje duplikat przez `operator==`.
* **`us_ost_Plat()`** – (CRUD: Delete) usuwa ostatnią platformę z wektora; rzuca `std::out_of_range` przy próbie usunięcia jedynej (startowej) platformy.
* **`znajdz_Plat_nazw(const std::string& nazwa) const`** – (CRUD: Read) wyszukuje platformę po nazwie; rzuca `std::runtime_error`, jeśli obiekt nie istnieje.
* **`mod_Plat(const std::string& nazwa, float x, float y)`** – (CRUD: Update) wyszukuje platformę po nazwie i modyfikuje jej pozycję.
* **`gen_Poz()`** – czyści mapę, resetuje przejście tła i generuje piętrowo układ startowy (platforma startowa `Plat_1` na dole + 4 kolejne platformy z bezpiecznym odstępem pionowym `sz.height + 70.f + rand() % 15`). Wyszukuje najwyższą platformę za pomocą `std::min_element` i `operator<`.
* **`przesun_Mape(float dy)`** – przesuwa wszystkie platformy w dół o `dy`, płynnie przechodzi z `tlo.bmp` na `tlo2.bmp` (z efektem paralaksy `0.5f`), usuwa platformy poza dolną krawędzią ekranu i dynamicznie generuje nowe u góry mapy.
* **`aktualizuj(float dt)`** – polimorficznie wywołuje `plat->aktualizuj(dt)` dla wszystkich obiektów w wektorze `platformy`.
* **`rysuj(HDC hdc, float graczX, float graczY, float graczW, float graczH, int zycia, int punkty) const`** – realizuje podwójne buforowanie (`CreateCompatibleDC`, `CreateCompatibleBitmap`): rysuje tło, wszystkie platformy, postać gracza z automatycznym wycinaniem koloru tła (`GetPixel(pDC, 0, 0)` + `TransparentBlt`) oraz pasek interfejsu z liczbą żyć i punktów, po czym kopiuje gotową klatkę na ekran (`BitBlt`).
* **`getPlatformy()`, `getSzerOkna()`, `getWysOkna()`** – gettery zwracające referencję do wektora platform i wymiary okna.

---

### Moduł `ruch.h` / `ruch.cpp`

#### Klasa `Gracz`
* **`Gracz(float width, float height, int start_hp)`** – konstruktor inicjalizujący wymiary postaci, parametry fizyki (prędkość, grawitację, siłę skoku) oraz liczbę żyć; waliduje dane wejściowe (rzuca `std::invalid_argument`).
* **`getX()`, `getY()`, `getWidth()`, `getHeight()`, `getHp()`** – stałe gettery zwracające stan gracza.
* **`setPozycja(float nx, float ny)`** – ustawia współrzędne gracza (używane m.in. przy blokowaniu postaci na połowie wysokości ekranu podczas scrollowania mapy).
* **`setHp(int noweHp)`** – ustawia liczbę żyć z walidacją (`std::invalid_argument` dla wartości ujemnych).
* **`przecina(const Platforma& plat) const`** – sprawdza kolizję prostokątów (AABB – *Axis-Aligned Bounding Box*) między postacią a podaną platformą.
* **`ustaw_na_start(const std::vector<Platforma*>& platformy)`** – ustawia postać na środku pierwszej platformy i zeruje prędkość pionową; rzuca `std::runtime_error`, gdy wektor platform jest pusty.
* **`aktualizuj(float dt, const std::vector<Platforma*>& platformy, int wys_okna, Punkty& punkty)`** – obsługuje sterowanie (`A`/`D` – ruch poziomy, `W`/`Spacja` – skok z polimorficznym mnożnikiem `plat->pob_mno_Skok()`), grawitację, rozdzielanie kolizji w osi X i Y, zaliczanie punktów przez `punkty.zalicz_Plat(plat)` oraz utratę życia (`*this -= 1`) po spadnięciu poniżej dolnej krawędzi okna.
* **`operator-=(int obrazenia)`** – zmniejsza liczbę żyć gracza (nie pozwala spaść poniżej `0`).
* **`operator+=(int leczenie)`** – zwiększa liczbę żyć gracza.
* **`operator<<(std::ostream& os, const Gracz& g)`** – wypisuje pozycję i liczbę żyć gracza do strumienia.

---

### Moduł `punkty.h` / `punkty.cpp`

#### Klasa `Punkty`
* **`Punkty()`** – konstruktor domyślny zerujący wynik.
* **`getWynik() const`** – zwraca aktualną liczbę zdobytych punktów.
* **`oznacz_start(const Platforma* plat)`** – wpisuje nazwę platformy startowej do zbioru `odwiedzone` bez przyznawania punktu.
* **`zalicz_Plat(const Platforma* plat)`** – dodaje nazwę platformy do zbioru `std::set<std::string> odwiedzone`; jeśli platforma nie była wcześniej odwiedzona (`insert().second == true`), zwiększa `wynik` o 1 i loguje zdobycie punktu.
* **`reset()`** – zeruje wynik i czyści historię odwiedzonych platform.
* **`operator<<(std::ostream& os, const Punkty& p)`** – wypisuje aktualny wynik do strumienia.

---

### Moduł `main.cpp`

* **`LRESULT CALLBACK WindowProc(HWND hwnd, UINT uMsg, WPARAM wParam, LPARAM lParam)`** – procedura okna WinAPI obsługująca komunikaty systemowe (m.in. zamknięcie okna `WM_DESTROY` wywołujące `PostQuitMessage(0)`).
* **`int main()`** – punkt wejścia programu: rejestruje klasę okna (`WNDCLASSA`), tworzy okno (`CreateWindowExA`), inicjalizuje obiekty `Main_graf`, `Gracz` i `Punkty` w bloku `try-catch`, uruchamia główną pętlę gry (~60 FPS) z obsługą klawiszy (`R`, `1`, `2`, `3`), przesuwaniem kamery po przekroczeniu połowy ekranu oraz bezpieczną obsługą wyjątków.

---

## 2. Zastosowane mechanizmy programowania obiektowego

* **Hermetyzacja:** pola klas są `private` lub `protected`, dostęp odbywa się przez gettery `const` oraz settery z walidacją.
* **Dziedziczenie i polimorfizm:** hierarchia `Platforma` -> `Plat_zwykla`, `Plat_ruch`; przechowywanie wskaźników bazowych w `std::vector<Platforma*>` i wywoływanie metod wirtualnych (`rysuj`, `aktualizuj`, `pob_mno_Skok`, `pob_typ`).
* **Przeciążanie operatorów:** `==`, `<`, `<<` (w `Platforma`), `-=`, `+=`, `<<` (w `Gracz`), `<<` (w `Punkty`).
* **Obsługa wyjątków:** rzucanie i obsługa `std::invalid_argument`, `std::out_of_range` oraz `std::runtime_error`.

---

## 3. Kompilacja i sterowanie

### Kompilacja (z katalogu `projekt/gra`)
```powershell
g++ cialo/main.cpp cialo/grafika.cpp cialo/ruch.cpp cialo/punkty.cpp -o ../output/main.exe -lgdi32
../output/main.exe

Klawisz	Akcja
A / D	Ruch postaci w lewo / w prawo
W / Spacja	Skok
R	Reset poziomu i losowanie nowej mapy
1	Dodanie nowej platformy (operacja CRUD)
2	Usunięcie ostatniej platformy (operacja CRUD + test wyjątku)
3	Modyfikacja pozycji platformy Plat_2 (operacja CRUD)
```
---

## 4. Struktura katalogów projektu

```text
gra-main/
├── main.exe               # Skompilowany plik wykonywalny gry
├── README.md              # Dokumentacja projektu
├── cialo/                 # Pliki źródłowe i nagłówkowe C++
│   ├── main.cpp
│   ├── grafika.h / grafika.cpp
│   ├── ruch.h / ruch.cpp
│   └── punkty.h / punkty.cpp
└── obrazy/                # Zasoby graficzne (24-bitowe .bmp)
    ├── tlo.bmp, tlo2.bmp
    ├── postac.bmp
    └── plat_1.bmp, plat_2.bmp, plat_3.bmp
```

## 5. Diagram relacji między klasami

```text
                  ┌──────────────────────┐
                  │      Platforma       │ (klasa bazowa)
                  └──────────┬───────────┘
                             │ dziedziczenie publiczne
             ┌───────────────┴───────────────┐
             ▼                               ▼
  ┌─────────────────────┐         ┌─────────────────────┐
  │     Plat_zwykla     │         │      Plat_ruch      │
  └─────────────────────┘         └─────────────────────┘

  ┌─────────────────────┐  kompozycja (std::vector<Platforma*>)
  │      Main_graf      │ ───────────────────────────────────────► Platforma
  └─────────────────────┘  kompozycja (std::vector<Szab_graf>)
             │             ───────────────────────────────────────► Szab_graf
             │ używa w main.cpp
             ▼
  ┌─────────────────────┐  zależność (przekazywanie przez referencję)
  │        Gracz        │ ───────────────────────────────────────► Punkty
  └─────────────────────┘

```
## 6. Obsługa wyjątków  i walidacja danych

Wszystkie operacje podatne na błędne dane wejściowe lub naruszenie stanu aplikacji zostały zabezpieczone mechanizmem try-catch:

Typ wyjątku | Miejsce rzucenia | Warunek wywołania | Miejsce obsługi
std::invalid_argumentPlatforma::setNazwa(), setWymiary(), Plat_ruch::setMnoS(), Gracz::Gracz(), Gracz::setHp(), Main_graf::dodaj_Plat() | Pusta nazwa, niedodatnie wymiary/mnożnik skoku, ujemna liczba żyć lub pusty wskaźnik nullptr | main.cpp (główny blok try-catch oraz pętla CRUD)
std::out_of_rangePlatforma::setPozycja(), Main_graf::us_ost_Plat() | Próba ustawienia platformy poza granicami okna lub usunięcia ostatniej (startowej) platformy klawiszem 2 | main.cpp (pętla CRUD – komunikat w konsoli, gra działa dalej)
std::runtime_errorMain_graf::dodaj_Plat(), Main_graf::znajdz_Plat_nazw(), Gracz::ustaw_na_start() | Próba dodania duplikatu platformy (operator==), brak szukanej platformy (np. modyfikacja usuniętej Plat_2 klawiszem 3) lub pusta mapa | main.cpp / Main_graf::gen_Poz()

## 7. Zarządzanie pamięcią i zasobami systemowymi
Dynamiczne obiekty platform (Platforma*): wszystkie obiekty tworzone operatorem new w Main_graf są zwalniane przez delete w metodach czysc_Plat(), us_ost_Plat(), przesun_Mape() (dla platform poza ekranem) oraz w destruktorze ~Main_graf(). Wirtualny destruktor virtual ~Platforma() gwarantuje poprawne wywołanie destruktorów klas pochodnych.

Zasoby WinAPI / GDI: wszystkie uchwyty bitmap (HBITMAP), pędzle (HBRUSH) i konteksty pamięciowe (HDC) są zwalniane po użyciu za pomocą DeleteObject(), DeleteDC() oraz ReleaseDC(), co zapobiega wyciekom uchwytów GDI.

## 8. Wymagania środowiskowe
System operacyjny: Windows 10 / 11 (wymagane API Win32 / GDI).

Kompilator: MinGW / TDM-GCC (g++, standard C++11 lub nowszy).

Biblioteki zewnętrzne: brak – projekt korzysta wyłącznie ze standardowej biblioteki C++ oraz systemowej biblioteki gdi32 (linkowanej flagą -lgdi32).


## 9. Opis testów

### Pierwszy test:

*Uruchamianie za pomocą komendy:*
- "g++ cialo/main.cpp cialo/grafika.cpp cialo/ruch.cpp -o ../output/main.exe -lgdi32
../output/main.exe"
- Generowanie planszy działa tworzy się kilka platform, pierwsza platforma to platforma zwykła oraz mieszanka platform zwykłych i ruchomych.
- Model postaci się nie wczytuje tło się wczytuje. Generowane platformy mają różne wymiary, mnożnik skoków działa poprawnie. 
- System żyć działa system tworzenia kolejnych platform nie działa prawdopodbnie do usunięcia (1 - tworzy platforme, 2 - usuwa, 3 - podnosi pierwszą platformę). 
- Potenclajna zmiana systemu resetowania poziomu (Resetowanie będzie możliwe w każdym momencie a nie tylko w przypadku stracenia wszystkich punktów życia).

*Uruchamianie za pomocą pliku main.exe:*
- Generowanie platform działa właściwie, pierwsza platforma to platforma zwykła a dalsze to mieszanka zwykłych i ruchomych, model postaci i tło się nie wczytuje. 
- Generowane platformy mają różne wymiary, mnożnik skoków działa poprawnie. Zderzając się z ruchomą platformą jesteśmy wystrzeliwywani wyżej.

### Test drugi:
- Gra przestała działać błąd w pliku json


### Test trzeci:
- "g++ cialo/main.cpp cialo/grafika.cpp cialo/ruch.cpp cialo/punkty.cpp -o ../output/main.exe -lgdi32
../output/main.exe"
##### gra uruchamia się poprawnie:
        *skakanie | działa*
        *reset | działa*
        *zmiana tła | działa*
        *generowanie nowych platform | nie do końca działa - podczas generowania niektóre platformy się ze sobą przeplatają co powoduje błąd w ruchu. Odległości są w niektórych przypadkach za małe na postać co blokuje dostęp*
        *postać | nie do końca działa - usunięcie tła z modelu postaci powoduje nie ładowanie się go więc na szerokość i wysokość postaci jest szare tło*
        *przyciski do tworzenia, usuwania i modyfikacji | działa*
        *liczenie punktów | działa*

### Nowa komenda do uruchamiania pozwala na obrazy z przezroczystością:
- g++ cialo/main.cpp cialo/grafika.cpp cialo/ruch.cpp cialo/punkty.cpp -o main.exe -lgdi32 -lmsimg32
./main.exe 

## 10. Wnioski i planowane usprawnienia
- Projekt spełnia założenia programowania obiektowego, łącząc logikę gry 2D z polimorfizmem, operacjami CRUD, przeciążaniem operatorów oraz obsługą wyjątków bez użycia gotowych silników graficznych. W ramach dalszego rozwoju aplikacji zaplanowano:

*Zwiększenie minimalnego odstępu pionowego oraz dodanie detekcji nakładania się w generatorze przesun_Mape(), aby wyeliminować zbyt bliskie generowanie platform.*

*Zastąpienie funkcji BitBlt funkcją TransparentBlt (biblioteka msimg32) dla rysowania postaci, aby uzyskać obsługę przezroczystego tła wokół modelu gracza.*

*Dodanie zapisu najwyższego wyniku (High Score) do pliku tekstowego.*