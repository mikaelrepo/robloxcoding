# 🐛 Vanliga fel och lösningar

Alla programmerare stöter på fel! Här är de vanligaste felen i Roblox LUA och hur du fixar dem.

## 🚨 Syntax-fel (Stavfel i koden)

### Fel: "unexpected symbol near..."

**Vad det betyder:** Du har skrivit något som LUA inte förstår.

**Vanliga orsaker:**
```lua
-- PROBLEM: Glömt citattecken
print(Hej världen!)  -- FEL!

-- LÖSNING:
print("Hej världen!")  -- RÄTT!

-- PROBLEM: Glömt komma
local färger = {"röd" "grön" "blå"}  -- FEL!

-- LÖSNING:
local färger = {"röd", "grön", "blå"}  -- RÄTT!
```

### Fel: "')' expected near..."

**Vad det betyder:** Du har glömt stänga en parentes.

```lua
-- PROBLEM: Glömt stänga parentes
print("Hej världen!"  -- FEL!

-- LÖSNING:
print("Hej världen!")  -- RÄTT!

-- PROBLEM: För många eller för få parenteser
if (spelarPoäng > 100 then  -- FEL!

-- LÖSNING:
if spelarPoäng > 100 then  -- RÄTT!
-- eller
if (spelarPoäng > 100) then  -- OCKSÅ RÄTT!
```

## 🔍 Runtime-fel (Fel när koden körs)

### Fel: "attempt to index nil"

**Vad det betyder:** Du försöker använda något som inte finns.

```lua
-- PROBLEM: Objektet finns inte
local minPart = workspace:FindFirstChild("FinnsInte")
minPart.Color = Color3.new(1, 0, 0)  -- FEL! minPart är nil

-- LÖSNING: Kolla om objektet finns först
local minPart = workspace:FindFirstChild("FinnsInte")
if minPart then
    minPart.Color = Color3.new(1, 0, 0)  -- RÄTT!
else
    print("Objektet finns inte!")
end
```

### Fel: "attempt to call a nil value"

**Vad det betyder:** Du försöker köra en funktion som inte finns.

```lua
-- PROBLEM: Stavfel i funktionsnamn
workspace:FindFirstChld("Part")  -- FEL! Stavfel

-- LÖSNING:
workspace:FindFirstChild("Part")  -- RÄTT!

-- PROBLEM: Glömt definiera funktionen
minFunktion()  -- FEL! Funktionen finns inte

-- LÖSNING: Definiera funktionen först
local function minFunktion()
    print("Nu fungerar det!")
end
minFunktion()  -- RÄTT!
```

### Fel: "attempt to perform arithmetic on..."

**Vad det betyder:** Du försöker göra matematik med något som inte är ett nummer.

```lua
-- PROBLEM: Försöker addera text
local resultat = "5" + 3  -- FEL!

-- LÖSNING: Konvertera till nummer
local resultat = tonumber("5") + 3  -- RÄTT!

-- PROBLEM: Variabeln är nil
local tal1 = nil
local resultat = tal1 + 5  -- FEL!

-- LÖSNING: Kolla att variabeln har ett värde
local tal1 = 10  -- Ge den ett värde
local resultat = tal1 + 5  -- RÄTT!
```

## 🎯 Logik-fel (Koden körs men gör fel sak)

### Problem: Inget händer när jag klickar

**Möjliga orsaker:**

1. **Glömt koppla eventet:**
```lua
-- PROBLEM: Skapade ClickDetector men glömt koppla funktionen
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = part

local function klickFunktion()
    print("Klickad!")
end
-- Glömt denna rad!

-- LÖSNING: Koppla funktionen
clickDetector.MouseClick:Connect(klickFunktion)
```

2. **ClickDetector har ingen Parent:**
```lua
-- PROBLEM: Glömt sätta Parent
local clickDetector = Instance.new("ClickDetector")
-- Glömt: clickDetector.Parent = part

-- LÖSNING:
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = part  -- VIKTIGT!
```

### Problem: Objektet syns inte

**Möjliga orsaker:**

1. **Glömt sätta Parent:**
```lua
-- PROBLEM:
local part = Instance.new("Part")
part.Size = Vector3.new(4, 4, 4)
-- Glömt: part.Parent = workspace

-- LÖSNING:
local part = Instance.new("Part")
part.Size = Vector3.new(4, 4, 4)
part.Parent = workspace  -- VIKTIGT!
```

2. **Objektet är genomskinligt:**
```lua
-- PROBLEM:
part.Transparency = 1  -- Helt genomskinligt!

-- LÖSNING:
part.Transparency = 0  -- Helt synligt
```

3. **Objektet är på fel position:**
```lua
-- PROBLEM: Objektet kan vara under marken eller långt borta
part.Position = Vector3.new(0, -100, 0)  -- Under marken!

-- LÖSNING: Sätt en synlig position
part.Position = Vector3.new(0, 5, 0)  -- Ovanför marken
```

### Problem: Spelare kan gå igenom objekt

```lua
-- PROBLEM:
part.CanCollide = false  -- Spelare går igenom

-- LÖSNING:
part.CanCollide = true  -- Spelare studsar på objektet
```

### Problem: Objektet faller ner

```lua
-- PROBLEM:
part.Anchored = false  -- Objektet påverkas av gravitation

-- LÖSNING:
part.Anchored = true  -- Objektet står stilla
```

## 🔧 Felsöknings-tips

### 1. Använd print() för att testa

```lua
-- Lägg till print() för att se vad som händer
local function klickFunktion(spelare)
    print("Funktionen körs!")  -- Testkod
    print("Spelare:", spelare.Name)  -- Testkod
    
    -- Din riktiga kod här
    spelare.Character:MoveTo(Vector3.new(0, 10, 0))
end
```

### 2. Kolla Output-fönstret

- Öppna **View → Output** i Roblox Studio
- Här visas alla felmeddelanden och print()-meddelanden
- Röda meddelanden = fel
- Vita meddelanden = print() eller information

### 3. Testa steg för steg

```lua
-- Istället för att skriva allt på en gång:
local part = Instance.new("Part")
part.Size = Vector3.new(4, 4, 4)
part.Position = Vector3.new(0, 5, 0)
part.Color = Color3.new(1, 0, 0)
part.Parent = workspace

-- Testa en rad i taget:
local part = Instance.new("Part")
print("Part skapad")

part.Size = Vector3.new(4, 4, 4)
print("Storlek satt")

part.Parent = workspace
print("Part placerad i workspace")
```

### 4. Kommentera ut kod

```lua
-- Om något inte fungerar, kommentera ut delar för att hitta problemet
local function klickFunktion()
    print("Klick!")
    
    -- part.Color = Color3.new(1, 0, 0)  -- Kommenterad ut för test
    -- part.Size = Vector3.new(8, 8, 8)  -- Kommenterad ut för test
    
    part.Position = Vector3.new(0, 10, 0)  -- Bara denna rad körs
end
```

## 📋 Felsöknings-checklista

När något inte fungerar, gå igenom denna lista:

### ✅ Grundläggande kontroller
- [ ] Har jag stavat allt rätt?
- [ ] Har jag alla parenteser, citattecken och komman?
- [ ] Har jag satt `Parent` på alla objekt?
- [ ] Finns det felmeddelanden i Output?

### ✅ Objekt-kontroller
- [ ] Är objektet synligt? (Transparency = 0)
- [ ] Är objektet på rätt position?
- [ ] Är objektet tillräckligt stort för att synas?
- [ ] Har objektet rätt färg?

### ✅ Event-kontroller
- [ ] Har jag skapat ClickDetector/TouchDetector?
- [ ] Har jag kopplat eventet med :Connect()?
- [ ] Är funktionen definierad innan jag använder den?

### ✅ Variabel-kontroller
- [ ] Har jag använt `local` för variabler?
- [ ] Har jag gett variablerna värden?
- [ ] Använder jag rätt variabelnamn?

## 🆘 När du fortfarande behöver hjälp

1. **Läs felmeddelandet noga** - Det berättar ofta exakt vad som är fel
2. **Sök på Roblox Developer Hub** - [developer.roblox.com](https://developer.roblox.com)
3. **Fråga på Roblox Developer Forum** - Andra utvecklare hjälper gärna
4. **Kolla YouTube-tutorials** - Många bra videor om Roblox programmering

## 💡 Förebyggande tips

- **Skriv kommentarer** - Förklara vad din kod gör
- **Använd tydliga variabelnamn** - `spelarPoäng` istället för `p`
- **Testa ofta** - Kör koden efter varje liten ändring
- **Spara ofta** - Ctrl+S är din vän!
- **Gör backup** - Kopiera viktiga scripts innan stora ändringar

---

**Tillbaka till:** [Huvudmeny](../README.md)