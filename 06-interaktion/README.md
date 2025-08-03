# 🎮 Kapitel 6: Användarinteraktion

Nu lär vi oss hur spelarna kan styra och påverka dina spel! Detta är vad som gör spel roliga - när spelarna kan interagera med världen du har skapat.

## 🖱️ Olika sätt att interagera

Spelare kan interagera på många sätt:
- **Klicka** på objekt med musen
- **Röra vid** objekt genom att gå in i dem
- **Trycka på tangenter** på tangentbordet
- **Använda GUI** (grafiska knappar och menyer)

## 🎯 Click Detection (klick-upptäckt)

Vi har redan sett detta, men låt oss fördjupa oss:

```lua
-- Skapa en interaktiv knapp
local knapp = Instance.new("Part")
knapp.Size = Vector3.new(4, 2, 1)
knapp.Position = Vector3.new(0, 5, 0)
knapp.Color = Color3.new(0, 1, 0)  -- Grön
knapp.Parent = workspace

-- Lägg till ClickDetector
local clickDetector = Instance.new("ClickDetector")
clickDetector.MaxActivationDistance = 50  -- Hur nära spelaren måste vara
clickDetector.Parent = knapp

-- Funktion som körs vid klick
local function närKlickad(spelare)
    print(spelare.Name .. " klickade på knappen!")
    
    -- Ändra färg tillfälligt
    knapp.Color = Color3.new(1, 0, 0)  -- Röd
    wait(0.5)
    knapp.Color = Color3.new(0, 1, 0)  -- Tillbaka till grön
end

-- Koppla funktionen (observera att vi får spelarobjektet)
clickDetector.MouseClick:Connect(närKlickad)
```

## 🚶 Touch Detection (beröring)

När spelare går in i eller rör vid objekt:

```lua
-- Skapa en trigger-zon
local triggerZon = Instance.new("Part")
triggerZon.Size = Vector3.new(8, 8, 8)
triggerZon.Position = Vector3.new(10, 4, 0)
triggerZon.Transparency = 0.5  -- Halvgenomskinlig
triggerZon.Color = Color3.new(1, 1, 0)  -- Gul
triggerZon.CanCollide = false  -- Spelare kan gå igenom
triggerZon.Parent = workspace

-- Funktion när något rör vid zonen
local function närBerörd(hit)
    -- Kolla om det är en spelare
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if humanoid then
        local spelare = hit.Parent
        print(spelare.Name .. " gick in i trigger-zonen!")
        
        -- Skapa en effekt
        local message = Instance.new("Message")
        message.Text = "Välkommen " .. spelare.Name .. "! ✨"
        message.Parent = workspace
        wait(3)
        message:Destroy()
    end
end

triggerZon.Touched:Connect(närBerörd)
```

## ⌨️ Tangentbord-input

För att läsa tangentbordstryckningar behöver vi använda UserInputService:

```lua
-- Detta script måste vara i StarterPlayerScripts (LocalScript)
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local spelare = Players.LocalPlayer

-- Funktion när tangent trycks ner
local function tangentNer(input, gameProcessed)
    if gameProcessed then return end  -- Ignorera om Roblox redan hanterar input
    
    if input.KeyCode == Enum.KeyCode.E then
        print("Du tryckte på E!")
        -- Här kan du lägga till vad som ska hända
        
    elseif input.KeyCode == Enum.KeyCode.Space then
        print("Du tryckte på mellanslag!")
        
    elseif input.KeyCode == Enum.KeyCode.Q then
        print("Du tryckte på Q!")
    end
end

UserInputService.InputBegan:Connect(tangentNer)
```

## 🎨 GUI (Grafiskt användargränssnitt)

Skapa knappar och menyer som visas på skärmen:

```lua
-- Detta script skapar en GUI för spelaren
local Players = game:GetService("Players")
local spelare = Players.LocalPlayer
local playerGui = spelare:WaitForChild("PlayerGui")

-- Skapa huvudramen
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MittSpelGUI"
screenGui.Parent = playerGui

-- Skapa en knapp
local knapp = Instance.new("TextButton")
knapp.Size = UDim2.new(0, 200, 0, 50)  -- Bredd: 200px, Höjd: 50px
knapp.Position = UDim2.new(0, 10, 0, 10)  -- X: 10px, Y: 10px från toppen
knapp.Text = "Klicka mig! 🎯"
knapp.BackgroundColor3 = Color3.new(0, 0.7, 1)  -- Blå bakgrund
knapp.TextColor3 = Color3.new(1, 1, 1)  -- Vit text
knapp.TextScaled = true  -- Anpassa textstorlek
knapp.Parent = screenGui

-- Funktion när GUI-knappen klickas
local function guiKnappKlickad()
    print("GUI-knappen klickades!")
    knapp.Text = "Tack! 😊"
    knapp.BackgroundColor3 = Color3.new(0, 1, 0)  -- Grön
    
    wait(2)
    
    knapp.Text = "Klicka mig! 🎯"
    knapp.BackgroundColor3 = Color3.new(0, 0.7, 1)  -- Tillbaka till blå
end

knapp.MouseButton1Click:Connect(guiKnappKlickad)
```

## 🎮 Praktisk övning: Interaktiv skattkista

Låt oss skapa en skattkista som öppnas när spelaren klickar:

```lua
-- Skapa skattkistan
local skattkista = Instance.new("Part")
skattkista.Size = Vector3.new(4, 2, 3)
skattkista.Position = Vector3.new(0, 1, 0)
skattkista.Color = Color3.new(0.6, 0.3, 0)  -- Brun
skattkista.Parent = workspace

-- Skapa locket
local lock = Instance.new("Part")
lock.Size = Vector3.new(4, 0.2, 3)
lock.Position = Vector3.new(0, 2.1, 0)
lock.Color = Color3.new(0.4, 0.2, 0)  -- Mörkare brun
lock.Parent = workspace

-- Lägg till ClickDetector
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = skattkista

-- Variabel för att hålla koll på om kistan är öppen
local kistaÄrÖppen = false

-- Funktion för att öppna/stänga kistan
local function växlaKista(spelare)
    if not kistaÄrÖppen then
        -- Öppna kistan
        print(spelare.Name .. " öppnade skattkistan! 💰")
        
        -- Animera locket
        for i = 1, 10 do
            lock.CFrame = lock.CFrame * CFrame.Angles(math.rad(-9), 0, 0)
            wait(0.05)
        end
        
        -- Skapa skatt
        local skatt = Instance.new("Part")
        skatt.Size = Vector3.new(1, 1, 1)
        skatt.Position = Vector3.new(0, 3, 0)
        skatt.Color = Color3.new(1, 1, 0)  -- Gul (guld)
        skatt.Shape = Enum.PartType.Ball
        skatt.Parent = workspace
        
        -- Meddelande
        local message = Instance.new("Message")
        message.Text = spelare.Name .. " hittade en guldklump! ✨"
        message.Parent = workspace
        wait(3)
        message:Destroy()
        
        kistaÄrÖppen = true
        
    else
        -- Stäng kistan
        print(spelare.Name .. " stängde skattkistan")
        
        -- Animera locket tillbaka
        for i = 1, 10 do
            lock.CFrame = lock.CFrame * CFrame.Angles(math.rad(9), 0, 0)
            wait(0.05)
        end
        
        -- Ta bort skatten
        local skatt = workspace:FindFirstChild("Part")
        if skatt and skatt.Color == Color3.new(1, 1, 0) then
            skatt:Destroy()
        end
        
        kistaÄrÖppen = false
    end
end

clickDetector.MouseClick:Connect(växlaKista)
```

## 🚪 Interaktiva dörrar

Skapa dörrar som öppnas och stängs:

```lua
-- Skapa dörren
local dörr = Instance.new("Part")
dörr.Size = Vector3.new(1, 8, 4)
dörr.Position = Vector3.new(0, 4, 0)
dörr.Color = Color3.new(0.4, 0.2, 0)  -- Brun
dörr.Anchored = true
dörr.Parent = workspace

-- Skapa dörrkarmen
local karm = Instance.new("Part")
karm.Size = Vector3.new(1.2, 8.5, 4.5)
karm.Position = Vector3.new(0, 4.25, 0)
karm.Color = Color3.new(0.3, 0.3, 0.3)  -- Grå
karm.Transparency = 0.5
karm.CanCollide = false
karm.Anchored = true
karm.Parent = workspace

-- ClickDetector för dörren
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = dörr

-- Dörrstatus
local dörrÄrÖppen = false

-- Funktion för att öppna/stänga dörr
local function växlaDörr(spelare)
    if not dörrÄrÖppen then
        -- Öppna dörren
        print("Öppnar dörren för " .. spelare.Name)
        
        -- Animera dörren
        for i = 1, 20 do
            dörr.CFrame = dörr.CFrame * CFrame.Angles(0, math.rad(4.5), 0)
            wait(0.02)
        end
        
        dörrÄrÖppen = true
        
        -- Stäng automatiskt efter 5 sekunder
        wait(5)
        if dörrÄrÖppen then
            växlaDörr(spelare)  -- Stäng dörren
        end
        
    else
        -- Stäng dörren
        print("Stänger dörren")
        
        -- Animera dörren tillbaka
        for i = 1, 20 do
            dörr.CFrame = dörr.CFrame * CFrame.Angles(0, math.rad(-4.5), 0)
            wait(0.02)
        end
        
        dörrÄrÖppen = false
    end
end

clickDetector.MouseClick:Connect(växlaDörr)
```

## 🎯 Avancerad övning: Interaktiv kontrollpanel

Skapa en kontrollpanel med flera knappar:

```lua
-- Skapa kontrollpanelen
local panel = Instance.new("Part")
panel.Size = Vector3.new(8, 6, 1)
panel.Position = Vector3.new(0, 8, -10)
panel.Color = Color3.new(0.2, 0.2, 0.2)  -- Mörkgrå
panel.Anchored = true
panel.Parent = workspace

-- Funktion för att skapa knappar
local function skapaKnapp(position, färg, funktion, text)
    local knapp = Instance.new("Part")
    knapp.Size = Vector3.new(1.5, 1.5, 0.2)
    knapp.Position = position
    knapp.Color = färg
    knapp.Parent = workspace
    
    local clickDetector = Instance.new("ClickDetector")
    clickDetector.Parent = knapp
    clickDetector.MouseClick:Connect(funktion)
    
    -- Lägg till text på knappen
    local surfaceGui = Instance.new("SurfaceGui")
    surfaceGui.Parent = knapp
    
    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, 0, 1, 0)
    textLabel.BackgroundTransparency = 1
    textLabel.Text = text
    textLabel.TextColor3 = Color3.new(1, 1, 1)
    textLabel.TextScaled = true
    textLabel.Font = Enum.Font.SourceSansBold
    textLabel.Parent = surfaceGui
    
    return knapp
end

-- Skapa lampor att styra
local lampor = {}
for i = 1, 3 do
    local lampa = Instance.new("Part")
    lampa.Size = Vector3.new(2, 4, 2)
    lampa.Position = Vector3.new((i-2) * 8, 15, 5)
    lampa.Color = Color3.new(0.8, 0.8, 0.8)
    lampa.Parent = workspace
    
    local ljus = Instance.new("PointLight")
    ljus.Enabled = false
    ljus.Color = Color3.new(1, 1, 0.5)
    ljus.Brightness = 2
    ljus.Range = 15
    ljus.Parent = lampa
    
    lampor[i] = {part = lampa, light = ljus}
end

-- Knapp-funktioner
local function tändLampa1()
    local lampa = lampor[1]
    lampa.light.Enabled = not lampa.light.Enabled
    if lampa.light.Enabled then
        lampa.part.Color = Color3.new(1, 1, 0.8)
        print("Lampa 1 tänd! 💡")
    else
        lampa.part.Color = Color3.new(0.8, 0.8, 0.8)
        print("Lampa 1 släckt")
    end
end

local function tändLampa2()
    local lampa = lampor[2]
    lampa.light.Enabled = not lampa.light.Enabled
    if lampa.light.Enabled then
        lampa.part.Color = Color3.new(1, 1, 0.8)
        print("Lampa 2 tänd! 💡")
    else
        lampa.part.Color = Color3.new(0.8, 0.8, 0.8)
        print("Lampa 2 släckt")
    end
end

local function tändLampa3()
    local lampa = lampor[3]
    lampa.light.Enabled = not lampa.light.Enabled
    if lampa.light.Enabled then
        lampa.part.Color = Color3.new(1, 1, 0.8)
        print("Lampa 3 tänd! 💡")
    else
        lampa.part.Color = Color3.new(0.8, 0.8, 0.8)
        print("Lampa 3 släckt")
    end
end

local function tändAllaLampor()
    for i, lampa in pairs(lampor) do
        lampa.light.Enabled = true
        lampa.part.Color = Color3.new(1, 1, 0.8)
    end
    print("Alla lampor tända! ✨")
end

local function släckAllaLampor()
    for i, lampa in pairs(lampor) do
        lampa.light.Enabled = false
        lampa.part.Color = Color3.new(0.8, 0.8, 0.8)
    end
    print("Alla lampor släckta")
end

-- Skapa knapparna på panelen
skapaKnapp(Vector3.new(-2.5, 9.5, -9.5), Color3.new(1, 0, 0), tändLampa1, "1")
skapaKnapp(Vector3.new(0, 9.5, -9.5), Color3.new(0, 1, 0), tändLampa2, "2")
skapaKnapp(Vector3.new(2.5, 9.5, -9.5), Color3.new(0, 0, 1), tändLampa3, "3")
skapaKnapp(Vector3.new(-1.25, 6.5, -9.5), Color3.new(1, 1, 0), tändAllaLampor, "ALLA")
skapaKnapp(Vector3.new(1.25, 6.5, -9.5), Color3.new(0.5, 0.5, 0.5), släckAllaLampor, "AV")

print("Kontrollpanel skapad! Klicka på knapparna för att styra lamporna! 🎛️")
```

## 🔧 Användbara tips

### Förhindra spam-klickningar
```lua
local kanKlicka = true

local function knappKlickad()
    if not kanKlicka then return end
    
    kanKlicka = false
    print("Knappen klickades!")
    
    wait(1)  -- Vänta 1 sekund
    kanKlicka = true
end
```

### Kolla avstånd till spelare
```lua
local function knappKlickad(spelare)
    local spelarPosition = spelare.Character.HumanoidRootPart.Position
    local knappPosition = knapp.Position
    local avstånd = (spelarPosition - knappPosition).Magnitude
    
    if avstånd < 10 then
        print("Spelaren är nära nog!")
    else
        print("Spelaren är för långt bort!")
    end
end
```

## 🎉 Sammanfattning

Nu kan du:
- ✅ Skapa klickbara objekt med ClickDetector
- ✅ Använda touch-events för beröring
- ✅ Läsa tangentbordsinput (i LocalScript)
- ✅ Skapa GUI-knappar och menyer
- ✅ Bygga interaktiva objekt som dörrar och kistor
- ✅ Skapa kontrollpaneler med flera knappar

## 🚀 Vad kommer härnäst?

I nästa kapitel kommer vi att sätta ihop allt vi lärt oss och skapa **enkla spel**!

---

**Nästa:** [Kapitel 7: Enkla spel](../07-enkla-spel/README.md)

**Föregående:** [Kapitel 5: Objekt och properties](../05-objekt/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)