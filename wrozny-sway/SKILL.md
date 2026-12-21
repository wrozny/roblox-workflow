---
name: wrozny-sway
description: Twórz i naprawiaj klienckie UI Roblox korzystające z frameworka Sway Wroznego. Stosuj do UIHandle, animacji, blokad, zagnieżdżonych paneli i InventoryFrame, gdy dany interfejs używa Sway lub użytkownik go wybrał.
---

# Sway

Jeśli docelowe UI jeszcze nie korzysta ze Sway i nie ustalono wyboru, zapytaj „Czy chcesz użyć Sway do tego UI?”. Uwzględnij wcześniejszą odpowiedź. Przed implementacją sprawdź wersję pakietu, jego Annotations, Changelogs, Examples oraz najbliższy ekran. Poniższe nazwy odpowiadają wersji z wpisem 0.2.5 w Changelogs. [Przykłady z MenuUI i PetsPanel](references/examples.md) pokazują użycie.

## Moduł i wstrzykiwanie zależności

1. Po stronie klienta zaimportuj Sway. Utwórz raz na moduł `local uiHandle = Sway.createUIHandle(script)`. Zachowaj osobno szablon i opcjonalną referencję do bieżącego klonu.
2. Zdefiniuj udokumentowane `Panel.enable(...)` i `Panel.disable()`. Pierwsza funkcja tworzy nowy klon, wiąże jego elementy i zwraca główny GuiObject. Druga zwalnia zasoby widoku, niszczy klon i zeruje referencje. Sprawdź wymagane zależności przed otwarciem, aby enable nie zwróciło nil.
3. Podepnij zdarzenia cyklu życia raz przed rejestracją. Wywołaj `Sway.register(Panel, uiHandle, false)` i zakończ moduł przez `return Panel` dla samodzielnego ekranu z własnym ScreenGui. Dla komponentu użyj `true` i zapewnij kontener przez `Child.setParent(container)`.
4. Rejestracja opakowuje funkcje na przekazanej tabeli i dodaje m.in. `isEnabled()`, `getUIHandle()`, `setParent()`, `lock()` oraz `unlock()`. Nie zapisuj starych funkcji do późniejszego wywołania. Nie modyfikuj pól SWAY_*.

Uchwyt trwa przez kolejne otwarcia. Jedna rejestracja kontroluje jeden aktywny widok. Zewnętrzne `Panel.enable()` uruchamia pracę asynchronicznie i nie daje wywołującemu klonu. `isEnabled()` nie gwarantuje zakończenia animacji. Do pracy z gotowym elementem użyj AfterEnable. SwayLoaded następuje w trakcie rejestracji.

## Połączenia i animacje

- W enable podłącz sygnał Roblox przez `uiHandle:bindCallback(signal, callback)`. Dla własnego sygnału w sprawdzonej wersji zachowaj wynik Connect i wywołaj Disconnect w disable lub BeforeDisable. Warunek w `bindCallbackCustomEvent` odrzuca poprawne sygnały z Connect. Po poprawce sprawdź także automatyczne sprzątanie własnych połączeń. Dla wymienianej sekcji użyj `bindCallbackToGroup(groupId, signal, callback)` i `disconnectGroup(groupId)` przed jej odbudową.
- Zdarzenia cyklu życia rejestruj przez `connectToEvent(name, callback, useCoroutine)`. Zachowaj identyfikator tymczasowej subskrypcji do `disconnectFromEvent(id)`. Nie dopisuj stałych callbacków przy każdym otwarciu.
- Animator przycisku podepnij w enable lub AfterEnable przez `uiHandle:animate(button, "ExponentialButton")`. Gdy potrzebujesz animacji właściwości, użyj `tween`. Pierwszy wynik to identyfikator dla `waitForAnimationById`.
- Przy zamykaniu Sway zeruje bieżące body, odpala BeforeDisable, wywołuje disableLinked, własne disable, cleanConnections i AfterDisable. Trzymaj lokalną referencję do animowanego elementu. Dla animacji wyjścia ustaw trzeci argument connectToEvent na false i poczekaj na tween wewnątrz callbacku. Wariant true uruchamia callback osobno.
- Sprzątaj też zasoby poza uchwytem, w tym zadania i obiekty InventoryFrame. Spóźniony callback powinien rozpoznać, czy nadal dotyczy tego samego klonu.

## Blokady i hierarchia

`Panel.lock(source)` i `Panel.unlock(source)` dotyczą wybranego modułu. `Sway.setGlobalLock(source, true)` blokuje otwarcie i wywołuje disable zarejestrowanych widoków poza wyjątkami. Źródłem jest stały string, LocalScript albo ModuleScript. Użyj dokładnie tego samego źródła przy zwalnianiu przez false.

Właściciel globalnej blokady również jest sprawdzany. Jeżeli ma pozostać otwarty, wcześniej wykonaj `uiHandle:ignoreLock(script)` i użyj script jako źródła. Nie dodawaj szerokich wyjątków. Zwolnij blokadę także przy zamknięciu wymuszonym przez inny ekran. Blokady są kluczowane źródłem, więc dwa niezależne powody wymagają dwóch kluczy. OnUnlocked oznacza ustąpienie ostatniej przeszkody. Ponowne otwarcie zależy od logiki ekranu.

Połącz zarejestrowane dziecko przez `uiHandle:linkChild(Child)`. Utwórz drzewo bez cykli. Dziecko dziedziczy ignorowane blokady i dostaje żądanie zamknięcia wraz z rodzicem. Osobno ustaw fizyczny kontener. Sprawdź, czy rodzic nie niszczy go przed końcem asynchronicznej animacji dziecka.

## Ekwipunek

Znajdź ModuleScript CustomComponents/InventoryFrame pod instancją pakietu Sway. Przekaż `InventoryFrame.new(scrollingFrame, template, initNode, updateNode, sortNode)` i obsłuż nil. W aktualnej wersji trzy argumenty funkcyjne mają następujące role.

| Funkcja | Kontrakt |
| --- | --- |
| initNode(body, id, data) | Tworzy obsługę klonu, wiąże kliknięcia i **zwraca funkcję cleanup()**. W niej odłącz połączenia i zniszcz niepotrzebny klon. |
| updateNode(body, id, data) | Wypełnia komórkę po utworzeniu i odświeża istniejącą, np. po zmianie liczby sztuk. Nie podpina kolejnych kliknięć. |
| sortNode(id, data) | Zwraca liczbę dla LayoutOrder jednego elementu. Mniejsza wartość trafia wcześniej. Pominięcie sortera daje 0. |

Sprzątanie jest wynikiem inicjalizatora. Sorter nie otrzymuje pary elementów. Jeżeli kolejność wynika z porównania par, posortuj listę danych wcześniej i zwracaj rangę według ID.

- Dla unikalnych egzemplarzy kluczem jest UUID. Dwa identyczne pety mogą mieć różne wyposażenie i poziom.
- Dla stosów użyj stabilnego identyfikatora rodzaju i rekordu z ilością. Dostosuj dane do lokalnego schematu. W sprawdzonym API oba warianty można obsłużyć przez mapę węzłów. Nie zakładaj osobnego przełącznika quantity.

Wywołuj populate dla pełnego zestawu. W sprawdzonej wersji zapisuje ono dane sortowania, lecz pomija odświeżanie istniejących komórek. updateNode odświeża widok bez podmiany rekordu sortowania. Gdy wymieniasz rekord i zmienia się kolejność, zaktualizuj pełny zestaw, po zakończeniu populate odśwież istniejący wpis przez updateNode i wywołaj sortNode lub sortNodes. Przy zamknięciu wywołaj Destroy i wyzeruj referencję.

## Próba w Studio

Otwórz, zamknij i otwórz ponownie. Jedno kliknięcie ma wykonać jedną akcję. Zamknij w trakcie animacji. Sprawdź dwa równoczesne locki, wyjątek i zamknięcie rodzica z otwartym dzieckiem. Dla inventory sprawdź dwa egzemplarze tego samego typu, zmianę liczby bez duplikatu, usunięcie ostatniej sztuki i ponowne otwarcie.
