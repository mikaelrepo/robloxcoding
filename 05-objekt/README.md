# 🏗️ Kapitel 5: Objekt och properties

Objekt är byggblocken i Roblox - allt från kuber och bollar till ljud och effekter! Properties är som inställningar som bestämmer hur objekten ser ut och beter sig.

## 🧱 Vad är objekt?

I Roblox är allt objekt:
- **Parts** - kuber, bollar, cylindrar
- **Models** - grupper av objekt
- **Scripts** - kod som styr saker
- **Sounds** - ljud och musik
- **Lights** - lampor och belysning

Tänk på objekt som LEGO-bitar som du kan sätta ihop!

## 🎛️ Vad är properties?

Properties är inställningar för objekt:
- **Size** - hur stor något är
- **Position** - var något finns
- **Color** - vilken färg något har
- **Transparency** - hur genomskinligt något är

```lua
-- Skapa ett objekt
local minKub = Instance.new("Part")

-- Ändra properties
minKub.Size = Vector3.new(4, 4, 4)        -- Storlek
minKub.Position = Vector3.new(0, 10, 0)   -- Position
minKub.Color = Color3.new(1, 0, 0)        -- Röd färg
minKub.Parent = workspace                 -- Placera i världen
```

## 📐 Storlek och position

### Size (storlek)
```lua
local kub = Instance.new("Part")

-- Vector3.new(bredd, höjd, djup)
kub.Size = Vector3.new(2, 4, 6)  -- Smal, hög, djup
kub.Size = Vector3.new(8, 1, 8)  -- Bred, platt, bred
kub.Size = Vector3.new(1, 1, 1)  -- Liten kub

kub.Parent = workspace
```

### Position (position)
```lua
local kub = Instance.new("Part")
kub.Size = Vector3.new(4, 4, 4)

-- Vector3.new(x, y, z)
-- x = höger/vänster, y = upp/ner, z = fram/bak
kub.Position = Vector3.new(0, 10, 0)   -- Mitt i luften
kub.Position = Vector3.new(10, 5, 0)   -- Till höger
kub.Position = Vector3.new(0, 5, 10)   -- Framåt

kub.Parent = workspace
```

## 🎨 Färger och utseende

### Color (färg)
```lua
local kub = Instance.new("Part")
kub.Size = Vector3.new(4, 4, 4)
kub.Position = Vector3.new(0, 5, 0)

-- Color3.new(röd, grön, blå) - värden mellan 0 och 1
kub.Color = Color3.new(1, 0, 0)      -- Röd
kub.Color = Color3.new(0, 1, 0)      -- Grön
kub.Color = Color3.new(0, 0, 1)      -- Blå
kub.Color = Color3.new(1, 1, 0)      -- Gul (röd + grön)
kub.Color = Color3.new(0.5, 0.5, 0.5) -- Grå

kub.Parent = workspace
```

### Transparency (genomskinlighet)
```lua
local kub = Instance.new("Part")
kub.Size = Vector3.new(4, 4, 4)
kub.Position = Vector3.new(0, 5, 0)
kub.Color = Color3.new(0, 0, 1)  -- Blå

-- 0 = helt synlig, 1 = helt genomskinlig
kub.Transparency = 0     -- Helt synlig
kub.Transparency = 0.5   -- Halvgenomskinlig
kub.Transparency = 0.9   -- Nästan osynlig

kub.Parent = workspace
```

## 🎮 Praktisk övning: Regnbågskuber

Låt oss skapa flera kuber med olika färger:

```lua
-- Funktion för att skapa färgad kub
local function skapaFärgadKub(position, färg, storlek)
    local kub = Instance.new("Part")
    kub.Size = storlek
    kub.Position = position
    kub.Color = färg
    kub.Parent = workspace
    return kub
end

-- Skapa regnbågskuber
local kuber = {}
kuber[1] = skapaFärgadKub(Vector3.new(-15, 5, 0), Color3.new(1, 0, 0), Vector3.new(3, 3, 3))  -- Röd
kuber[2] = skapaFärgadKub(Vector3.new(-10, 5, 0), Color3.new(1, 0.5, 0), Vector3.new(3, 3, 3))  -- Orange
kuber[3] = skapaFärgadKub(Vector3.new(-5, 5, 0), Color3.new(1, 1, 0), Vector3.new(3, 3, 3))   -- Gul
kuber[4] = skapaFärgadKub(Vector3.new(0, 5, 0), Color3.new(0, 1, 0), Vector3.new(3, 3, 3))    -- Grön
kuber[5] = skapaFärgadKub(Vector3.new(5, 5, 0), Color3.new(0, 0, 1), Vector3.new(3, 3, 3))    -- Blå
kuber[6] = skapaFärgadKub(Vector3.new(10, 5, 0), Color3.new(0.5, 0, 1), Vector3.new(3, 3, 3)) -- Lila

print("Skapade " .. #kuber .. " regnbågskuber! 🌈")
```

## 🔄 Animera properties

Vi kan ändra properties över tid för att skapa animationer:

```lua
-- Skapa en kub som växer och krymper
local kub = Instance.new("Part")
kub.Position = Vector3.new(0, 10, 0)
kub.Color = Color3.new(0, 1, 1)  -- Cyan
kub.Parent = workspace

-- Animationsloop
for i = 1, 20 do
    -- Växla mellan stor och liten
    if i % 2 == 0 then
        kub.Size = Vector3.new(6, 6, 6)  -- Stor
        kub.Transparency = 0.2
    else
        kub.Size = Vector3.new(2, 2, 2)  -- Liten
        kub.Transparency = 0.8
    end
    
    wait(0.5)
end
```

## 🎪 Roterande objekt

Låt oss få saker att rotera:

```lua
-- Skapa en roterande kub
local kub = Instance.new("Part")
kub.Size = Vector3.new(4, 4, 4)
kub.Position = Vector3.new(0, 8, 0)
kub.Color = Color3.new(1, 0, 1)  -- Magenta
kub.Parent = workspace

-- Lägg till BodyAngularVelocity för rotation
local rotation = Instance.new("BodyAngularVelocity")
rotation.AngularVelocity = Vector3.new(0, 5, 0)  -- Rotera runt Y-axeln
rotation.Parent = kub

print("Kuben roterar nu! 🌀")

-- Stoppa rotationen efter 10 sekunder
wait(10)
rotation:Destroy()
print("Rotationen stoppad!")
```

## 🎵 Ljud-objekt

Låt oss lägga till ljud:

```lua
-- Skapa en ljudkälla
local ljud = Instance.new("Sound")
ljud.SoundId = "rbxasset://sounds/electronicpingshort.wav"  -- Inbyggt ljud
ljud.Volume = 0.5  -- Halvt volym
ljud.Parent = workspace

-- Skapa en knapp för att spela ljudet
local ljudKnapp = Instance.new("Part")
ljudKnapp.Size = Vector3.new(4, 2, 1)
ljudKnapp.Position = Vector3.new(0, 5, -10)
ljudKnapp.Color = Color3.new(1, 1, 0)  -- Gul
ljudKnapp.Parent = workspace

local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = ljudKnapp

-- Funktion för att spela ljud
local function spelaLjud()
    ljud:Play()
    print("Spelar ljud! 🔊")
    
    -- Ändra knappens färg kort
    ljudKnapp.Color = Color3.new(0, 1, 0)  -- Grön
    wait(0.2)
    ljudKnapp.Color = Color3.new(1, 1, 0)  -- Tillbaka till gul
end

clickDetector.MouseClick:Connect(spelaLjud)
```

## 💡 Ljus-objekt

Skapa belysning:

```lua
-- Skapa en lampa
local lampa = Instance.new("Part")
lampa.Size = Vector3.new(2, 4, 2)
lampa.Position = Vector3.new(0, 15, 0)
lampa.Color = Color3.new(1, 1, 0.8)  -- Varm vit
lampa.Parent = workspace

-- Lägg till ljus
local ljus = Instance.new("PointLight")
ljus.Color = Color3.new(1, 1, 0.5)  -- Gul-vit
ljus.Brightness = 2
ljus.Range = 20  -- Hur långt ljuset når
ljus.Parent = lampa

-- Skapa en strömbrytare
local brytare = Instance.new("Part")
brytare.Size = Vector3.new(2, 1, 1)
brytare.Position = Vector3.new(5, 5, 0)
brytare.Color = Color3.new(0.8, 0.8, 0.8)  -- Grå
brytare.Parent = workspace

local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = brytare

-- Variabel för att hålla koll på om lampan är på
local lampaÄrPå = true

-- Funktion för att växla lampan
local function växlaLampa()
    if lampaÄrPå then
        ljus.Enabled = false
        brytare.Color = Color3.new(1, 0, 0)  -- Röd = av
        print("Lampan är avstängd 💡")
    else
        ljus.Enabled = true
        brytare.Color = Color3.new(0, 1, 0)  -- Grön = på
        print("Lampan är påslagen ✨")
    end
    
    lampaÄrPå = not lampaÄrPå  -- Växla värdet
end

clickDetector.MouseClick:Connect(växlaLampa)
```

## 🎯 Avancerad övning: Interaktiv konstutställning

Skapa en utställning med olika objekt:

```lua
-- Funktion för att skapa konstpjäs
local function skapaKonstpjäs(position, färg, form, namn)
    local objekt
    
    if form == "kub" then
        objekt = Instance.new("Part")
        objekt.Shape = Enum.PartType.Block
    elseif form == "boll" then
        objekt = Instance.new("Part")
        objekt.Shape = Enum.PartType.Ball
    elseif form == "cylinder" then
        objekt = Instance.new("Part")
        objekt.Shape = Enum.PartType.Cylinder
    end
    
    objekt.Size = Vector3.new(3, 3, 3)
    objekt.Position = position
    objekt.Color = färg
    objekt.Parent = workspace
    
    -- Lägg till click detector
    local clickDetector = Instance.new("ClickDetector")
    clickDetector.Parent = objekt
    
    -- Funktion när konstpjäsen klickas
    local function visaInfo()
        local message = Instance.new("Message")
        message.Text = "🎨 " .. namn .. " - Klicka för att se mer!"
        message.Parent = workspace
        
        -- Animera objektet
        local originalSize = objekt.Size
        objekt.Size = Vector3.new(4, 4, 4)
        wait(1)
        objekt.Size = originalSize
        
        message:Destroy()
    end
    
    clickDetector.MouseClick:Connect(visaInfo)
end

-- Skapa konstutställning
skapaKonstpjäs(Vector3.new(-10, 5, 0), Color3.new(1, 0, 0), "kub", "Den Röda Kuben")
skapaKonstpjäs(Vector3.new(0, 5, 0), Color3.new(0, 1, 0), "boll", "Den Gröna Sfären")
skapaKonstpjäs(Vector3.new(10, 5, 0), Color3.new(0, 0, 1), "cylinder", "Den Blå Cylindern")

print("Konstutställningen är öppen! Klicka på konstverken! 🎨")
```

## 🔧 Användbara tips

### Vanliga properties för Parts
```lua
local part = Instance.new("Part")

-- Utseende
part.Size = Vector3.new(4, 4, 4)
part.Position = Vector3.new(0, 5, 0)
part.Color = Color3.new(1, 0, 0)
part.Transparency = 0.5
part.Material = Enum.Material.Neon  -- Glödande material

-- Fysik
part.Anchored = true   -- Kan inte flyttas av fysik
part.CanCollide = false  -- Spelare kan gå igenom
```

### Hitta objekt
```lua
-- Hitta objekt i workspace
local minPart = workspace:FindFirstChild("MittObjekt")
if minPart then
    print("Hittade objektet!")
    minPart.Color = Color3.new(0, 1, 0)
end
```

## 🎉 Sammanfattning

Nu kan du:
- ✅ Skapa olika typer av objekt
- ✅ Ändra storlek, position och färg
- ✅ Använda transparency för genomskinlighet
- ✅ Skapa ljud och ljus-objekt
- ✅ Animera properties över tid
- ✅ Bygga interaktiva installationer

## 🚀 Vad kommer härnäst?

I nästa kapitel lär vi oss om **användarinteraktion** - hur spelarna kan styra och påverka dina skapelser!

---

**Nästa:** [Kapitel 6: Användarinteraktion](../06-interaktion/README.md)

**Föregående:** [Kapitel 4: Funktioner och events](../04-funktioner/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)