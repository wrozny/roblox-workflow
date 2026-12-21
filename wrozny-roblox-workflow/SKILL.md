---
name: wrozny-roblox-workflow
description: Twórz, refaktoryzuj i recenzuj projekty Roblox w Luau w stylu Wroznego. Stosuj do organizacji projektu, modułów, runnerów, OOP, ProfileService, ProfileManager, ReplicatedData, dokumentacji i pracy w Studio przez MCP. Dla interfejsów sprawdź wybór Sway.
---

# Roblox w stylu Wroznego

## Zanim zmienisz kod

Przez MCP wybierz otwarty projekt po nazwie i identyfikatorze miejsca. Sprawdź tryb Studio. Trwałe poprawki wprowadzaj w Edit. Przy synchronizacji plików ustal, gdzie jest źródło kodu. Przeczytaj najbliższy podobny moduł, jego runner i przynajmniej jedno wywołanie. Prześledź przepływ od wejścia do zmiany danych i widocznego efektu.

Czytaj również wyłączone skrypty. Często pełnią funkcję README, changelogu, przykładu lub testu. Sprawdź treść, położenie, odwołania i Enabled. Sam stan nie uzasadnia włączenia, usunięcia ani pominięcia pliku. Zwróć uwagę na dzieci skryptu, które mogą być zależnościami innych modułów.

## Gdzie umieścić kod

Jeden moduł odpowiada za jedno zadanie. Oddziel podzadanie, gdy można nazwać jego kontrakt i wskazać właściciela.

| Zasięg | Miejsce |
| --- | --- |
| Tylko jedna funkcjonalność | Dziecko modułu lub runnera, który jej używa |
| Wiele funkcjonalności na serwerze | `ServerScriptService/Modules` |
| Wspólne dla klienta i serwera | `ReplicatedStorage/Modules` |
| Wiele funkcjonalności tylko na kliencie | `ReplicatedStorage/Modules` z kontrolą kontekstu poniżej |
| Wspólne definicje i parametry | Istniejący katalog słowników, zwykle `ReplicatedStorage/Dicts` |
| Komunikacja sieciowa | Istniejąca grupa domenowa w `ReplicatedStorage/Events` |

W bibliotece klienckiej pobierz RunService w Services i zatrzymaj import przed załadowaniem zależności klienta.

```luau
local RunService = game:GetService("RunService")
if RunService:IsServer() then
    error("Can't import with server context!", 2)
end
```

Zachowaj granicę serwera także dla modułów prywatnych. Dzieci replikowanego rodzica są widoczne na kliencie. Grupuj powiązane biblioteki, np. `Modules/Physics`. CarController może wymagać Forces i Collisions. Gdy biblioteka potrzebuje informacji zwrotnej, przekaż zależność, wartość lub callback. Unikaj cykli require.

## Importy przez aliasy Luau

W nowych i zmienianych importach używaj `require("@ReplicatedModules/Square")` dla modułów z ReplicatedStorage/Modules i `require("@ServerModules/ProfileManager")` dla modułów z ServerScriptService/Modules wyłącznie na serwerze. Jeśli projekt posiada katalog Packages, dodaj `@Packages` wskazujący jego rzeczywiste położenie. Nie zakładaj, że alias sam tworzy katalog lub czeka na replikację.

Sprawdź ModuleScript o nazwie `.config` u przodków skryptu wywołującego require. Dodaj brakujące wpisy do `luau.aliases`, zachowując istniejące ustawienia. Klucz w konfiguracji pisz bez @. Ścieżkę oblicz od kontenera .config. Przy zbieżnych nazwach wygrywa najbliższa definicja. W DataModel używaj .config zamiast .luaurc.

Przykład dla `ServerScriptService/.config` przy wspólnych paczkach w ReplicatedStorage/Packages. Pomiń wpis Packages, jeśli tego folderu nie ma. Konfiguracja zwraca literał wymagany przez mechanizm aliasów.

```luau
--[[
    Defines module roots for scripts under ServerScriptService.
    Shared packages live alongside the replicated modules folder.
]]
return {
    luau = {
        aliases = {
            ReplicatedModules = "../ReplicatedStorage/Modules",
            ServerModules = "./Modules",
            Packages = "../ReplicatedStorage/Packages",
        },
    },
}
```

Dla `ReplicatedStorage/.config` ustaw `ReplicatedModules = "./Modules"` i opcjonalnie `Packages = "./Packages"` w tej samej strukturze. Skrypt w StarterPlayerScripts znajduje się poza obiema gałęziami. Sprawdź jego konfigurację także po skopiowaniu do PlayerScripts. Możesz umieścić właściwą logikę w module pod ReplicatedStorage i załadować go z krótkiego runnera przez referencję do instancji. Nie kopiuj ścieżek względnych między różnymi poziomami drzewa.

Zweryfikuj rozwiązywanie aliasów w Script Analysis oraz po właściwej stronie w Play. Zachowaj WaitForChild dla dynamicznych elementów i obiektów spoza obsługiwanych korzeni, np. folderu UI. [Ogłoszenie Roblox o aliasach](https://devforum.roblox.com/t/require-by-string-aliases-now-available/5022154).

## Kto uruchamia funkcjonalność

- `ServerScriptService/*Handler` uruchamia logikę serwera, odbiera żądania i sprawdza ich kontekst.
- `StarterPlayer/StarterPlayerScripts/*Controller` prowadzi lokalny przebieg funkcjonalności, przechowuje jej stan i wywołuje moduły.
- `StarterPlayer/StarterPlayerScripts/*Receiver` odbiera i przekazuje dane do odpowiedniego modułu. Może go przy tym inicjalizować.

Runner może ograniczyć się do require, jeśli import celowo uruchamia funkcję. Udokumentuj ten efekt. Podłączaj zdarzenia w jednym miejscu. Przy ponownej inicjalizacji sprawdź, czy stare nasłuchiwanie zostało usunięte.

## Kolejność w skrypcie

Poniższy układ ujednolica warianty obecne w projekcie. Pomijaj puste sekcje. Przesuń deklarację wcześniej, jeśli wymaga tego zakres lokalny Luau. W małej poprawce zachowaj układ sąsiedniego kodu.

1. Dyrektywy Luau, potem opis odpowiedzialności, środowiska, sposobu uruchomienia i efektów importu.
2. `-- [[Settings]] --` przełączniki i opcje niezależne od importów.
3. `-- [[Services]] --` wywołania GetService i ewentualna kontrola kontekstu.
4. `-- [[Imports]] --` lokalne odnośniki do katalogów i require, od wspólnych do prywatnych. Po stronie klienta uwzględnij czas replikacji.
5. `-- [[Events]] --` referencje do zdarzeń i funkcji zdalnych. Połączenia zostaw na koniec.
6. `-- [[Types]] --` kontrakty lokalne i eksportowane. Typ zależny od konstruktora może trafić za konstruktor.
7. `-- [[Constants]] --` stałe, szablony i niezmienne definicje. `-- [[Runtime]] --` zmienny stan, pamięci podręczne, uchwyty i połączenia wraz z informacją, kto je czyści.
8. `-- [[Utility]] --` lokalne funkcje pomocnicze. Deklaruj je przed użyciem.
9. `-- [[Module]] --` tabela publiczna, metody i konstruktor. Gdy helper odwołuje się do tabeli, zadeklaruj ją przed nim. W runnerze zamiast tabeli zdefiniuj nazwane callbacki.
10. `-- [[Connections]] --` połączenia i start. ModuleScript kończy się zwróceniem eksportu.

## Dokumentacja jest obowiązkowa

Pisz w języku komentarzy projektu, domyślnie po angielsku. Po ewentualnych dyrektywach umieść docstring pliku. Może być wieloliniowy w takim samym bloku `--[[ ... ]]` jak dokumentacja funkcji. Dodaj blok `--[[ ... ]]` nad każdą funkcją, także prywatną, konstruktorem i callbackiem. Dla krótkiej funkcji wystarczy jedno konkretne zdanie. Typuj parametry i wyniki, w tym opcjonalność. Wyjaśnij jednostki, wartości graniczne, warunki odmowy, znaczenie nil, skutki uboczne i moment sprzątania tam, gdzie dotyczą funkcji.

Dokumentuj sekcje danych, pola typów, ustawienia, stałe, stan i nietrywialne decyzje. Przy zdarzeniu opisz kierunek, nadawcę, kolejność i znaczenie argumentów oraz odbiorcę. Zaktualizuj dokumentację razem z kodem, również przy zmianie samego zachowania. Jeśli callback wymaga dłuższego opisu, wydziel nazwaną funkcję.

## Nazwy i OOP

Używaj camelCase dla zmiennych, parametrów, pól, funkcji i metod. Dla serwisów i importowanych folderów zachowaj oryginalną nazwę i wielkość liter, np. `local ReplicatedStorage = game:GetService("ReplicatedStorage")`, `local UI = ReplicatedStorage:WaitForChild("UI")` i `local Dicts = ReplicatedStorage.Dicts`. Stałe zapisuj w UPPER_SNAKE_CASE, nazwy klas i modułów w PascalCase. Zachowuj pisownię API Roblox, istniejących kontraktów i kluczy zapisu. Stosuj dokładnie `:Destroy()` jako nazwę metody sprzątającej.

ModuleScript GameController definiuje `local GameController = {}` i kończy się `return GameController`. Nie używaj anonimowego eksportu ani nazw module, api czy M. Jeśli rejestrator wzbogaca tabelę w miejscu, zwróć tę samą nazwaną tabelę. Odstępstwo uzasadnij tylko rzeczywistym wymogiem kontraktu lub czytelności.

Dla klasy Square zdefiniuj `SquareMethods`, metatabelę z `__index = SquareMethods`, typ instancji Square oraz tabelę Square z konstruktorem `Square.new(...): Square`. Definiuj metody przez kropkę z jawnym typowanym self, np. `function SquareMethods.extend(self: Square, x: number, y: number): ()`. Wywołuj przez `square:extend(x, y)`. Każde new tworzy osobny stan. Zależności przekaż konstruktorowi.

Każdy obiekt posiadający połączenia musi udostępniać `:Destroy()`. Przechowuj połączenia na instancji. Rozłącz je, anuluj własne zadania, zwolnij własne zasoby i usuń referencje. Powtórne Destroy ma być bezpieczne. Właściciel wywołuje je również przy zastępowaniu obiektu. Nie niszcz współdzielonych zależności.

## Profile i replikacja

Najpierw rozpoznaj, gdzie projekt trzyma tabelę gracza, jak ją zapisuje i jak klient dostaje stan początkowy oraz zmiany. Zachowaj istniejące rozwiązanie i jego API. Uzupełnij tylko brakujący element. Nie wprowadzaj drugiego magazynu ani drugiego kanału synchronizacji dla tych samych pól.

Przy budowie od zera preferuj ProfileService i serwerowy moduł ProfileManager. Dopasuj schemat, metody i zakres replikacji do gry. Przechowuj stan sesji w tabeli na serwerze i zapewnij trwały zapis wymaganych pól. Klient pobiera potrzebny zestaw raz, potem otrzymuje grupy zmian konkretnych ścieżek. W wariancie Wroznego metody profilu kolejkują zmiany przez SyncManager.commitChange i wysyłają je przez synchronize. UI korzysta z lokalnego ReplicatedData.

Przy pracy z danymi gracza przeczytaj [kontrakt profilu i replikacji](references/profiles.md). Odczytuj stan z profilu, a zmiany wykonuj przez jego metody. Odróżnij zapis trwały, dane sesji i lokalny widok klienta. Klient używa ReplicatedData do odczytu i subskrypcji. Dla istniejącej operacji wystarczy znajomość publicznego API. Sięgaj do implementacji przy zmianie kontraktu lub diagnozie błędu.

Podczas migracji zachowaj istniejący kontrakt wywołań, format zapisu, klucze i kolejność zdarzeń. Sprawdź niezależność dwóch instancji oraz ponowne utworzenie po zwolnieniu jednej. Dla zakupu klient przekazuje identyfikatory. Serwer sprawdza typ, dostęp, profil, wymagania, limit, cenę i saldo. Użyj metody właściciela danych, aby zachować synchronizację i przeliczenia. Sprawdź także odrzucone żądanie i szybkie powtórzenie.

Przy pracy nad modułem, runnerem lub OOP przeczytaj [przykłady Luau](references/examples.md).

## Decyzja o UI

Sprawdź docelowy ekran i jego rodzica. Jeśli używają Sway lub użytkownik już go wybrał, zastosuj `wrozny-sway`, gdy jest dostępny. Jeżeli wybór jest otwarty i ekran jeszcze z niego nie korzysta, zapytaj raz **„Czy chcesz użyć Sway do tego UI?”**. Zaczekaj z wyborem architektury na odpowiedź. Uszanuj wcześniejszą odmowę. Sama obecność pakietu w grze nie przesądza o wyborze. Gdy skill jest niedostępny, oprzyj integrację na lokalnym źródle i przykładach Sway.

## Sprawdzenie zmiany

Dobierz test do zmienianego zachowania. Przejrzyj istniejące testy przed uruchomieniem, zwłaszcza gdy zapisują dane. Po próbie sprawdź wynik po stronie klienta i serwera oraz Output. Podaj zmienione ścieżki, obserwowany efekt, zakres testów i co pozostało niesprawdzone.
