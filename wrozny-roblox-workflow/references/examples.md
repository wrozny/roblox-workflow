# Przykłady Luau

Poniższe przykłady są adaptacjami wzorców ze skryptów `UpgradesDict`, `UpgradesHandler` oraz `MoneyUIRunner`. Wartości i zależności należy dopasować do bieżącego projektu. Kod i komentarze dokumentacyjne są po angielsku.

## ModuleScript – słownik ulepszeń

Sekcje odpowiadają zawartości modułu. Typy eksportowane są dostępne po stronie modułów korzystających z `require`. Brak świata lub kolejnego poziomu jest wyrażony przez typ opcjonalny.

```luau
--[[
    Shared upgrade definitions.
    Requiring this module performs no purchases.
]]
-- [[Types]] --
-- Costs start at index 1. Requirements map prerequisite IDs to minimum levels.
export type UpgradeData = {
	cost: {number},
	maxLevel: number,
	requirements: {[string]: number}?,
}

export type UpgradeDict = {[string]: {[string]: UpgradeData}}

-- [[Constants]] --
-- World ID -> upgrade ID -> read-only definition.
local upgradeDict: UpgradeDict = {
	ExampleWorld = {
		SAMPLE_UPGRADE = {
			cost = {100, 200},
			maxLevel = 2,
		},
	},
}

-- [[Module]] --
local UpgradesDict = {}

--[[
	Returns the upgrades configured for the given world.
]]
function UpgradesDict.getWorldUpgrades(world: string): {[string]: UpgradeData}?
	return upgradeDict[world]
end

--[[
	Returns the cost of the next level, if one is configured.
]]
function UpgradesDict.getNextUpgradeCost(upgradeData: UpgradeData, currentLevel: number): number?
	return upgradeData.cost[currentLevel + 1]
end

return UpgradesDict
```

Tabela przedstawia umowne wartości demonstracyjne. W rzeczywistym projekcie słownik może delegować obliczenia ceny do istniejącego modułu, tak jak źródłowy `UpgradesDict` korzysta z `CostCalculations`.

## Script – obsługa żądania zakupu na serwerze

Przykład zakłada alias `@ServerModules` w `ServerScriptService/.config`. Argumenty RemoteEvent pochodzą od klienta, więc typy trzeba sprawdzić w czasie wykonania. Profil i koszt mogą nie istnieć. Serwer odczytuje własny stan gracza, sprawdza wymagania, maksymalny poziom i saldo oraz wywołuje istniejącą metodę aktualizacji profilu.

```luau
--[[
    Handles upgrade purchases on the server.
    Assumes all listed worlds are available to every player.
]]
-- [[Services]] --
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- [[Imports]] --
local Dicts = ReplicatedStorage.Dicts
local UpgradesDict = require(Dicts.UpgradesDict)

local ProfileManager = require("@ServerModules/ProfileManager")

-- [[Events]] --
-- Client sends world and upgrade ID. Roblox supplies the player to the server.
local requestUpgradeEvent = ReplicatedStorage.Events.Purchases.RequestUpgrade

-- [[Functions]] --
--[[
	Validates an upgrade request and purchases the next level when eligible.
]]
local function onUpgradeRequest(player: Player, world: unknown, upgradeId: unknown): ()
	if typeof(world) ~= "string" or typeof(upgradeId) ~= "string" then
		return
	end

	local worldUpgrades: {[string]: UpgradesDict.UpgradeData}? = UpgradesDict.getWorldUpgrades(world)
	if not worldUpgrades then
		return
	end

	local requestedUpgrade: UpgradesDict.UpgradeData? = worldUpgrades[upgradeId]
	if not requestedUpgrade then
		return
	end

	local profile = ProfileManager.getProfile(player)
	if not profile then
		return
	end

	local playerUpgrades = profile.Data.Upgrades[world] or {}
	for requiredUpgradeId, requiredLevel in requestedUpgrade.requirements or {} do
		if (playerUpgrades[requiredUpgradeId] or 0) < requiredLevel then
			return
		end
	end

	local currentLevel = playerUpgrades[upgradeId] or 0
	if currentLevel >= requestedUpgrade.maxLevel then
		return
	end

	local cost = UpgradesDict.getNextUpgradeCost(requestedUpgrade, currentLevel)
	if not cost or cost ~= cost or cost == math.huge or cost < 0 or profile.Data.Money < cost then
		return
	end

	profile.Data.Upgrades[world] = playerUpgrades
	profile.Methods:addUpgradeLevel(world, upgradeId, cost)
end

-- [[Connections]] --
requestUpgradeEvent.OnServerEvent:Connect(onUpgradeRequest)
```

Ten fragment zakłada, że metoda `addUpgradeLevel` spójnie aktualizuje poziom i saldo oraz replikuje wynik. Przed zastosowaniem sprawdź jej rzeczywistą implementację i ewentualne yieldy. Walidacja i zakup muszą tworzyć jedną operację logiczną. Jeżeli operacja może się przeplatać z innymi zakupami, wykorzystaj istniejący mechanizm blokady lub transakcji profilu. Ogranicz częstotliwość żądań po stronie serwera zgodnie z mechanizmem używanym w grze, szczególnie gdy pobranie profilu może czekać na załadowanie.

## LocalScript uruchamiający HUD

Wzorzec z MoneyUIRunner skrócony do uruchomienia. W badanej wersji MoneyUI samo obserwuje saldo, dlatego w nowym runnerze pomijamy powtórną subskrypcję. [Przykład obserwacji w module](profiles.md) pokazuje pełny cykl.

```luau
--[[
    Starts the client HUD.
    Restores it after the last lock clears.
]]
-- [[Services]] --
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- [[Imports]] --
local UI = ReplicatedStorage:WaitForChild("UI")
local MoneyUI = require(UI:WaitForChild("MoneyUI"))

-- [[Connections]] --
MoneyUI.getUIHandle():connectToEvent("OnUnlocked", MoneyUI.enable, false)
MoneyUI.enable()
```

## Klasa Square z własnym połączeniem

Przykład stylu Wroznego. Opcjonalny sygnał BindableEvent dostarcza przyrosty wymiarów. Nadawca jest współdzielony, a obiekt posiada tylko swoje połączenie.

```luau
--[[
    Holds independent dimensions for each square.
    Optionally listens for resize requests.
]]
-- [[Types]] --
-- Dimensions are in studs. The subscription belongs to this instance.
type SquareState = {
    x: number,
    y: number,
    resizeConnection: RBXScriptConnection?,
}

-- [[Module]] --
local SquareMethods = {}
local squareMeta = {__index = SquareMethods}
export type Square = typeof(setmetatable({} :: SquareState, squareMeta))

--[[ Returns the area in square studs. ]]
function SquareMethods.field(self: Square): number
    return self.x * self.y
end

--[[ Adds signed offsets in studs to the two axes. ]]
function SquareMethods.extend(self: Square, x: number, y: number): ()
    self.x += x
    self.y += y
end

--[[ Stops observing the shared event. Safe to call more than once. ]]
function SquareMethods.Destroy(self: Square): ()
    if self.resizeConnection then
        self.resizeConnection:Disconnect()
        self.resizeConnection = nil
    end
end

local Square = {}

--[[ Creates independent dimensions and optionally binds a shared resize event. ]]
function Square.new(x: number, y: number, resizeEvent: BindableEvent?): Square
    local self: Square = setmetatable({x = x, y = y, resizeConnection = nil} :: SquareState, squareMeta)
    if resizeEvent then
        --[[ Applies one resize request to this instance only. ]]
        local function onResize(dx: number, dy: number): ()
            self:extend(dx, dy)
        end
        self.resizeConnection = resizeEvent.Event:Connect(onResize)
    end
    return self
end

return Square
```

Po umieszczeniu Square w ReplicatedStorage/Modules zaimportuj klasę przez `local Square = require("@ReplicatedModules/Square")` w zakresie z tym aliasem. Sprawdź dwie instancje podłączone do tego samego zdarzenia. Po dwukrotnym `first:Destroy()` kolejna zmiana powinna wpłynąć wyłącznie na drugą instancję. Na końcu właściciel wywołuje `second:Destroy()` i zwalnia własne zdarzenie.