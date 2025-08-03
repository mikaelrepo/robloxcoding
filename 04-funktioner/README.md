# ⚡ Kapitel 4: Funktioner och events

Funktioner är som magiska trollformler som du kan använda om och om igen! Events är som signaler som berättar när något händer. Tillsammans gör de dina spel interaktiva och levande!

## 🎭 Vad är en funktion?

En funktion är som ett recept som du kan använda många gånger:
- **Recept:** "Gör pannkakor" → följ stegen → få pannkakor
- **Funktion:** "Säg hej" → kör koden → få ett hälsningsmeddelande

```lua
-- Skapa en funktion
local function sägHej()
    print("Hej! Vad kul att träffas! 👋")
end

-- Använd funktionen
sägHej()  -- Kör funktionen
sägHej()  -- Kör den igen!
```

## 🎁 Funktioner med parametrar

Funktioner kan ta emot information (parametrar):

```lua
-- Funktion som tar emot ett namn
local function hälsaPåPerson(namn)
    print("Hej " .. namn .. "! Välkommen till spelet! 🎮")
end

-- Använd funktionen med olika namn
hälsaPåPerson("Anna")
hälsaPåPerson("Erik")
hälsaPåPerson("Maja")
```

## 🔄 Funktioner som returnerar värden

Funktioner kan också ge tillbaka svar:

```lua
-- Funktion som räknar ut dubbla värdet
local function dubbla(nummer)
    local resultat = nummer * 2
    return resultat
end

-- Använd funktionen
local mittNummer = 5
local dubblaNummer = dubbla(mittNummer)
print(mittNummer .. " * 2 = " .. dubblaNummer)  -- 5 * 2 = 10
```

## 🎮 Praktisk övning: Poängräknare

Låt oss skapa funktioner för att hantera poäng:

```lua
-- Variabel för att hålla poängen
local totalPoäng = 0

-- Funktion för att lägga till poäng
local function läggTillPoäng(poäng)
    totalPoäng = totalPoäng + poäng
    print("Du fick " .. poäng .. " poäng! Total: " .. totalPoäng)
    
    -- Visa meddelande i spelet
    local message = Instance.new("Message")
    message.Text = "Poäng: " .. totalPoäng
    message.Parent = workspace
    wait(2)
    message:Destroy()
end

-- Funktion för att visa slutpoäng
local function visaSlutpoäng()
    print("🏆 SLUTPOÄNG: " .. totalPoäng)
    local message = Instance.new("Message")
    message.Text = "🏆 Slutpoäng: " .. totalPoäng
    message.Parent = workspace
    wait(5)
    message:Destroy()
end

-- Testa funktionerna
läggTillPoäng(10)  -- Samlade mynt
läggTillPoäng(25)  -- Besegra fiende
läggTillPoäng(5)   -- Hittade bonus
visaSlutpoäng()
```

## 📡 Vad är events?

Events är signaler som berättar när något händer:
- När en spelare **klickar** på något
- När en spelare **rör** vid något
- När en spelare **går in** i ett område

## 🖱️ Click-event (klick-händelse)

Låt oss skapa en klickbar knapp:

```lua
-- Skapa en del som fungerar som knapp
local knapp = Instance.new("Part")
knapp.Size = Vector3.new(4, 2, 1)
knapp.Position = Vector3.new(0, 5, 0)
knapp.Color = Color3.new(0, 1, 0)  -- Grön färg
knapp.Parent = workspace

-- Lägg till en ClickDetector
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = knapp

-- Funktion som körs när någon klickar
local function närKnappKlickas()
    print("Knappen klickades! 🎉")
    
    -- Ändra färg på knappen
    knapp.Color = Color3.new(1, 0, 0)  -- Röd
    wait(0.5)
    knapp.Color = Color3.new(0, 1, 0)  -- Tillbaka till grön
    
    -- Visa meddelande
    local message = Instance.new("Message")
    message.Text = "Du klickade på knappen! 🎯"
    message.Parent = workspace
    wait(2)
    message:Destroy()
end

-- Koppla funktionen till click-eventet
clickDetector.MouseClick:Connect(närKnappKlickas)
```

## 🚶 Touch-event (beröring)

Skapa något som händer när spelaren rör vid det:

```lua
-- Skapa en teleporter-platta
local teleporter = Instance.new("Part")
teleporter.Size = Vector3.new(6, 1, 6)
teleporter.Position = Vector3.new(10, 0.5, 0)
teleporter.Color = Color3.new(0, 0, 1)  -- Blå
teleporter.Parent = workspace

-- Funktion för teleportering
local function teleporteraSpelare(hit)
    -- Kolla om det som rörde vid är en spelare
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if humanoid then
        local spelare = hit.Parent
        print("Teleporterar " .. spelare.Name .. "! ✨")
        
        -- Teleportera till ny position
        spelare:MoveTo(Vector3.new(-10, 5, 0))
        
        -- Visa effekt
        local message = Instance.new("Message")
        message.Text = spelare.Name .. " teleporterades! ✨"
        message.Parent = workspace
        wait(3)
        message:Destroy()
    end
end

-- Koppla funktionen till touch-eventet
teleporter.Touched:Connect(teleporteraSpelare)
```

## 🎨 Kreativ övning: Färgknapp-maskin

Skapa flera knappar som ändrar färg på en stor kub:

```lua
-- Skapa huvudkuben som ska ändra färg
local huvudKub = Instance.new("Part")
huvudKub.Size = Vector3.new(8, 8, 8)
huvudKub.Position = Vector3.new(0, 10, 0)
huvudKub.Parent = workspace

-- Funktion för att skapa färgknappar
local function skapaFärgknapp(färg, position, färgNamn)
    -- Skapa knappen
    local knapp = Instance.new("Part")
    knapp.Size = Vector3.new(2, 2, 2)
    knapp.Position = position
    knapp.Color = färg
    knapp.Parent = workspace
    
    -- Lägg till click detector
    local clickDetector = Instance.new("ClickDetector")
    clickDetector.Parent = knapp
    
    -- Funktion när knappen klickas
    local function ändraFärg()
        huvudKub.Color = färg
        print("Ändrade till " .. färgNamn .. "! 🎨")
        
        local message = Instance.new("Message")
        message.Text = "Kuben är nu " .. färgNamn .. "! 🎨"
        message.Parent = workspace
        wait(2)
        message:Destroy()
    end
    
    -- Koppla funktionen
    clickDetector.MouseClick:Connect(ändraFärg)
end

-- Skapa färgknappar
skapaFärgknapp(Color3.new(1, 0, 0), Vector3.new(-15, 2, 0), "röd")
skapaFärgknapp(Color3.new(0, 1, 0), Vector3.new(-15, 2, 5), "grön")
skapaFärgknapp(Color3.new(0, 0, 1), Vector3.new(-15, 2, 10), "blå")
skapaFärgknapp(Color3.new(1, 1, 0), Vector3.new(-15, 2, 15), "gul")
```

## 🎯 Avancerad övning: Enkel klicker-spel

Skapa ett spel där spelaren klickar för att få poäng:

```lua
-- Spelvariabler
local poäng = 0
local klick = 0
local spelTid = 30  -- 30 sekunder

-- Skapa klick-knapp
local klickKnapp = Instance.new("Part")
klickKnapp.Size = Vector3.new(6, 6, 2)
klickKnapp.Position = Vector3.new(0, 8, 0)
klickKnapp.Color = Color3.new(1, 0.5, 0)  -- Orange
klickKnapp.Parent = workspace

local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = klickKnapp

-- Funktion för att uppdatera poäng-display
local function uppdateraDisplay()
    local message = Instance.new("Message")
    message.Text = "Poäng: " .. poäng .. " | Klick: " .. klick .. " | Tid: " .. spelTid
    message.Parent = workspace
    wait(1)
    message:Destroy()
end

-- Funktion när knappen klickas
local function klickPåKnapp()
    klick = klick + 1
    poäng = poäng + 10
    
    -- Ändra färg kort
    klickKnapp.Color = Color3.new(1, 1, 0)  -- Gul
    wait(0.1)
    klickKnapp.Color = Color3.new(1, 0.5, 0)  -- Tillbaka till orange
    
    print("Klick #" .. klick .. " - Poäng: " .. poäng)
end

-- Koppla klick-funktionen
clickDetector.MouseClick:Connect(klickPåKnapp)

-- Spel-timer
for i = spelTid, 1, -1 do
    spelTid = i
    uppdateraDisplay()
end

-- Spelet är slut
local slutMessage = Instance.new("Message")
slutMessage.Text = "🏆 SPEL SLUT! Slutpoäng: " .. poäng .. " (" .. klick .. " klick)"
slutMessage.Parent = workspace
wait(5)
slutMessage:Destroy()
```

## 🔧 Användbara tips

### Organisera dina funktioner
```lua
-- Gruppera relaterade funktioner
-- === POÄNG-FUNKTIONER ===
local function läggTillPoäng(mängd) end
local function visaPoäng() end

-- === SPEL-FUNKTIONER ===
local function startaSpel() end
local function avslutaSpel() end
```

### Ge funktioner bra namn
```lua
-- BRA namn
local function teleporteraSpelare() end
local function ändraKubFärg() end

-- DÅLIGA namn
local function grej() end
local function x() end
```

## 🎉 Sammanfattning

Nu kan du:
- ✅ Skapa och använda funktioner
- ✅ Skicka information till funktioner (parametrar)
- ✅ Få svar från funktioner (return)
- ✅ Använda click-events för interaktion
- ✅ Använda touch-events för beröring
- ✅ Skapa interaktiva spelelement

## 🚀 Vad kommer härnäst?

I nästa kapitel lär vi oss mer om **objekt och properties** - hur vi kan styra allt i våra Roblox-världar!

---

**Nästa:** [Kapitel 5: Objekt och properties](../05-objekt/README.md)

**Föregående:** [Kapitel 3: Variabler och datatyper](../03-variabler/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)