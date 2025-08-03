# 🎮 Kapitel 7: Enkla spel

Nu är det dags att sätta ihop allt du har lärt dig och skapa riktiga spel! I detta kapitel bygger vi flera kompletta spel från grunden.

## 🎯 Spel 1: Klicker-spel

Vårt första spel är ett enkelt klicker-spel där spelaren klickar för att få poäng.

```lua
-- === KLICKER-SPEL ===

-- Spelvariabler
local poäng = 0
local klickPerSekund = 0
local spelTid = 60  -- 60 sekunder
local spelAktivt = false

-- Skapa klick-knapp
local klickKnapp = Instance.new("Part")
klickKnapp.Size = Vector3.new(8, 8, 2)
klickKnapp.Position = Vector3.new(0, 10, 0)
klickKnapp.Color = Color3.new(1, 0.5, 0)  -- Orange
klickKnapp.Shape = Enum.PartType.Ball  -- Gör den rund
klickKnapp.Parent = workspace

-- Lägg till ClickDetector
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = klickKnapp

-- Skapa poäng-display
local poängDisplay = Instance.new("Part")
poängDisplay.Size = Vector3.new(10, 4, 1)
poängDisplay.Position = Vector3.new(0, 18, 0)
poängDisplay.Color = Color3.new(0, 0, 0)  -- Svart
poängDisplay.Anchored = true
poängDisplay.Parent = workspace

local surfaceGui = Instance.new("SurfaceGui")
surfaceGui.Parent = poängDisplay

local poängText = Instance.new("TextLabel")
poängText.Size = UDim2.new(1, 0, 1, 0)
poängText.BackgroundTransparency = 1
poängText.Text = "Poäng: 0"
poängText.TextColor3 = Color3.new(1, 1, 1)  -- Vit text
poängText.TextScaled = true
poängText.Font = Enum.Font.SourceSansBold
poängText.Parent = surfaceGui

-- Funktion för att uppdatera display
local function uppdateraDisplay()
    poängText.Text = "Poäng: " .. poäng .. " | Tid: " .. spelTid .. "s"
end

-- Funktion när knappen klickas
local function klickPåKnapp(spelare)
    if not spelAktivt then return end
    
    poäng = poäng + 1
    klickPerSekund = klickPerSekund + 1
    
    -- Animera knappen
    klickKnapp.Size = Vector3.new(9, 9, 2.5)
    klickKnapp.Color = Color3.new(1, 1, 0)  -- Gul
    wait(0.1)
    klickKnapp.Size = Vector3.new(8, 8, 2)
    klickKnapp.Color = Color3.new(1, 0.5, 0)  -- Tillbaka till orange
    
    uppdateraDisplay()
    print(spelare.Name .. " klickade! Poäng: " .. poäng)
end

-- Koppla klick-funktionen
clickDetector.MouseClick:Connect(klickPåKnapp)

-- Starta spelet
local function startaSpel()
    spelAktivt = true
    print("🎮 KLICKER-SPEL STARTAT! Klicka så mycket du kan på 60 sekunder!")
    
    -- Spel-timer
    for i = spelTid, 1, -1 do
        spelTid = i
        uppdateraDisplay()
        wait(1)
        
        -- Visa klick per sekund varje 10:e sekund
        if i % 10 == 0 then
            print("Klick per sekund: " .. klickPerSekund)
            klickPerSekund = 0
        end
    end
    
    -- Spelet är slut
    spelAktivt = false
    poängText.Text = "🏆 SPEL SLUT! Slutpoäng: " .. poäng
    
    local slutMessage = Instance.new("Message")
    slutMessage.Text = "🏆 Spelet är slut! Du fick " .. poäng .. " poäng!"
    slutMessage.Parent = workspace
    wait(5)
    slutMessage:Destroy()
end

-- Starta spelet
startaSpel()
```

## 🏃 Spel 2: Hinderbana

Ett spel där spelaren måste ta sig genom en hinderbana:

```lua
-- === HINDERBANA-SPEL ===

-- Skapa startlinje
local startLinje = Instance.new("Part")
startLinje.Size = Vector3.new(10, 1, 2)
startLinje.Position = Vector3.new(0, 0.5, -20)
startLinje.Color = Color3.new(0, 1, 0)  -- Grön
startLinje.Anchored = true
startLinje.Parent = workspace

-- Skapa mållinje
local målLinje = Instance.new("Part")
målLinje.Size = Vector3.new(10, 1, 2)
målLinje.Position = Vector3.new(0, 0.5, 50)
målLinje.Color = Color3.new(1, 0, 0)  -- Röd
målLinje.Anchored = true
målLinje.Parent = workspace

-- Funktion för att skapa hinder
local function skapaHinder(position, storlek, färg)
    local hinder = Instance.new("Part")
    hinder.Size = storlek
    hinder.Position = position
    hinder.Color = färg
    hinder.Anchored = true
    hinder.Parent = workspace
    return hinder
end

-- Skapa hinder
skapaHinder(Vector3.new(-3, 2, -10), Vector3.new(2, 4, 2), Color3.new(0.5, 0.5, 0.5))  -- Vägg
skapaHinder(Vector3.new(3, 2, -5), Vector3.new(2, 4, 2), Color3.new(0.5, 0.5, 0.5))   -- Vägg
skapaHinder(Vector3.new(0, 1, 0), Vector3.new(8, 2, 2), Color3.new(0.8, 0.4, 0))      -- Låg vägg att hoppa över
skapaHinder(Vector3.new(-4, 3, 10), Vector3.new(2, 6, 2), Color3.new(0.5, 0.5, 0.5))  -- Hög vägg
skapaHinder(Vector3.new(4, 3, 15), Vector3.new(2, 6, 2), Color3.new(0.5, 0.5, 0.5))   -- Hög vägg

-- Skapa rörliga hinder
local rörlightHinder = Instance.new("Part")
rörlightHinder.Size = Vector3.new(2, 4, 2)
rörlightHinder.Position = Vector3.new(0, 2, 25)
rörlightHinder.Color = Color3.new(1, 0, 1)  -- Magenta
rörlightHinder.Anchored = true
rörlightHinder.Parent = workspace

-- Animera det rörliga hindret
spawn(function()
    while true do
        -- Flytta åt höger
        for i = 1, 20 do
            rörlightHinder.Position = rörlightHinder.Position + Vector3.new(0.2, 0, 0)
            wait(0.1)
        end
        
        -- Flytta åt vänster
        for i = 1, 20 do
            rörlightHinder.Position = rörlightHinder.Position + Vector3.new(-0.2, 0, 0)
            wait(0.1)
        end
    end
end)

-- Skapa teleporter-fällor
local function skapaTeleporterFälla(position)
    local fälla = Instance.new("Part")
    fälla.Size = Vector3.new(4, 0.2, 4)
    fälla.Position = position
    fälla.Color = Color3.new(1, 0.5, 0)  -- Orange
    fälla.Transparency = 0.5
    fälla.Anchored = true
    fälla.Parent = workspace
    
    -- Funktion när spelare rör vid fällan
    local function teleporteraTillStart(hit)
        local humanoid = hit.Parent:FindFirstChild("Humanoid")
        if humanoid then
            local spelare = hit.Parent
            print(spelare.Name .. " träffade en fälla! Teleporterar tillbaka till start!")
            
            -- Teleportera tillbaka till start
            spelare:MoveTo(Vector3.new(0, 5, -20))
            
            local message = Instance.new("Message")
            message.Text = spelare.Name .. " träffade en fälla! 💥"
            message.Parent = workspace
            wait(2)
            message:Destroy()
        end
    end
    
    fälla.Touched:Connect(teleporteraTillStart)
end

-- Skapa fällor
skapaTeleporterFälla(Vector3.new(2, 0.1, 5))
skapaTeleporterFälla(Vector3.new(-2, 0.1, 20))
skapaTeleporterFälla(Vector3.new(1, 0.1, 35))

-- Mål-detektor
local function spelareMål(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if humanoid then
        local spelare = hit.Parent
        print("🏆 " .. spelare.Name .. " klarade hinderbanan!")
        
        local vinnarMessage = Instance.new("Message")
        vinnarMessage.Text = "🏆 " .. spelare.Name .. " vann hinderbanan! Grattis!"
        vinnarMessage.Parent = workspace
        wait(5)
        vinnarMessage:Destroy()
        
        -- Teleportera tillbaka till start för nästa försök
        wait(2)
        spelare:MoveTo(Vector3.new(0, 5, -20))
    end
end

målLinje.Touched:Connect(spelareMål)

print("🏃 Hinderbana skapad! Spring från den gröna linjen till den röda!")
print("⚠️ Undvik orange fällor - de teleporterar dig tillbaka!")
```

## 🎲 Spel 3: Gissningsspel

Ett interaktivt gissningsspel med GUI:

```lua
-- === GISSNINGSSPEL ===

local Players = game:GetService("Players")

-- Spelvariabel
local hemligtNummer = math.random(1, 100)
local antalGissningar = 0
local maxGissningar = 7

print("🎲 Gissningsspel startat! Jag tänker på ett nummer mellan 1-100")
print("Du har " .. maxGissningar .. " gissningar!")

-- Skapa gissnings-station
local station = Instance.new("Part")
station.Size = Vector3.new(8, 6, 2)
station.Position = Vector3.new(0, 8, 0)
station.Color = Color3.new(0.2, 0.2, 0.8)  -- Mörkblå
station.Anchored = true
station.Parent = workspace

-- Skapa GUI för gissningsspelet
local function skapaGissningsGUI(spelare)
    local playerGui = spelare:WaitForChild("PlayerGui")
    
    -- Skapa ScreenGui
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "GissningsSpel"
    screenGui.Parent = playerGui
    
    -- Huvudram
    local huvudRam = Instance.new("Frame")
    huvudRam.Size = UDim2.new(0, 300, 0, 200)
    huvudRam.Position = UDim2.new(0.5, -150, 0.5, -100)
    huvudRam.BackgroundColor3 = Color3.new(0.1, 0.1, 0.3)
    huvudRam.BorderSizePixel = 2
    huvudRam.BorderColor3 = Color3.new(1, 1, 1)
    huvudRam.Parent = screenGui
    
    -- Titel
    local titel = Instance.new("TextLabel")
    titel.Size = UDim2.new(1, 0, 0, 40)
    titel.Position = UDim2.new(0, 0, 0, 0)
    titel.Text = "🎲 Gissningsspel"
    titel.TextColor3 = Color3.new(1, 1, 1)
    titel.TextScaled = true
    titel.BackgroundTransparency = 1
    titel.Font = Enum.Font.SourceSansBold
    titel.Parent = huvudRam
    
    -- Instruktioner
    local instruktioner = Instance.new("TextLabel")
    instruktioner.Size = UDim2.new(1, 0, 0, 30)
    instruktioner.Position = UDim2.new(0, 0, 0, 40)
    instruktioner.Text = "Gissa ett nummer mellan 1-100"
    instruktioner.TextColor3 = Color3.new(0.8, 0.8, 0.8)
    instruktioner.TextScaled = true
    instruktioner.BackgroundTransparency = 1
    instruktioner.Parent = huvudRam
    
    -- Textbox för gissning
    local gissningsBox = Instance.new("TextBox")
    gissningsBox.Size = UDim2.new(0.6, 0, 0, 30)
    gissningsBox.Position = UDim2.new(0.05, 0, 0, 80)
    gissningsBox.Text = ""
    gissningsBox.PlaceholderText = "Skriv ditt nummer här"
    gissningsBox.TextColor3 = Color3.new(0, 0, 0)
    gissningsBox.BackgroundColor3 = Color3.new(1, 1, 1)
    gissningsBox.TextScaled = true
    gissningsBox.Parent = huvudRam
    
    -- Gissa-knapp
    local gissaKnapp = Instance.new("TextButton")
    gissaKnapp.Size = UDim2.new(0.25, 0, 0, 30)
    gissaKnapp.Position = UDim2.new(0.7, 0, 0, 80)
    gissaKnapp.Text = "Gissa!"
    gissaKnapp.TextColor3 = Color3.new(1, 1, 1)
    gissaKnapp.BackgroundColor3 = Color3.new(0, 0.7, 0)
    gissaKnapp.TextScaled = true
    gissaKnapp.Parent = huvudRam
    
    -- Resultat-text
    local resultat = Instance.new("TextLabel")
    resultat.Size = UDim2.new(1, 0, 0, 40)
    resultat.Position = UDim2.new(0, 0, 0, 120)
    resultat.Text = "Gissningar kvar: " .. (maxGissningar - antalGissningar)
    resultat.TextColor3 = Color3.new(1, 1, 0)
    resultat.TextScaled = true
    resultat.BackgroundTransparency = 1
    resultat.Parent = huvudRam
    
    -- Stäng-knapp
    local stängKnapp = Instance.new("TextButton")
    stängKnapp.Size = UDim2.new(0, 60, 0, 30)
    stängKnapp.Position = UDim2.new(1, -70, 0, 10)
    stängKnapp.Text = "X"
    stängKnapp.TextColor3 = Color3.new(1, 1, 1)
    stängKnapp.BackgroundColor3 = Color3.new(1, 0, 0)
    stängKnapp.TextScaled = true
    stängKnapp.Parent = huvudRam
    
    -- Funktion för gissning
    local function gissaFunktion()
        local gissning = tonumber(gissningsBox.Text)
        
        if not gissning then
            resultat.Text = "Skriv ett giltigt nummer!"
            resultat.TextColor3 = Color3.new(1, 0, 0)
            return
        end
        
        if gissning < 1 or gissning > 100 then
            resultat.Text = "Numret måste vara mellan 1-100!"
            resultat.TextColor3 = Color3.new(1, 0, 0)
            return
        end
        
        antalGissningar = antalGissningar + 1
        
        if gissning == hemligtNummer then
            resultat.Text = "🎉 RÄTT! Du vann på " .. antalGissningar .. " gissningar!"
            resultat.TextColor3 = Color3.new(0, 1, 0)
            gissaKnapp.Text = "Vann!"
            gissaKnapp.BackgroundColor3 = Color3.new(0.5, 0.5, 0.5)
            
            -- Visa vinnare-meddelande
            local message = Instance.new("Message")
            message.Text = spelare.Name .. " vann gissningsspelet! 🎉"
            message.Parent = workspace
            wait(3)
            message:Destroy()
            
        elseif antalGissningar >= maxGissningar then
            resultat.Text = "😞 Inga gissningar kvar! Numret var " .. hemligtNummer
            resultat.TextColor3 = Color3.new(1, 0, 0)
            gissaKnapp.Text = "Förlorat"
            gissaKnapp.BackgroundColor3 = Color3.new(0.5, 0.5, 0.5)
            
        elseif gissning < hemligtNummer then
            resultat.Text = "📈 För lågt! Gissningar kvar: " .. (maxGissningar - antalGissningar)
            resultat.TextColor3 = Color3.new(1, 1, 0)
            
        else
            resultat.Text = "📉 För högt! Gissningar kvar: " .. (maxGissningar - antalGissningar)
            resultat.TextColor3 = Color3.new(1, 1, 0)
        end
        
        gissningsBox.Text = ""
    end
    
    -- Koppla funktioner
    gissaKnapp.MouseButton1Click:Connect(gissaFunktion)
    stängKnapp.MouseButton1Click:Connect(function()
        screenGui:Destroy()
    end)
    
    -- Gissa när Enter trycks
    gissningsBox.FocusLost:Connect(function(enterPressed)
        if enterPressed then
            gissaFunktion()
        end
    end)
end

-- Skapa klickbar station
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = station

clickDetector.MouseClick:Connect(function(spelare)
    skapaGissningsGUI(spelare)
end)

print("🎲 Klicka på den blå stationen för att spela gissningsspelet!")
```

## 🏆 Spel 4: Samlarspel

Ett spel där spelaren samlar föremål:

```lua
-- === SAMLARSPEL ===

-- Spelvariabler
local spelarPoäng = {}  -- Håller koll på varje spelares poäng
local föremålAntal = 20
local spelTid = 120  -- 2 minuter
local spelAktivt = true

-- Funktion för att skapa samlarobjekt
local function skapaSamlarObjekt()
    local objekt = Instance.new("Part")
    objekt.Size = Vector3.new(1, 1, 1)
    objekt.Shape = Enum.PartType.Ball
    
    -- Slumpmässig position
    objekt.Position = Vector3.new(
        math.random(-25, 25),  -- X
        math.random(2, 15),    -- Y
        math.random(-25, 25)   -- Z
    )
    
    -- Slumpmässig färg och poängvärde
    local färgTyp = math.random(1, 4)
    if färgTyp == 1 then
        objekt.Color = Color3.new(1, 1, 0)  -- Gul = 1 poäng
        objekt.Name = "Gul_1"
    elseif färgTyp == 2 then
        objekt.Color = Color3.new(0, 0, 1)  -- Blå = 3 poäng
        objekt.Name = "Blå_3"
    elseif färgTyp == 3 then
        objekt.Color = Color3.new(1, 0, 0)  -- Röd = 5 poäng
        objekt.Name = "Röd_5"
    else
        objekt.Color = Color3.new(1, 0, 1)  -- Magenta = 10 poäng (sällsynt)
        objekt.Name = "Magenta_10"
    end
    
    objekt.Parent = workspace
    
    -- Lägg till ljus för att göra det lättare att hitta
    local ljus = Instance.new("PointLight")
    ljus.Color = objekt.Color
    ljus.Brightness = 1
    ljus.Range = 5
    ljus.Parent = objekt
    
    -- Touch-detektor
    local function samlaObjekt(hit)
        local humanoid = hit.Parent:FindFirstChild("Humanoid")
        if humanoid and spelAktivt then
            local spelare = hit.Parent
            local spelarNamn = spelare.Name
            
            -- Hämta poängvärde från namnet
            local _, poängVärde = objekt.Name:match("(.+)_(%d+)")
            poängVärde = tonumber(poängVärde)
            
            -- Lägg till poäng
            if not spelarPoäng[spelarNamn] then
                spelarPoäng[spelarNamn] = 0
            end
            spelarPoäng[spelarNamn] = spelarPoäng[spelarNamn] + poängVärde
            
            print(spelarNamn .. " samlade " .. objekt.Name:match("(.+)_") .. " objekt! +" .. poängVärde .. " poäng")
            
            -- Ta bort objektet
            objekt:Destroy()
            
            -- Skapa nytt objekt
            wait(1)
            if spelAktivt then
                skapaSamlarObjekt()
            end
        end
    end
    
    objekt.Touched:Connect(samlaObjekt)
    
    -- Ta bort objektet efter 30 sekunder om ingen samlar det
    spawn(function()
        wait(30)
        if objekt.Parent then
            objekt:Destroy()
            if spelAktivt then
                skapaSamlarObjekt()
            end
        end
    end)
end

-- Skapa poäng-display
local poängDisplay = Instance.new("Part")
poängDisplay.Size = Vector3.new(15, 8, 1)
poängDisplay.Position = Vector3.new(0, 20, 0)
poängDisplay.Color = Color3.new(0, 0, 0)
poängDisplay.Anchored = true
poängDisplay.Parent = workspace

local surfaceGui = Instance.new("SurfaceGui")
surfaceGui.Parent = poängDisplay

local poängText = Instance.new("TextLabel")
poängText.Size = UDim2.new(1, 0, 1, 0)
poängText.BackgroundTransparency = 1
poängText.Text = "🏆 SAMLARSPEL - Samla färgade bollar!"
poängText.TextColor3 = Color3.new(1, 1, 1)
poängText.TextScaled = true
poängText.Font = Enum.Font.SourceSansBold
poängText.Parent = surfaceGui

-- Funktion för att uppdatera poäng-display
local function uppdateraPoängDisplay()
    local text = "🏆 SAMLARSPEL\n"
    text = text .. "Gul=1p, Blå=3p, Röd=5p, Magenta=10p\n"
    text = text .. "Tid kvar: " .. spelTid .. "s\n\n"
    
    -- Sortera spelare efter poäng
    local sortedSpelare = {}
    for namn, poäng in pairs(spelarPoäng) do
        table.insert(sortedSpelare, {namn = namn, poäng = poäng})
    end
    
    table.sort(sortedSpelare, function(a, b) return a.poäng > b.poäng end)
    
    -- Visa top 3
    for i = 1, math.min(3, #sortedSpelare) do
        local spelare = sortedSpelare[i]
        local medal = ""
        if i == 1 then medal = "🥇"
        elseif i == 2 then medal = "🥈"
        elseif i == 3 then medal = "🥉"
        end
        
        text = text .. medal .. " " .. spelare.namn .. ": " .. spelare.poäng .. "p\n"
    end
    
    poängText.Text = text
end

-- Skapa initiala objekt
for i = 1, föremålAntal do
    skapaSamlarObjekt()
    wait(0.1)
end

print("🎮 Samlarspel startat! Samla färgade bollar för poäng!")
print("Gul = 1 poäng, Blå = 3 poäng, Röd = 5 poäng, Magenta = 10 poäng")

-- Spel-timer
spawn(function()
    while spelTid > 0 and spelAktivt do
        uppdateraPoängDisplay()
        wait(1)
        spelTid = spelTid - 1
    end
    
    -- Spelet är slut
    spelAktivt = false
    
    -- Hitta vinnaren
    local vinnare = ""
    local högstaPoäng = 0
    for namn, poäng in pairs(spelarPoäng) do
        if poäng > högstaPoäng then
            högstaPoäng = poäng
            vinnare = namn
        end
    end
    
    local slutText = "🏆 SPEL SLUT!\n"
    if vinnare ~= "" then
        slutText = slutText .. "Vinnare: " .. vinnare .. " med " .. högstaPoäng .. " poäng!"
    else
        slutText = slutText .. "Ingen spelare deltog!"
    end
    
    poängText.Text = slutText
    
    local message = Instance.new("Message")
    message.Text = slutText
    message.Parent = workspace
    wait(10)
    message:Destroy()
end)
```

## 🎉 Sammanfattning

Du har nu skapat fyra kompletta spel:
- ✅ **Klicker-spel** - Klicka för poäng mot tiden
- ✅ **Hinderbana** - Spring genom hinder till målet
- ✅ **Gissningsspel** - Gissa det hemliga numret
- ✅ **Samlarspel** - Samla föremål för poäng

## 🚀 Vad kommer härnäst?

I nästa kapitel tar vi det till nästa nivå med **avancerade projekt** som kombinerar flera tekniker!

---

**Nästa:** [Kapitel 8: Avancerade projekt](../08-avancerade-projekt/README.md)

**Föregående:** [Kapitel 6: Användarinteraktion](../06-interaktion/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)