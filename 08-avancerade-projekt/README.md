# 🚀 Kapitel 8: Avancerade projekt

Nu är det dags för de riktigt coola projekten! Här kombinerar vi allt du har lärt dig för att skapa mer komplexa och imponerande spel och upplevelser.

## 🏰 Projekt 1: Interaktiv slott-utforskare

Ett äventyrsspel där spelaren utforskar ett slott med olika rum och utmaningar:

```lua
-- === SLOTT-UTFORSKARE ===

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")

-- Spelvariabler
local spelarData = {}  -- Håller koll på varje spelares framsteg
local rumStatus = {
    entré = true,
    bibliotek = false,
    skattkammare = false,
    torn = false
}

-- Funktion för att skapa rum
local function skapaRum(namn, position, storlek, färg)
    local rum = Instance.new("Part")
    rum.Name = namn .. "Golv"
    rum.Size = storlek
    rum.Position = position
    rum.Color = färg
    rum.Anchored = true
    rum.Parent = workspace
    
    -- Skapa väggar
    local väggar = {}
    
    -- Främre vägg
    väggar[1] = Instance.new("Part")
    väggar[1].Size = Vector3.new(storlek.X, 8, 1)
    väggar[1].Position = position + Vector3.new(0, 4, storlek.Z/2)
    väggar[1].Color = Color3.new(0.6, 0.6, 0.6)
    väggar[1].Anchored = true
    väggar[1].Parent = workspace
    
    -- Bakre vägg
    väggar[2] = Instance.new("Part")
    väggar[2].Size = Vector3.new(storlek.X, 8, 1)
    väggar[2].Position = position + Vector3.new(0, 4, -storlek.Z/2)
    väggar[2].Color = Color3.new(0.6, 0.6, 0.6)
    väggar[2].Anchored = true
    väggar[2].Parent = workspace
    
    -- Vänster vägg
    väggar[3] = Instance.new("Part")
    väggar[3].Size = Vector3.new(1, 8, storlek.Z)
    väggar[3].Position = position + Vector3.new(-storlek.X/2, 4, 0)
    väggar[3].Color = Color3.new(0.6, 0.6, 0.6)
    väggar[3].Anchored = true
    väggar[3].Parent = workspace
    
    -- Höger vägg
    väggar[4] = Instance.new("Part")
    väggar[4].Size = Vector3.new(1, 8, storlek.Z)
    väggar[4].Position = position + Vector3.new(storlek.X/2, 4, 0)
    väggar[4].Color = Color3.new(0.6, 0.6, 0.6)
    väggar[4].Anchored = true
    väggar[4].Parent = workspace
    
    return rum, väggar
end

-- Funktion för att skapa dörr
local function skapaDörr(position, målPosition, rumNamn, kräverNyckel)
    local dörr = Instance.new("Part")
    dörr.Size = Vector3.new(1, 6, 3)
    dörr.Position = position
    dörr.Color = Color3.new(0.4, 0.2, 0)  -- Brun
    dörr.Anchored = true
    dörr.Parent = workspace
    
    -- Dörrknopp
    local knopp = Instance.new("Part")
    knopp.Size = Vector3.new(0.2, 0.2, 0.2)
    knopp.Position = position + Vector3.new(0.4, 0, 0)
    knopp.Color = Color3.new(1, 1, 0)  -- Gul
    knopp.Shape = Enum.PartType.Ball
    knopp.Anchored = true
    knopp.Parent = workspace
    
    local clickDetector = Instance.new("ClickDetector")
    clickDetector.Parent = knopp
    
    clickDetector.MouseClick:Connect(function(spelare)
        if kräverNyckel and not spelarData[spelare.Name].harNyckel then
            local message = Instance.new("Message")
            message.Text = "🔒 Dörren är låst! Du behöver en nyckel."
            message.Parent = workspace
            wait(3)
            message:Destroy()
            return
        end
        
        if not rumStatus[rumNamn] then
            local message = Instance.new("Message")
            message.Text = "🚫 Detta rum är inte tillgängligt än."
            message.Parent = workspace
            wait(3)
            message:Destroy()
            return
        end
        
        print(spelare.Name .. " går till " .. rumNamn)
        spelare.Character:MoveTo(målPosition)
        
        local message = Instance.new("Message")
        message.Text = spelare.Name .. " gick till " .. rumNamn
        message.Parent = workspace
        wait(2)
        message:Destroy()
    end)
end

-- Skapa slottet
print("🏰 Bygger slottet...")

-- Entré
local entréRum, entréVäggar = skapaRum("Entré", Vector3.new(0, 0, 0), Vector3.new(20, 1, 20), Color3.new(0.8, 0.8, 0.8))

-- Bibliotek
local bibliotekRum, bibliotekVäggar = skapaRum("Bibliotek", Vector3.new(30, 0, 0), Vector3.new(15, 1, 15), Color3.new(0.6, 0.4, 0.2))

-- Skattkammare
local skattRum, skattVäggar = skapaRum("Skattkammare", Vector3.new(0, 0, 30), Vector3.new(12, 1, 12), Color3.new(1, 1, 0))

-- Torn
local tornRum, tornVäggar = skapaRum("Torn", Vector3.new(0, 20, 0), Vector3.new(10, 1, 10), Color3.new(0.5, 0.5, 1))

-- Skapa dörrar
skapaDörr(Vector3.new(10, 3, 0), Vector3.new(25, 2, 0), "bibliotek", false)  -- Till bibliotek
skapaDörr(Vector3.new(0, 3, 10), Vector3.new(0, 2, 25), "skattkammare", true)  -- Till skattkammare (kräver nyckel)

-- Skapa trappa till tornet
local trappa = Instance.new("Part")
trappa.Size = Vector3.new(4, 1, 20)
trappa.Position = Vector3.new(-8, 10, 0)
trappa.Color = Color3.new(0.5, 0.5, 0.5)
trappa.Anchored = true
trappa.Parent = workspace

-- Rotera trappan
trappa.CFrame = trappa.CFrame * CFrame.Angles(0, 0, math.rad(45))

-- Skapa interaktiva objekt

-- 1. Bok i biblioteket som ger ledtråd
local bok = Instance.new("Part")
bok.Size = Vector3.new(1, 0.2, 1.5)
bok.Position = Vector3.new(35, 2, 5)
bok.Color = Color3.new(0.8, 0.2, 0.2)  -- Röd bok
bok.Anchored = true
bok.Parent = workspace

local bokClickDetector = Instance.new("ClickDetector")
bokClickDetector.Parent = bok

bokClickDetector.MouseClick:Connect(function(spelare)
    local message = Instance.new("Message")
    message.Text = "📖 'Nyckeln till skattkammaren finns gömd under trappan...'"
    message.Parent = workspace
    wait(5)
    message:Destroy()
    
    -- Aktivera skattkammaren
    rumStatus.skattkammare = true
    print("Skattkammaren är nu tillgänglig!")
end)

-- 2. Gömd nyckel under trappan
local nyckel = Instance.new("Part")
nyckel.Size = Vector3.new(0.5, 0.1, 1)
nyckel.Position = Vector3.new(-8, 1, -5)
nyckel.Color = Color3.new(1, 1, 0)  -- Gul
nyckel.Anchored = true
nyckel.Parent = workspace

local nyckelClickDetector = Instance.new("ClickDetector")
nyckelClickDetector.Parent = nyckel

nyckelClickDetector.MouseClick:Connect(function(spelare)
    if not spelarData[spelare.Name] then
        spelarData[spelare.Name] = {harNyckel = false, harSkatt = false}
    end
    
    spelarData[spelare.Name].harNyckel = true
    nyckel:Destroy()
    
    local message = Instance.new("Message")
    message.Text = "🗝️ " .. spelare.Name .. " hittade nyckeln!"
    message.Parent = workspace
    wait(3)
    message:Destroy()
    
    print(spelare.Name .. " har nu nyckeln till skattkammaren!")
end)

-- 3. Skatt i skattkammaren
local skatt = Instance.new("Part")
skatt.Size = Vector3.new(2, 2, 2)
skatt.Position = Vector3.new(0, 2, 35)
skatt.Color = Color3.new(1, 1, 0)  -- Guld
skatt.Shape = Enum.PartType.Ball
skatt.Anchored = true
skatt.Parent = workspace

-- Lägg till glöd-effekt
local ljus = Instance.new("PointLight")
ljus.Color = Color3.new(1, 1, 0)
ljus.Brightness = 2
ljus.Range = 10
ljus.Parent = skatt

local skattClickDetector = Instance.new("ClickDetector")
skattClickDetector.Parent = skatt

skattClickDetector.MouseClick:Connect(function(spelare)
    if not spelarData[spelare.Name] then
        spelarData[spelare.Name] = {harNyckel = false, harSkatt = false}
    end
    
    spelarData[spelare.Name].harSkatt = true
    
    -- Animera skatten
    local tween = TweenService:Create(
        skatt,
        TweenInfo.new(2, Enum.EasingStyle.Bounce),
        {Size = Vector3.new(0.1, 0.1, 0.1), Transparency = 1}
    )
    tween:Play()
    
    local message = Instance.new("Message")
    message.Text = "💰 " .. spelare.Name .. " hittade skatten! Gå till tornet för att vinna!"
    message.Parent = workspace
    wait(5)
    message:Destroy()
    
    -- Aktivera tornet
    rumStatus.torn = true
    
    tween.Completed:Connect(function()
        skatt:Destroy()
    end)
end)

-- 4. Vinnare-portal i tornet
local portal = Instance.new("Part")
portal.Size = Vector3.new(4, 8, 1)
portal.Position = Vector3.new(0, 24, 0)
portal.Color = Color3.new(0, 1, 1)  -- Cyan
portal.Transparency = 0.5
portal.Anchored = true
portal.CanCollide = false
portal.Parent = workspace

-- Roterande effekt för portalen
spawn(function()
    while portal.Parent do
        portal.CFrame = portal.CFrame * CFrame.Angles(0, math.rad(2), 0)
        wait(0.1)
    end
end)

portal.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if humanoid then
        local spelare = hit.Parent
        local spelarNamn = spelare.Name
        
        if spelarData[spelarNamn] and spelarData[spelarNamn].harSkatt then
            local message = Instance.new("Message")
            message.Text = "🏆 " .. spelarNamn .. " vann spelet! Grattis, äventyrare!"
            message.Parent = workspace
            
            -- Teleportera tillbaka till start
            wait(3)
            spelare:MoveTo(Vector3.new(0, 5, -15))
            message:Destroy()
            
            -- Återställ spelarens data
            spelarData[spelarNamn] = {harNyckel = false, harSkatt = false}
            
        else
            local message = Instance.new("Message")
            message.Text = "🚫 Du måste hitta skatten först!"
            message.Parent = workspace
            wait(3)
            message:Destroy()
        end
    end
end)

-- Välkomstmeddelande
local function visaInstruktioner()
    local message = Instance.new("Message")
    message.Text = "🏰 Välkommen till slottet! Utforska rummen och hitta skatten!"
    message.Parent = workspace
    wait(5)
    message:Destroy()
    
    wait(2)
    
    local message2 = Instance.new("Message")
    message2.Text = "💡 Tips: Börja med att utforska biblioteket..."
    message2.Parent = workspace
    wait(5)
    message2:Destroy()
end

-- Initiera spelare när de ansluter
Players.PlayerAdded:Connect(function(spelare)
    spelare.CharacterAdded:Connect(function(character)
        wait(2)  -- Vänta tills karaktären är redo
        if not spelarData[spelare.Name] then
            spelarData[spelare.Name] = {harNyckel = false, harSkatt = false}
        end
        
        -- Teleportera till start
        character:MoveTo(Vector3.new(0, 5, -15))
        
        wait(1)
        visaInstruktioner()
    end)
end)

print("🏰 Slott-utforskaren är redo!")
print("🎯 Mål: Hitta ledtråden, få nyckeln, hitta skatten, nå tornet!")
```

## 🎪 Projekt 2: Interaktiv nöjespark

En nöjespark med olika attraktioner och spel:

```lua
-- === INTERAKTIV NÖJESPARK ===

local TweenService = game:GetService("TweenService")
local Players = game:GetService("Players")

-- Parkvariabler
local besökarePoäng = {}
local attraktioner = {}

-- Funktion för att skapa attraktion-bas
local function skapaAttraktionBas(namn, position, storlek, färg)
    local bas = Instance.new("Part")
    bas.Name = namn .. "Bas"
    bas.Size = storlek
    bas.Position = position
    bas.Color = färg
    bas.Anchored = true
    bas.Parent = workspace
    
    -- Skylt
    local skylt = Instance.new("Part")
    skylt.Size = Vector3.new(4, 2, 0.2)
    skylt.Position = position + Vector3.new(0, storlek.Y/2 + 2, storlek.Z/2 + 1)
    skylt.Color = Color3.new(1, 1, 1)
    skylt.Anchored = true
    skylt.Parent = workspace
    
    local surfaceGui = Instance.new("SurfaceGui")
    surfaceGui.Parent = skylt
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(1, 0, 1, 0)
    text.BackgroundTransparency = 1
    text.Text = namn
    text.TextColor3 = Color3.new(0, 0, 0)
    text.TextScaled = true
    text.Font = Enum.Font.SourceSansBold
    text.Parent = surfaceGui
    
    return bas, skylt
end

-- 1. KARUSELL
print("🎠 Skapar karusell...")

local karusellBas, karusellSkylt = skapaAttraktionBas("🎠 KARUSELL", Vector3.new(-20, 1, 0), Vector3.new(12, 2, 12), Color3.new(1, 0.8, 0.8))

-- Karusell-centrum
local karusellCentrum = Instance.new("Part")
karusellCentrum.Size = Vector3.new(2, 8, 2)
karusellCentrum.Position = Vector3.new(-20, 6, 0)
karusellCentrum.Color = Color3.new(1, 1, 0)
karusellCentrum.Shape = Enum.PartType.Cylinder
karusellCentrum.Anchored = true
karusellCentrum.Parent = workspace

-- Karusell-hästar
local hästar = {}
for i = 1, 6 do
    local vinkel = (i - 1) * (360 / 6)
    local radians = math.rad(vinkel)
    local x = -20 + math.cos(radians) * 4
    local z = 0 + math.sin(radians) * 4
    
    local häst = Instance.new("Part")
    häst.Size = Vector3.new(1, 2, 2)
    häst.Position = Vector3.new(x, 4, z)
    häst.Color = Color3.new(0.8, 0.6, 0.4)
    häst.Anchored = true
    häst.Parent = workspace
    
    table.insert(hästar, {part = häst, originalPos = Vector3.new(x, 4, z), vinkel = vinkel})
end

-- Karusell-rotation
local karusellKör = false
spawn(function()
    while true do
        if karusellKör then
            for _, häst in pairs(hästar) do
                häst.vinkel = häst.vinkel + 2
                local radians = math.rad(häst.vinkel)
                local x = -20 + math.cos(radians) * 4
                local z = 0 + math.sin(radians) * 4
                häst.part.Position = Vector3.new(x, häst.part.Position.Y, z)
            end
        end
        wait(0.1)
    end
end)

-- Karusell-kontroll
local karusellKnapp = Instance.new("Part")
karusellKnapp.Size = Vector3.new(2, 1, 2)
karusellKnapp.Position = Vector3.new(-15, 2, 0)
karusellKnapp.Color = Color3.new(0, 1, 0)
karusellKnapp.Anchored = true
karusellKnapp.Parent = workspace

local karusellClickDetector = Instance.new("ClickDetector")
karusellClickDetector.Parent = karusellKnapp

karusellClickDetector.MouseClick:Connect(function(spelare)
    if not karusellKör then
        karusellKör = true
        karusellKnapp.Color = Color3.new(1, 0, 0)
        
        local message = Instance.new("Message")
        message.Text = "🎠 Karusellen startar!"
        message.Parent = workspace
        wait(2)
        message:Destroy()
        
        -- Kör i 10 sekunder
        wait(10)
        
        karusellKör = false
        karusellKnapp.Color = Color3.new(0, 1, 0)
        
        -- Ge poäng till alla nära karusellen
        for _, player in pairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local avstånd = (player.Character.HumanoidRootPart.Position - karusellBas.Position).Magnitude
                if avstånd < 15 then
                    if not besökarePoäng[player.Name] then
                        besökarePoäng[player.Name] = 0
                    end
                    besökarePoäng[player.Name] = besökarePoäng[player.Name] + 5
                    print(player.Name .. " fick 5 poäng från karusellen!")
                end
            end
        end
    end
end)

-- 2. BERG-OCH-DALBANA
print("🎢 Skapar berg-och-dalbana...")

local dalbanaBas, dalbanaSkylt = skapaAttraktionBas("🎢 BERG-OCH-DALBANA", Vector3.new(20, 1, 0), Vector3.new(15, 2, 8), Color3.new(0.8, 0.8, 1))

-- Skapa räls
local rälsPunkter = {
    Vector3.new(15, 3, 0),
    Vector3.new(18, 8, 0),
    Vector3.new(22, 12, 0),
    Vector3.new(25, 8, 0),
    Vector3.new(28, 3, 0),
    Vector3.new(25, 5, 0),
    Vector3.new(22, 3, 0),
    Vector3.new(18, 5, 0)
}

for i = 1, #rälsPunkter - 1 do
    local start = rälsPunkter[i]
    local slut = rälsPunkter[i + 1]
    local mitt = (start + slut) / 2
    local längd = (slut - start).Magnitude
    
    local räls = Instance.new("Part")
    räls.Size = Vector3.new(0.5, 0.5, längd)
    räls.Position = mitt
    räls.Color = Color3.new(0.4, 0.4, 0.4)
    räls.Anchored = true
    räls.Parent = workspace
    
    -- Rotera rälsen
    räls.CFrame = CFrame.lookAt(mitt, slut)
end

-- Dalbana-vagn
local vagn = Instance.new("Part")
vagn.Size = Vector3.new(2, 1, 3)
vagn.Position = rälsPunkter[1]
vagn.Color = Color3.new(1, 0, 0)
vagn.Anchored = true
vagn.Parent = workspace

-- Dalbana-åkning
local dalbanKör = false
local function körDalbana()
    if dalbanKör then return end
    dalbanKör = true
    
    local message = Instance.new("Message")
    message.Text = "🎢 Berg-och-dalbanan startar!"
    message.Parent = workspace
    wait(2)
    message:Destroy()
    
    -- Animera vagnen längs banan
    for i = 1, #rälsPunkter do
        local tween = TweenService:Create(
            vagn,
            TweenInfo.new(1, Enum.EasingStyle.Sine),
            {Position = rälsPunkter[i]}
        )
        tween:Play()
        tween.Completed:Wait()
    end
    
    dalbanKör = false
    
    -- Ge poäng
    for _, player in pairs(Players:GetPlayers()) do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local avstånd = (player.Character.HumanoidRootPart.Position - dalbanaBas.Position).Magnitude
            if avstånd < 20 then
                if not besökarePoäng[player.Name] then
                    besökarePoäng[player.Name] = 0
                end
                besökarePoäng[player.Name] = besökarePoäng[player.Name] + 10
                print(player.Name .. " fick 10 poäng från berg-och-dalbanan!")
            end
        end
    end
end

local dalbanaKnapp = Instance.new("Part")
dalbanaKnapp.Size = Vector3.new(2, 1, 2)
dalbanaKnapp.Position = Vector3.new(15, 2, -5)
dalbanaKnapp.Color = Color3.new(0, 1, 0)
dalbanaKnapp.Anchored = true
dalbanaKnapp.Parent = workspace

local dalbanaClickDetector = Instance.new("ClickDetector")
dalbanaClickDetector.Parent = dalbanaKnapp

dalbanaClickDetector.MouseClick:Connect(körDalbana)

-- 3. PARISERHJUL
print("🎡 Skapar pariserhjul...")

local hjulBas, hjulSkylt = skapaAttraktionBas("🎡 PARISERHJUL", Vector3.new(0, 1, 30), Vector3.new(8, 2, 8), Color3.new(1, 1, 0.8))

-- Hjul-struktur
local hjulCentrum = Instance.new("Part")
hjulCentrum.Size = Vector3.new(1, 1, 1)
hjulCentrum.Position = Vector3.new(0, 15, 30)
hjulCentrum.Color = Color3.new(0.5, 0.5, 0.5)
hjulCentrum.Shape = Enum.PartType.Ball
hjulCentrum.Anchored = true
hjulCentrum.Parent = workspace

-- Hjul-gondoler
local gondoler = {}
for i = 1, 8 do
    local vinkel = (i - 1) * (360 / 8)
    local radians = math.rad(vinkel)
    local x = 0 + math.cos(radians) * 10
    local y = 15 + math.sin(radians) * 10
    
    local gondol = Instance.new("Part")
    gondol.Size = Vector3.new(2, 1, 2)
    gondol.Position = Vector3.new(x, y, 30)
    gondol.Color = Color3.new(0.2, 0.8, 0.2)
    gondol.Anchored = true
    gondol.Parent = workspace
    
    table.insert(gondoler, {part = gondol, vinkel = vinkel})
end

-- Pariserhjul-rotation
local hjulKör = false
spawn(function()
    while true do
        if hjulKör then
            for _, gondol in pairs(gondoler) do
                gondol.vinkel = gondol.vinkel + 1
                local radians = math.rad(gondol.vinkel)
                local x = 0 + math.cos(radians) * 10
                local y = 15 + math.sin(radians) * 10
                gondol.part.Position = Vector3.new(x, y, 30)
            end
        end
        wait(0.1)
    end
end)

local hjulKnapp = Instance.new("Part")
hjulKnapp.Size = Vector3.new(2, 1, 2)
hjulKnapp.Position = Vector3.new(0, 2, 25)
hjulKnapp.Color = Color3.new(0, 1, 0)
hjulKnapp.Anchored = true
hjulKnapp.Parent = workspace

local hjulClickDetector = Instance.new("ClickDetector")
hjulClickDetector.Parent = hjulKnapp

hjulClickDetector.MouseClick:Connect(function(spelare)
    if not hjulKör then
        hjulKör = true
        hjulKnapp.Color = Color3.new(1, 0, 0)
        
        local message = Instance.new("Message")
        message.Text = "🎡 Pariserhjulet startar!"
        message.Parent = workspace
        wait(2)
        message:Destroy()
        
        -- Kör i 15 sekunder
        wait(15)
        
        hjulKör = false
        hjulKnapp.Color = Color3.new(0, 1, 0)
        
        -- Ge poäng
        for _, player in pairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local avstånd = (player.Character.HumanoidRootPart.Position - hjulBas.Position).Magnitude
                if avstånd < 15 then
                    if not besökarePoäng[player.Name] then
                        besökarePoäng[player.Name] = 0
                    end
                    besökarePoäng[player.Name] = besökarePoäng[player.Name] + 8
                    print(player.Name .. " fick 8 poäng från pariserhjulet!")
                end
            end
        end
    end
end)

-- Poäng-display för parken
local parkPoängDisplay = Instance.new("Part")
parkPoängDisplay.Size = Vector3.new(12, 6, 1)
parkPoängDisplay.Position = Vector3.new(0, 25, -15)
parkPoängDisplay.Color = Color3.new(0, 0, 0)
parkPoängDisplay.Anchored = true
parkPoängDisplay.Parent = workspace

local parkSurfaceGui = Instance.new("SurfaceGui")
parkSurfaceGui.Parent = parkPoängDisplay

local parkPoängText = Instance.new("TextLabel")
parkPoängText.Size = UDim2.new(1, 0, 1, 0)
parkPoängText.BackgroundTransparency = 1
parkPoängText.Text = "🎪 NÖJESPARK POÄNG"
parkPoängText.TextColor3 = Color3.new(1, 1, 1)
parkPoängText.TextScaled = true
parkPoängText.Font = Enum.Font.SourceSansBold
parkPoängText.Parent = parkSurfaceGui

-- Uppdatera poäng-display
spawn(function()
    while true do
        local text = "🎪 NÖJESPARK POÄNG\n\n"
        
        local sortedBesökare = {}
        for namn, poäng in pairs(besökarePoäng) do
            table.insert(sortedBesökare
, {namn = namn, poäng = poäng})
        end
        
        table.sort(sortedBesökare, function(a, b) return a.poäng > b.poäng end)
        
        for i = 1, math.min(5, #sortedBesökare) do
            local besökare = sortedBesökare[i]
            text = text .. i .. ". " .. besökare.namn .. ": " .. besökare.poäng .. "p\n"
        end
        
        parkPoängText.Text = text
        wait(2)
    end
end)

print("🎪 Nöjesparkens attraktioner är redo!")
print("🎠 Karusell - 5 poäng")
print("🎢 Berg-och-dalbana - 10 poäng") 
print("🎡 Pariserhjul - 8 poäng")
```

## 🎯 Projekt 3: Multiplayer Quiz-spel

Ett avancerat quiz-spel för flera spelare:

```lua
-- === MULTIPLAYER QUIZ-SPEL ===

local Players = game:GetService("Players")

-- Quiz-variabler
local quizAktivt = false
local nuvarandeFråga = 1
local spelareSvar = {}
local spelarPoäng = {}
local frågaTid = 15  -- 15 sekunder per fråga

-- Frågor och svar
local frågor = {
    {
        fråga = "Vad heter Roblox programmeringsspråk?",
        alternativ = {"LUA", "Python", "JavaScript", "C++"},
        rätt = 1
    },
    {
        fråga = "Vilken färg får du om du blandar röd och blå?",
        alternativ = {"Grön", "Gul", "Lila", "Orange"},
        rätt = 3
    },
    {
        fråga = "Hur många sidor har en kub?",
        alternativ = {"4", "6", "8", "12"},
        rätt = 2
    },
    {
        fråga = "Vad används 'print()' till i LUA?",
        alternativ = {"Skriva ut text", "Skapa objekt", "Spela ljud", "Ändra färg"},
        rätt = 1
    },
    {
        fråga = "Vilken Vector3 skapar en kub med storlek 5x5x5?",
        alternativ = {"Vector3.new(5,5,5)", "Vector3.new(1,1,1)", "Vector3.new(10,10,10)", "Vector3.new(2,2,2)"},
        rätt = 1
    }
}

-- Skapa quiz-scen
local quizScen = Instance.new("Part")
quizScen.Size = Vector3.new(20, 1, 15)
quizScen.Position = Vector3.new(0, 0, 0)
quizScen.Color = Color3.new(0.2, 0.2, 0.8)
quizScen.Anchored = true
quizScen.Parent = workspace

-- Skapa fråge-display
local frågaDisplay = Instance.new("Part")
frågaDisplay.Size = Vector3.new(18, 8, 1)
frågaDisplay.Position = Vector3.new(0, 10, -8)
frågaDisplay.Color = Color3.new(0, 0, 0)
frågaDisplay.Anchored = true
frågaDisplay.Parent = workspace

local frågaSurfaceGui = Instance.new("SurfaceGui")
frågaSurfaceGui.Parent = frågaDisplay

local frågaText = Instance.new("TextLabel")
frågaText.Size = UDim2.new(1, 0, 1, 0)
frågaText.BackgroundTransparency = 1
frågaText.Text = "🧠 QUIZ-SPEL\nVäntar på spelare..."
frågaText.TextColor3 = Color3.new(1, 1, 1)
frågaText.TextScaled = true
frågaText.Font = Enum.Font.SourceSansBold
frågaText.Parent = frågaSurfaceGui

-- Skapa svarsalternativ
local svarKnappar = {}
for i = 1, 4 do
    local knapp = Instance.new("Part")
    knapp.Size = Vector3.new(4, 2, 1)
    knapp.Position = Vector3.new(-7.5 + (i-1) * 5, 3, 0)
    knapp.Color = Color3.new(0.3, 0.3, 0.3)
    knapp.Anchored = true
    knapp.Parent = workspace
    
    local surfaceGui = Instance.new("SurfaceGui")
    surfaceGui.Parent = knapp
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(1, 0, 1, 0)
    text.BackgroundTransparency = 1
    text.Text = "Alternativ " .. i
    text.TextColor3 = Color3.new(1, 1, 1)
    text.TextScaled = true
    text.Font = Enum.Font.SourceSansBold
    text.Parent = surfaceGui
    
    local clickDetector = Instance.new("ClickDetector")
    clickDetector.Parent = knapp
    
    -- Svar-funktion
    clickDetector.MouseClick:Connect(function(spelare)
        if not quizAktivt then return end
        
        local spelarNamn = spelare.Name
        if spelareSvar[spelarNamn] then return end  -- Redan svarat
        
        spelareSvar[spelarNamn] = i
        print(spelarNamn .. " svarade: " .. i)
        
        -- Ändra knappens färg för spelaren
        knapp.Color = Color3.new(1, 1, 0)  -- Gul
        wait(0.5)
        knapp.Color = Color3.new(0.3, 0.3, 0.3)  -- Tillbaka till grå
    end)
    
    svarKnappar[i] = {part = knapp, text = text}
end

-- Funktion för att visa fråga
local function visaFråga(frågaNummer)
    local fråga = frågor[frågaNummer]
    
    frågaText.Text = "Fråga " .. frågaNummer .. "/" .. #frågor .. "\n\n" .. fråga.fråga
    
    for i = 1, 4 do
        svarKnappar[i].text.Text = string.char(64 + i) .. ". " .. fråga.alternativ[i]
        svarKnappar[i].part.Color = Color3.new(0.3, 0.3, 0.3)
    end
end

-- Funktion för att rätta svar
local function rättaSvar()
    local rätt = frågor[nuvarandeFråga].rätt
    
    -- Visa rätt svar
    svarKnappar[rätt].part.Color = Color3.new(0, 1, 0)  -- Grön för rätt
    
    -- Visa fel svar
    for i = 1, 4 do
        if i ~= rätt then
            svarKnappar[i].part.Color = Color3.new(1, 0, 0)  -- Röd för fel
        end
    end
    
    -- Ge poäng till spelare som svarade rätt
    for spelarNamn, svar in pairs(spelareSvar) do
        if svar == rätt then
            if not spelarPoäng[spelarNamn] then
                spelarPoäng[spelarNamn] = 0
            end
            spelarPoäng[spelarNamn] = spelarPoäng[spelarNamn] + 10
            print(spelarNamn .. " svarade rätt! +10 poäng")
        end
    end
    
    -- Visa resultat
    local resultatText = "Rätt svar: " .. string.char(64 + rätt) .. "\n\n"
    
    local sortedSpelare = {}
    for namn, poäng in pairs(spelarPoäng) do
        table.insert(sortedSpelare, {namn = namn, poäng = poäng})
    end
    table.sort(sortedSpelare, function(a, b) return a.poäng > b.poäng end)
    
    resultatText = resultatText .. "POÄNGSTÄLLNING:\n"
    for i = 1, math.min(3, #sortedSpelare) do
        local spelare = sortedSpelare[i]
        resultatText = resultatText .. i .. ". " .. spelare.namn .. ": " .. spelare.poäng .. "p\n"
    end
    
    frågaText.Text = resultatText
end

-- Funktion för att starta quiz
local function startaQuiz()
    if quizAktivt then return end
    
    quizAktivt = true
    nuvarandeFråga = 1
    spelarPoäng = {}
    
    local message = Instance.new("Message")
    message.Text = "🧠 Quiz startar om 3 sekunder!"
    message.Parent = workspace
    wait(3)
    message:Destroy()
    
    -- Gå igenom alla frågor
    for frågaNummer = 1, #frågor do
        nuvarandeFråga = frågaNummer
        spelareSvar = {}
        
        visaFråga(frågaNummer)
        
        -- Timer för frågan
        for tid = frågaTid, 1, -1 do
            frågaText.Text = "Fråga " .. frågaNummer .. "/" .. #frågor .. " - Tid: " .. tid .. "s\n\n" .. frågor[frågaNummer].fråga
            wait(1)
        end
        
        -- Rätta svaren
        rättaSvar()
        wait(5)  -- Visa resultat i 5 sekunder
    end
    
    -- Slutresultat
    local slutText = "🏆 QUIZ SLUT!\n\n"
    
    local sortedSpelare = {}
    for namn, poäng in pairs(spelarPoäng) do
        table.insert(sortedSpelare, {namn = namn, poäng = poäng})
    end
    table.sort(sortedSpelare, function(a, b) return a.poäng > b.poäng end)
    
    if #sortedSpelare > 0 then
        slutText = slutText .. "🥇 VINNARE: " .. sortedSpelare[1].namn .. " med " .. sortedSpelare[1].poäng .. " poäng!\n\n"
        slutText = slutText .. "SLUTSTÄLLNING:\n"
        for i = 1, #sortedSpelare do
            local spelare = sortedSpelare[i]
            slutText = slutText .. i .. ". " .. spelare.namn .. ": " .. spelare.poäng .. "p\n"
        end
    else
        slutText = slutText .. "Inga spelare deltog!"
    end
    
    frågaText.Text = slutText
    
    local slutMessage = Instance.new("Message")
    slutMessage.Text = "🏆 Quiz avslutat! " .. (sortedSpelare[1] and sortedSpelare[1].namn .. " vann!" or "")
    slutMessage.Parent = workspace
    wait(10)
    slutMessage:Destroy()
    
    quizAktivt = false
    
    -- Återställ display
    frågaText.Text = "🧠 QUIZ-SPEL\nKlicka på start-knappen för att börja!"
    for i = 1, 4 do
        svarKnappar[i].part.Color = Color3.new(0.3, 0.3, 0.3)
        svarKnappar[i].text.Text = "Alternativ " .. i
    end
end

-- Start-knapp
local startKnapp = Instance.new("Part")
startKnapp.Size = Vector3.new(4, 2, 2)
startKnapp.Position = Vector3.new(0, 2, 5)
startKnapp.Color = Color3.new(0, 1, 0)
startKnapp.Anchored = true
startKnapp.Parent = workspace

local startSurfaceGui = Instance.new("SurfaceGui")
startSurfaceGui.Parent = startKnapp

local startText = Instance.new("TextLabel")
startText.Size = UDim2.new(1, 0, 1, 0)
startText.BackgroundTransparency = 1
startText.Text = "START\nQUIZ"
startText.TextColor3 = Color3.new(1, 1, 1)
startText.TextScaled = true
startText.Font = Enum.Font.SourceSansBold
startText.Parent = startSurfaceGui

local startClickDetector = Instance.new("ClickDetector")
startClickDetector.Parent = startKnapp

startClickDetector.MouseClick:Connect(startaQuiz)

print("🧠 Quiz-spel skapat!")
print("🎯 Klicka på START för att börja quizet!")
```

## 🎉 Sammanfattning

Du har nu skapat tre avancerade projekt:

- ✅ **Slott-utforskare** - Äventyrsspel med pussel och utforskning
- ✅ **Interaktiv nöjespark** - Animerade attraktioner med poängsystem  
- ✅ **Multiplayer Quiz-spel** - Kunskapstävling för flera spelare

Dessa projekt visar hur du kan:
- Kombinera flera tekniker i samma projekt
- Skapa komplexa interaktioner
- Hantera flera spelare samtidigt
- Använda animationer och effekter
- Bygga stora, sammanhängande upplevelser

## 🚀 Vad kommer härnäst?

I nästa avsnitt hittar du **resurser och hjälp** för att fortsätta din programmeringsresa!

---

**Nästa:** [Resurser](../resurser/ordlista.md)

**Föregående:** [Kapitel 7: Enkla spel](../07-enkla-spel/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)