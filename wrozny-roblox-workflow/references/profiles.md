# ProfileService, ProfileManager i ReplicatedData

Przy pracy nad danymi najpierw sprawdź nazwy w lokalnym ProfileManager, ProfileMethods i jednym odbiorcy. Poniższe sygnatury i czasy opisują odczytaną wersję Farting Legends. W innym projekcie zachowaj jego kontrakt.

## Jak dobrać rozwiązanie

Zacznij od istniejącego zapisu i replikacji. Jeśli projekt używa innych bibliotek, odszukaj ich odpowiedniki poniższych operacji i rozwijaj je w miejscu. Przy braku replikacji dołóż mechanizm odczytu i zmian do obecnego źródła danych. Każdy ProfileManager może mieć inny kontrakt. Zachowaj jednego właściciela aktywnej tabeli na gracza i jeden mechanizm trwałego zapisu.

## Pierwsze dane i późniejsze zmiany w Farting Legends

1. LocalScript `StarterPlayer/StarterPlayerScripts/ReplicatedDataReceiver` działa u gracza w PlayerScripts. Po załadowaniu gry uruchamia fetchData osobno dla Profile, TempData i SharedPetsData.
2. Moduł `ReplicatedStorage/ReplicatedData` wysyła klucz przez RequestData. Serwerowy `ServerScriptService/Modules/SyncManager/SyncManagerInit` wybiera moduł z folderu `SyncManager/Fetchers` po nazwie klucza i wywołuje jego `fetch(player)`. Profile zwraca Data gracza, TempData zwraca TempData. Klient zachowuje wynik lokalnie.
3. Późniejsze operacje przechodzą przez `ProfileManager/ProfileMethods`. Ten moduł importuje sąsiedni `ServerScriptService/Modules/SyncManager`. Wywołujący korzysta np. z `profile.Methods:awardMoney(10)`. Metoda modyfikuje saldo, kolejkuje zmiany licznika i Money, a następnie wysyła je do właściwego gracza.
4. Analogia do Git pomaga zapamiętać rozdział odpowiedzialności. `commitChange` dodaje ścieżkę i wartość do kolejki, `synchronize` pełni rolę push. Klient odbiera paczki przez SyncKeys i powiadamia obserwatorów. Kolejka nie jest historią wersji ani trwałym zapisem.
5. Przy dodawaniu pola do istniejącego zestawu sprawdź, czy fetcher już je zwraca. Dopisz aktualizację ścieżki w metodzie i subskrypcję w widoku. Osobny fetcher jest potrzebny dla nowego zestawu. Nadaj mu nazwę klucza, zdefiniuj dozwolony zakres danych dla odbiorcy i wybierz pobranie przy starcie albo dopiero przy pierwszym użyciu.
6. Dbaj o transfer. Otwieranie okna odczytuje lokalne dane. Pełne pobranie zostaw na inicjalizację lub odzyskanie brakującego stanu. Po zakupie wysyłaj zmienione pola właścicielowi. Przy testach sprawdź, że ponowne otwarcie okna nie pobiera całego profilu i że drugi gracz nie otrzymuje prywatnych zmian.

## Co i gdzie przechowywać

| Rodzaj | Właściciel | Przykład |
| --- | --- | --- |
| Stan pomiędzy sesjami | ProfileService na serwerze, tabela profile.Data | Money, Upgrades, Pets, EquippedPets, ActiveQuests, CustomSettings |
| Stan pochodny na obecną sesję | profile.TempData, inicjalizowane przez profile.Methods:initTempData() | limity petów, mnożniki, bonusy |
| Definicje wspólne | Dicts | ceny, wymagania, bazowe cechy |
| Widok klienta | ReplicatedData, klucze Profile, TempData i SharedPetsData | HUD, stan przycisku, lista petów |

W nowym projekcie utwórz serwerowy ProfileManager nad ProfileService. W nim trzymaj schemat domyślny, ładowanie, rejestr aktywnych profili, obsługę utraty sesji i zwalnianie przy wyjściu oraz zamknięciu serwera. Po załadowaniu uzgodnij dane z szablonem przez Reconcile, podłącz obiekt metod do konkretnego gracza i profilu, oblicz dane sesji i dopiero wtedy udostępnij gotowy profil. Przy zwolnieniu usuń go z rejestru i posprzątaj połączenia. Runner korzysta z getProfile. Nie otwiera drugiej sesji dla tego samego gracza.

Gdy dodajesz trwałe pole, zmień typ i szablon, opisz domyślną wartość oraz zachowanie starego zapisu. Zmiana nazwy lub formatu wymaga jawnego przeniesienia wartości. Zachowaj istniejące klucze magazynu i gracza. Nie zapisuj funkcji, połączeń ani obiektów Instance w danych trwałych. Dane pochodne przelicz przy wczytaniu i przy każdej zmianie źródła.

## Serwer używa metod profilu

W nowej warstwie aplikacji można wystawić `profile.methods:addMoney(10)` oraz `profile.data.Money`, gdzie data wskazuje na tabelę Data z ProfileService. Nie utrzymuj drugiej niezależnej kopii. W Farting Legends istniejące nazwy to **Methods, awardMoney i Data**. Zachowaj wielkość liter zastanego API.

| Wywołanie w grze | Zachowanie |
| --- | --- |
| `ProfileManager.getProfile(player)` | Zwraca Profile? i może czekać do 15 s. W aktualnej wersji po przekroczeniu czasu próbuje rozłączyć gracza. Obsłuż nil. Po dłuższej przerwie sprawdź, czy sesja jest nadal aktywna. |
| `profile.Methods:awardMoney(delta, synchronize?)` | Dodaje różnicę. Dodatnia nagroda aktualizuje licznik zarobków. Aktualizuje też leaderstats i ranking. Ujemna kwota odejmuje środki, więc wcześniej sprawdź saldo. |
| `profile.Methods:setMoney(amount, synchronize?)` | Ustawia saldo docelowe. Dodatni przyrost wlicza do zarobków. |
| `profile.Methods:getUpgradeLevel(world, upgradeId)` | Odczytuje poziom ulepszenia. |
| `profile.Methods:addUpgradeLevel(world, upgradeId, cost)` | Po walidacji przez handler zwiększa poziom, przelicza limity i odejmuje cenę. Nie pobieraj ceny drugi raz. |
| `profile.Methods:changeTrackerBy(id, delta, synchronize?)` | Zmienia licznik. Przy grupowaniu zmian sprawdź, kto wysyła końcową synchronizację. |

Przykład w serwerowym module nagród po zaimportowaniu ProfileManager. Wywołuj raz po potwierdzeniu nagrody przez serwer. Samo wejście gracza nie jest podstawą do ponownego naliczenia.

```luau
--[[ Credits one verified reward. Returns the new balance or nil if the session ended. ]]
local function grantRoundReward(player: Player): number?
    local profile = ProfileManager.getProfile(player)
    if not profile or not profile:IsActive() then
        return nil
    end

    profile.Methods:awardMoney(10)
    return profile.Data.Money
end
```

Przy nowej operacji domenowej dodaj metodę do obiektu metod profilu. W jednym miejscu aktualizuj trwałą wartość, wynikające z niej bonusy, liczniki i dane przeznaczone dla klienta. Handler weryfikuje żądanie, uprawnienia, saldo i możliwość ponownego wykonania. Nie przyjmuj od klienta kwoty nagrody ani ceny.

## Kiedy synchronizować

Metody pieniężne domyślnie wysyłają zmiany. Przy kilku operacjach z obsługą flagi możesz przekazać false i zakończyć grupę jednym `SyncManager.synchronize(player)`. Dopilnuj wysłania również na ścieżkach wcześniejszego wyjścia po zmianie. Samo grupowanie nie gwarantuje transakcji.

Wewnątrz nowej metody po zmianie stanu użyj np. `SyncManager.commitChange(player, "Profile", "Money", profile.Data.Money)`. commitChange kolejkuje zmianę, synchronize ją wysyła. Żadne z tych wywołań nie zastępuje zapisu ProfileService. Zwykły odbiorca istniejącego awardMoney nie musi powtarzać tych kroków. Przy zagnieżdżonych danych sprawdź format ścieżki w danej wersji. W grze istnieją wywołania z tabelą segmentów mimo adnotacji string w commitChange.

## Klient odczytuje i obserwuje

| API | Kiedy użyć |
| --- | --- |
| `ReplicatedData.getData("Profile", timeout?)` | Odczyt lokalnej tabeli. Domyślne oczekiwanie 3 s. Po upływie czasu może zwrócić pustą tabelę. Sprawdzaj konkretne pole. |
| `ReplicatedData.fetchData("Profile")` | Pobranie ze źródła na serwerze. W grze start obsługuje ReplicatedDataReceiver. Ponowienie dla tego samego klucza przed upływem 5 s korzysta z lokalnych danych. |
| `ReplicatedData.getKeysChangedEvent("Profile", "Money"):Connect(callback)` | Jedno pole. Callback otrzymuje path jako tablicę segmentów oraz nową wartość. |
| `ReplicatedData.KeysChanged:Connect(callback)` | Wiele pól. Callback otrzymuje dataKey, path, value. Filtruj klucz i całą ścieżkę. |

Przykład dla widoku Sway. Zakłada lokalne importy ReplicatedData, uchwyt uiHandle i funkcję renderMoney. Umieść ten fragment przed rejestracją modułu.

```luau
-- Owned by the current opening only.
local moneyConnection: {Disconnect: (any) -> ()}? = nil

--[[ Renders the delivered amount even if the cached table still holds the old value. ]]
local function onMoneyChanged(_path: {string}, value: unknown): ()
    if typeof(value) == "number" then
        renderMoney(value)
    end
end

--[[ Observes this opening only. Reads the latest balance once the view is mounted. ]]
local function observeMoney(): ()
    local changed = ReplicatedData.getKeysChangedEvent("Profile", "Money")
    moneyConnection = changed:Connect(onMoneyChanged)
    local data = ReplicatedData.getData("Profile", 0)
    if typeof(data.Money) == "number" then
        renderMoney(data.Money)
    end
end

--[[ Releases the subscription before the current view is destroyed. ]]
local function stopObservingMoney(): ()
    if moneyConnection then
        moneyConnection:Disconnect()
        moneyConnection = nil
    end
end

uiHandle:connectToEvent("AfterEnable", observeMoney, false)
uiHandle:connectToEvent("BeforeDisable", stopObservingMoney, false)
```

**Warunek przykładu** — uruchom obserwację po inicjalnym pobraniu profilu. Gdy widok może pojawić się wcześniej, zaczekaj na gotowość danych w kontrolerze i sprawdź aktualność widoku przed renderowaniem. Pierwsze fetchData może podmienić całą tabelę bez emisji zmiany każdego pola. W callbacku użyj przekazanej wartości, bo sygnał jest emitowany przed przypisaniem do lokalnej tabeli. Przy zwykłym Connect zachowaj połączenie i rozłącz je w disable lub Destroy. Wybierz jeden nasłuch dla tej samej aktualizacji.

Przy weryfikacji sprawdź nowy i stary profil, odrzuconą operację, jedno naliczenie po stronie serwera, odświeżenie UI po ponownym otwarciu oraz stan po ponownym wejściu. Test zapisu wykonuj na danych testowych.
