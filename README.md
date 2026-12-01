# Test praktyczny #02 – Cities App

**Przedmiot: Zaawansowane aplikacje webowe**

**Czas na wykonanie zadania: 2 godziny lekcyjne (90 minut).**

Celem zadania jest samodzielne przygotowanie aplikacji umożliwiającej przeglądanie i wyszukiwanie miast wartych odwiedzenia z wykorzystaniem Next.js i TypeScript.

Test został podzielony na zadanie podstawowe i rozszerzone. Nie musisz wykonać wszystkich funkcjonalności, aby otrzymać ocenę pozytywną. W pierwszej kolejności skup się na zadaniu podstawowym, a następnie realizuj kolejne elementy zadania rozszerzonego.

Poprawność, jakość i samodzielność wykonania kodu są ważniejsze niż liczba zaimplementowanych funkcjonalności. Nie poświęcaj nadmiernie dużo czasu na wygląd aplikacji.

---

## Zasady pracy i samodzielności

### Historia commitów

* Wykonuj commit po zakończeniu każdej logicznej części zadania, np. konfiguracji projektu, przygotowaniu danych, routingu, wyszukiwarce, sortowaniu czy filtrowaniu.

* Każdy commit powinien posiadać czytelną, opisową nazwę w języku angielskim, która odzwierciedla rzeczywiście wprowadzone zmiany.

Przykłady poprawnych nazw commitów:

* `Initialize Next.js project`
* `Add city data and TypeScript types`
* `Implement main navigation`
* `Implement city search functionality`
* `Add city filtering by continent`

Unikaj nazw, które nie dostarczają informacji o wprowadzonych zmianach, np. `update`, `fix`, `test`, `changes`, `commit1` czy `final`.

* Historia commitów powinna przedstawiać rzeczywisty, logiczny i stopniowy rozwój aplikacji. Nie twórz sztucznej historii commitów po zakończeniu całego zadania.

* **Oddanie całego rozwiązania w jednym commicie lub przedstawienie nielogicznej historii zmian, która nie odzwierciedla naturalnego procesu tworzenia aplikacji, będzie traktowane jako podejrzenie plagiatu (pracy niesamodzielnej) i będzie podstawą do weryfikacji samodzielności wykonania zadania.**

### Korzystanie z AI (LLM)

* Możesz wykorzystać AI do wygenerowania danych testowych oraz jako pomoc w nauce i zrozumieniu zagadnień.

* Nie kopiuj bez zrozumienia gotowego kodu wygenerowanego przez LLM (np. ChatGPT, Claude lub GitHub Copilot).

* Jeżeli korzystasz z funkcji, metod, hooków lub innych rozwiązań, których nie omawialiśmy na lekcjach, upewnij się, że rozumiesz, jak działają, dlaczego ich używasz i jaki problem rozwiązują.

* **Musisz być w stanie samodzielnie wyjaśnić działanie każdego fragmentu oddanego kodu, niezależnie od tego, skąd pochodziło rozwiązanie.**

* Nauczyciel może poprosić Cię o wyjaśnienie wybranego fragmentu kodu lub jego samodzielną modyfikację w celu zweryfikowania Twojej wiedzy i samodzielności.

* Oddanie skopiowanego rozwiązania jako własnej pracy będzie traktowane jako plagiat.

---

## Zadanie podstawowe

### 1. Przygotowanie projektu

* Utwórz publiczne repozytorium na GitHubie o nazwie `cities-app`.
* Utwórz aplikację z wykorzystaniem Next.js, TypeScript, App Router oraz ESLint.
* Wykorzystaj strukturę projektu z katalogiem `src`.
* Upewnij się, że polecenia `npm run dev` oraz `npm run lint` działają poprawnie. W razie potrzeby dodaj skrypt `lint` uruchamiający `eslint .`.
* Pracuj na osobnym branchu i wykonuj commit po zakończeniu każdej logicznej części zadania, zgodnie z zasadami opisanymi powyżej.

### 2. Przygotowanie danych

Przygotuj plik `cities.json` zawierający listę 20 różnych miast wartych odwiedzenia. Możesz wykorzystać AI do wygenerowania danych.

Każde miasto powinno posiadać następujące informacje:

* Unikatowy identyfikator.
* Nazwę miasta.
* Unikatowy slug miasta (np. `new-york`, `barcelona`, `los-angeles`).
* Nazwę państwa.
* Nazwę kontynentu.
* Orientacyjny dzienny koszt pobytu jednej osoby (w PLN).
* Krótki opis miasta i jego atrakcji turystycznych.

Zdefiniuj własny typ `City` w TypeScript, który będzie odzwierciedlał strukturę przygotowanych danych.

Slug będzie wykorzystywany do tworzenia czytelnych i przyjaznych dla SEO adresów URL w zadaniu rozszerzonym. Powinien zawierać wyłącznie małe litery alfabetu łacińskiego, cyfry oraz myślniki zamiast spacji.

Dzienny koszt pobytu powinien być pojedynczą wartością liczbową.

Przygotowane dane powinny zawierać miasta z co najmniej trzech różnych kontynentów.

Koszty pobytu mogą być orientacyjnymi danymi testowymi. Nie jest wymagane weryfikowanie aktualnych cen.

### 3. Routing i nawigacja

Wykorzystaj App Router dostępny w Next.js.

Aplikacja powinna posiadać dwie strony:

* `/` – strona główna zawierająca krótką informację o aplikacji.
* `/cities` – strona zawierająca listę miast.

Przygotuj wspólną nawigację, która umożliwi przechodzenie pomiędzy stronami bez przeładowywania całej aplikacji.

Wykorzystaj komponent `Link` dostępny w Next.js.

### 4. Wyświetlanie listy miast

Na stronie `/cities` wyświetl wszystkie miasta znajdujące się w pliku `cities.json`.

Przygotuj osobny, wielokrotnego użytku komponent `CityCard`, który będzie odpowiedzialny za wyświetlanie informacji o pojedynczym mieście.

Każda karta powinna zawierać:

* Nazwę miasta.
* Nazwę państwa.
* Nazwę kontynentu.
* Dzienny koszt pobytu w PLN.

Lista powinna być generowana dynamicznie na podstawie danych z pliku JSON, a nie wpisana ręcznie w JSX.

Pamiętaj o prawidłowej semantyce HTML podczas tworzenia kart oraz listy miast.

### 5. Wyszukiwarka

Na stronie `/cities` przygotuj wyszukiwarkę, która umożliwi wyszukiwanie miast na podstawie ich nazwy.

* Wyniki powinny aktualizować się podczas wpisywania tekstu.
* Wyszukiwarka nie powinna rozróżniać wielkości liter.
* Wyczyszczenie pola wyszukiwania powinno przywrócić pełną listę miast (z uwzględnieniem ewentualnych aktywnych filtrów).
* Jeżeli żadne miasto nie spełnia kryteriów wyszukiwania, wyświetl odpowiedni komunikat.

### 6. Sortowanie

Rozbuduj stronę `/cities` o możliwość sortowania listy miast.

Dostępne opcje sortowania:

* Domyślnie – kolejność z pliku JSON.
* Alfabetycznie według nazwy miasta (A-Z).
* Według dziennego kosztu pobytu – od najniższego do najwyższego.
* Według dziennego kosztu pobytu – od najwyższego do najniższego.

Zmiana sposobu sortowania powinna automatycznie aktualizować wyświetlaną listę.

Nie modyfikuj oryginalnej tablicy danych podczas sortowania.

### 7. Filtrowanie

Dodaj możliwość filtrowania miast według kontynentu.

Użytkownik powinien mieć możliwość wyświetlenia wszystkich miast lub wybrania jednego z kontynentów występujących w przygotowanych danych.

Wyszukiwanie, sortowanie oraz filtrowanie powinny działać jednocześnie, niezależnie od kolejności ich ustawiania.

Przykładowo użytkownik powinien mieć możliwość wyświetlenia wyłącznie miast europejskich, posortowanych według najniższego dziennego kosztu pobytu, a następnie zawężenia wyników za pomocą wyszukiwarki.

### Server Components i Client Components

Pamiętaj o prawidłowym rozdzieleniu Server Components i Client Components.

* Pozostaw pliki `page.tsx` jako Server Components.
* Wydziel interaktywne elementy aplikacji do odpowiednich Client Components.
* Nie stosuj dyrektywy `use client` w komponentach, które jej nie wymagają.
* Każdy komponent powinien posiadać jasno określoną odpowiedzialność.

---

## Zadanie rozszerzone

### 1. Dynamiczny routing – podstrona szczegółów miasta

Rozbuduj aplikację o indywidualną podstronę każdego miasta, wykorzystując dynamiczny routing dostępny w Next.js.

Adres URL powinien być oparty na unikatowym slugu miasta, a nie jego identyfikatorze. Pamiętaj, że czytelne i opisowe adresy URL są istotne zarówno z perspektywy użytkownika, jak i SEO.

Przykładowe adresy URL:

* `/cities/barcelona`
* `/cities/new-york`
* `/cities/tokyo`

Kliknięcie w kartę miasta lub dedykowany link na karcie powinno przenosić użytkownika do podstrony zawierającej szczegółowe informacje o wybranym mieście.

Na podstronie powinny znaleźć się:

* Nazwa miasta.
* Nazwa państwa.
* Nazwa kontynentu.
* Dzienny koszt pobytu w PLN.
* Opis miasta i jego atrakcji turystycznych.
* Możliwość powrotu do listy miast.

Dane powinny być pobierane z przygotowanej listy na podstawie slugu miasta znajdującego się w adresie URL.

Nie twórz osobnych, statycznych plików dla każdego miasta. Wykorzystaj dynamiczny segment routingu.

Jeżeli miasto o podanym slugu nie istnieje, wyświetl odpowiedni komunikat lub stronę 404.

Podstrona szczegółów miasta powinna pozostać Server Component.

### 2. Dodawanie miast do ulubionych

W komponencie `CityCard` dodaj przycisk umożliwiający dodanie miasta do ulubionych lub usunięcie go z ulubionych.

* Lista ulubionych miast powinna być przechowywana w stanie komponentu rodzica odpowiedzialnego za listę miast, a nie w stanie pojedynczej karty.

* Wykorzystaj komunikację pomiędzy komponentem rodzica a komponentami dzieci, przekazując odpowiednie dane i funkcje (callbacki).

* To samo miasto nie może zostać dodane do ulubionych więcej niż raz.

* Przycisk powinien odzwierciedlać aktualny stan, wyświetlając „Dodaj do ulubionych” lub „Usuń z ulubionych”.

* Nad listą miast wyświetl informację o aktualnej liczbie ulubionych miast.

* Wyszukiwanie, sortowanie oraz filtrowanie nie powinny usuwać miast z listy ulubionych.

* Po ponownym wyświetleniu wcześniej odfiltrowanego miasta jego przycisk powinien nadal odzwierciedlać aktualny stan ulubionych.

Nie jest wymagane zapisywanie ulubionych miast w `localStorage` ani przechowywanie ich po odświeżeniu aplikacji lub opuszczeniu strony `/cities`.

Jeżeli karta miasta zawiera link do podstrony szczegółów, kliknięcie przycisku dodawania do ulubionych nie powinno powodować przejścia na tę podstronę.

Pamiętaj o prawidłowej semantyce HTML. Nie zagnieżdżaj elementów interaktywnych, takich jak przycisk, wewnątrz linku.

---

## Jakość kodu i dobre praktyki

Podczas realizacji zadania pamiętaj o zasadach i dobrych praktykach omawianych na lekcjach. Samo działanie aplikacji nie jest jedynym kryterium oceny.

### Nazewnictwo

* Nazwy zmiennych, funkcji, komponentów, typów oraz właściwości obiektów powinny być zapisane w języku angielskim.

* Stosuj opisowe nazewnictwo, które pozwala zrozumieć przeznaczenie danego elementu bez konieczności analizowania jego implementacji.

* Unikaj niejasnych nazw, takich jak `x`, `tmp`, `abc`, `data1` czy `func`.

* Stosuj odpowiednie konwencje nazewnictwa, w szczególności `camelCase` dla zmiennych i funkcji oraz `PascalCase` dla komponentów i typów TypeScript.

* Zachowaj spójność nazewnictwa w całym projekcie.

### Semantyka HTML

* Wykorzystuj elementy HTML zgodnie z ich przeznaczeniem.

* Pamiętaj o elementach semantycznych, takich jak `header`, `nav`, `main`, `section`, `article` oraz `footer`, tam gdzie ich zastosowanie jest uzasadnione.

* Zachowaj prawidłową hierarchię nagłówków.

* Do nawigacji wykorzystuj linki, a do wykonywania akcji przyciski.

* Pamiętaj o odpowiednich etykietach dla pól wyszukiwania oraz elementów formularzy.

* Rozważ wykorzystanie elementów `dl`, `dt` i `dd` do prezentowania właściwości miasta, takich jak państwo, kontynent czy koszt pobytu.

* Nie wykorzystuj elementów `div` i `span` w miejscach, w których istnieje bardziej odpowiedni element semantyczny.

### React i TypeScript

* Kod powinien być czytelny i podzielony na odpowiednie komponenty.
* Wykorzystaj TypeScript i unikaj stosowania typu `any`.
* Prawidłowo rozdziel Server Components i Client Components.
* Oddziel logikę filtrowania, wyszukiwania i sortowania od JSX.
* Unikaj niepotrzebnego powielania kodu.
* Nie modyfikuj bezpośrednio wartości przechowywanych w stanie.
* Unikaj przechowywania w stanie wartości, które można wyliczyć na podstawie istniejących danych lub stanu.
* Nie wykorzystuj `useEffect` bez uzasadnionej potrzeby.

---

## Wymagania końcowe

* Aplikacja powinna być funkcjonalna i czytelna dla użytkownika.
* Wystarczy podstawowa stylizacja CSS. Zaawansowany design nie jest wymagany.
* Aplikacja powinna działać bez błędów w konsoli przeglądarki.
* Kod powinien przechodzić sprawdzanie przez ESLint (`npm run lint`).
* Historia commitów powinna odzwierciedlać kolejne etapy tworzenia aplikacji.
* Wszystkie commity powinny posiadać opisowe nazwy w języku angielskim.
* Po zakończeniu pracy utwórz Pull Request i wykonaj merge do głównego brancha (`main` lub `master`).

---

## Kryteria oceniania

| Ocena | Wymagania |
| --- | --- |
| 2 | Poprawna konfiguracja projektu, dane, typy TypeScript i dynamiczne wyświetlanie listy miast |
| 3 | Dodatkowo podstawowy routing, nawigacja i wyszukiwarka |
| 4 | Kompletne zadanie podstawowe, w tym sortowanie i filtrowanie |
| 5 | Dodatkowo dynamiczny routing oparty na slugu i podstrony szczegółów miast |
| 6 | Całość zadania, w tym obsługa ulubionych, komunikacja między komponentami i odpowiednia jakość kodu |

Na każdą ocenę obowiązują zasady samodzielności, regularnych commitów i oddania zadania.

Pod uwagę będzie brana również jakość kodu, semantyka HTML, nazewnictwo, organizacja projektu oraz umiejętność wyjaśnienia zastosowanych rozwiązań.

---

## Oddanie zadania

Prześlij link do swojego publicznego repozytorium na GitHubie na adres `bartosz.ciach@technischools.com`.

Przed oddaniem zadania upewnij się, że wszystkie zmiany zostały wysłane do zdalnego repozytorium, a aplikacja działa poprawnie.

**Powodzenia!**
