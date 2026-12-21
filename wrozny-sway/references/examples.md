# Sway w praktyce

Skrócone adaptacje z Farting Legends. Zakładają lokalną wersję Sway oraz wskazane dzieci ModuleScript. Kod ilustruje kontrakty, bez odtwarzania całej gry.

## MenuUI z zagnieżdżonym Menu

Wzorzec z MenuUI. Dzieci skryptu to Frame o nazwie OpenButtonFrame z przyciskiem OpenButton oraz zarejestrowany komponent Menu. W oryginale przycisk ma też własne animacje przy zmianie stanu Menu.

```luau
--[[
    Creates the client entry button for the menu.
    Requiring this module registers the screen once.
]]
-- [[Services]] --
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
if RunService:IsServer() then
    error("Can't import with server context!", 2)
end

-- [[Imports]] --
local Sway = require(ReplicatedStorage:WaitForChild("Sway"))
local Menu = require(script:WaitForChild("Menu"))

-- [[Constants]] --
-- Keep the template intact across openings.
local TEMPLATE = script:WaitForChild("OpenButtonFrame") :: Frame

-- [[Runtime]] --
-- One persistent handle controls successive short-lived clones.
local uiHandle = Sway.createUIHandle(script)
local body: Frame? = nil
uiHandle:linkChild(Menu)

-- [[Utility]] --
--[[ Mounts the child in the owner's screen or requests its normal close. ]]
local function toggleMenu(): ()
    if Menu.isEnabled() then
        Menu.disable()
        return
    end
    Menu.setParent(uiHandle:getProperty("ScreenGui"))
    Menu.enable()
end

--[[ Starts button feedback only after the clone has been mounted. ]]
local function onOpened(): ()
    if body then
        uiHandle:animate(body:WaitForChild("OpenButton") :: ImageButton, "ExponentialButton")
    end
end

--[[ Holds the close sequence until the button has shrunk. ]]
local function onClosing(): ()
    local frame = body
    if not frame then return end
    local button = frame:WaitForChild("OpenButton") :: ImageButton
    local id = uiHandle:tween(button, nil, {Size = UDim2.new()})
    uiHandle:waitForAnimationById(id)
end

-- [[Module]] --
local MenuUI = {}

--[[ Builds a fresh entry button and returns its root to Sway. ]]
function MenuUI.enable(): Frame
    local frame = TEMPLATE:Clone()
    body = frame
    local button = frame:WaitForChild("OpenButton") :: ImageButton
    uiHandle:bindCallback(button.MouseButton1Click, toggleMenu)
    return frame
end

--[[ Destroys this opening's clone. Sway disconnects the button afterward. ]]
function MenuUI.disable(): ()
    if body then body:Destroy() end
    body = nil
end

-- [[Connections]] --
uiHandle:connectToEvent("AfterEnable", onOpened, true)
uiHandle:connectToEvent("BeforeDisable", onClosing, false)
Sway.register(MenuUI, uiHandle, false)
return MenuUI
```

## Ekran, który blokuje inne widoki

Rozszerzenie wzorca o sklep. W module sklepu umieść poniższe rejestracje przed Sway.register. To polityka przykładowego sklepu. W MenuUI samo linkChild nie nadaje blokady.

```luau
--[[ Keep the shop and linked panels visible under the shop's own lock. ]]
uiHandle:ignoreLock(script)

--[[ Close conflicting screens once the shop is mounted. ]]
local function acquireShopLock(): ()
    Sway.setGlobalLock(script, true)
end

--[[ Release only the shop's lock, even after a forced close. ]]
local function releaseShopLock(): ()
    Sway.setGlobalLock(script, false)
end

uiHandle:connectToEvent("AfterEnable", acquireShopLock, false)
uiHandle:connectToEvent("AfterDisable", releaseShopLock, false)
```

W MoneyUIRunner stały HUD subskrybuje OnUnlocked i wtedy wywołuje MoneyUI.enable(). Dla sklepu ponowne otwarcie zwykle powinno wynikać z działania gracza.

## PetsPanel i wariant ilościowy

W PetsPanel konstruktor otrzymuje kolejno kontener, szablon i trzy funkcje. Inicjalizator wiąże kliknięcie z UUID i zwraca sprzątanie. Aktualizator czyta świeże dane. Sorter oblicza kolejność. Poniżej fragment do wnętrza panelu z tymi zależnościami.

```luau
--[[ Bind one pet for the node lifetime, which can end before panel close. ]]
local function initPetNode(body: GuiObject, petUUID: string, data: {[string]: any}): InventoryFrame.NodeCleanup
    local button = body:WaitForChild("Select") :: GuiButton
    --[[ Select this copy even when another pet has the same species. ]]
    local function onSelect(): ()
        selectPet(petUUID)
    end
    local connection = button.Activated:Connect(onSelect)
    --[[ Release the per-node listener when the entry disappears. ]]
    return function(): ()
        connection:Disconnect()
        body:Destroy()
    end
end

--[[ Refresh the count without subscribing to the button again. ]]
local function updatePetNode(body: GuiObject, _id: string, data: {[string]: any}): ()
    local label = body:WaitForChild("Level") :: TextLabel
    label.Text = tostring(data.level)
end

--[[ Higher levels appear first. One node produces one numeric order. ]]
local function getPetNodeOrder(_id: string, data: {[string]: any}): number
    return -data.level
end

-- Inside enable, after the panel clone exists:
petsInventoryFrame = InventoryFrame.new(
    petsPanelFrame.ScrollingFrame, NODE_TEMPLATE,
    initPetNode, updatePetNode, getPetNodeOrder
)
if petsInventoryFrame then petsInventoryFrame:populate(pets) end

-- Inside disable, before destroying the panel:
if petsInventoryFrame then
    petsInventoryFrame:Destroy()
    petsInventoryFrame = nil
end
```

Select, Level, data.level i selectPet są przykładowymi nazwami dla już odczytanych danych. W PetsPanel najpierw użyj odpowiedniego dekodera PetsDict dla zapisanych rekordów. Bezpośrednie Connect ma tu jawne sprzątanie per komórka. Alternatywnie użyj grupy uchwytu z identyfikatorem komórki i odłącz ją w NodeCleanup.

Przykładowy adapter ilościowy dla osobnego widoku. Własny aktualizator odczytuje pole quantity. W badanej wersji populate pomija odświeżanie aktywnych komórek, więc użyj updateNode do zmiany ilości. Przy zerze przekaż pełną pozostałą mapę bez usuniętego klucza. NodeCleanup musi też zniszczyć klon i tolerować powtórne wywołanie. Sprawdź wielokrotne usuwanie i ponowne dodanie tego samego ID, bo w pętli usuwania nie widać kasowania wpisu nodeCleanupCallbacks.

```luau
-- One cell per item kind. The server owns the actual amounts.
local stacks = {Apple = {quantity = 3}, Pear = {quantity = 1}}
inventory:populate(stacks)
-- After the initial nodes have been created and a new snapshot arrives:
stacks.Apple = {quantity = 2}
inventory:updateNode("Apple", stacks.Apple)
-- The last pear was consumed. Keep the apple.
inventory:populate({Apple = stacks.Apple})
```
