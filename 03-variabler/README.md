# 📦 Kapitel 3: Variabler och datatyper

Variabler är som magiska lådor där du kan förvara information! I detta kapitel lär du dig hur du använder dessa lådor för att göra dina spel smartare och roligare.

## 🎁 Vad är en variabel?

En variabel är som en låda med en etikett där du kan förvara saker:
- **Lådan:** Platsen i datorns minne
- **Etiketten:** Namnet på variabeln
- **Innehållet:** Värdet (text, nummer, etc.)

```lua
local minLåda = "Här är mitt innehåll!"
```

## 🏷️ Olika typer av lådor (datatyper)

### 📝 Text (String)
För att förvara ord och meningar:

```lua
local spelarNamn = "Anna"
local välkomstText = "Hej och välkommen!"
local roligMening = "Jag älskar att programmera! 🎮"

print(spelarNamn)  -- Skriver: Anna
print(välkomstText .. " " .. spelarNamn)  -- Skriver: Hej och välkommen! Anna
```

### 🔢 Nummer (Number)
För att förvara siffror:

```lua
local ålder = 10
local poäng = 1500
local hastighet = 16.5

print("Du är " .. ålder .. " år gammal")
print("Dina poäng: " .. poäng)
```

### ✅ Sant eller falskt (Boolean)
För ja/nej-frågor:

```lua
local harNyckel = true
local ärGameOver = false

if harNyckel then
    print("Du kan öppna dörren!")
else
    print("Du behöver hitta nyckeln först")
end
```

## 🎮 Praktisk övning: Skapa en spelarkaraktär

Låt oss skapa en komplett spelarkaraktär med variabler:

```lua
-- Spelarinformation
local spelarNamn = "SuperHjälte"
local nivå = 1
local hälsa = 100
local mana = 50
local harSvärd = true
local harMagi = false

-- Visa spelarinformation
print("=== SPELARSTATUS ===")
print("Namn: " .. spelarNamn)
print("Nivå: " .. nivå)
print("Hälsa: " .. hälsa .. "/100")
print("Mana: " .. mana .. "/100")

if harSvärd then
    print("⚔️ Du har ett svärd!")
end

if harMagi then
    print("🔮 Du kan använda magi!")
else
    print("❌ Du kan inte använda magi än")
end
```

## 🔄 Ändra värden i variabler

Variabler kan ändras under spelets gång:

```lua
local poäng = 0
print("Startpoäng: " .. poäng)

-- Spelaren samlar mynt
poäng = poäng + 10
print("Efter mynt: " .. poäng)

-- Spelaren besegrar en fiende
poäng = poäng + 50
print("Efter fiende: " .. poäng)

-- Spelaren förlorar poäng
poäng = poäng - 5
print("Slutpoäng: " .. poäng)
```

## 🎯 Rolig övning: Enkel räknare

Skapa en räknare som visar meddelanden:

```lua
local räknare = 0

-- Räkna upp 5 gånger
for i = 1, 5 do
    räknare = räknare + 1
    
    local message = Instance.new("Message")
    message.Text = "Räknare: " .. räknare
    message.Parent = workspace
    
    wait(1)
    message:Destroy()
end

print("Räknaren nådde: " .. räknare)
```

## 🎨 Kreativ övning: Färgväxlare

Låt oss skapa något som ändrar färg på en del:

```lua
-- Skapa en del att ändra färg på
local del = Instance.new("Part")
del.Size = Vector3.new(4, 1, 4)
del.Position = Vector3.new(0, 5, 0)
del.Parent = workspace

-- Färgvariabler
local färgNummer = 1
local färger = {
    Color3.new(1, 0, 0),  -- Röd
    Color3.new(0, 1, 0),  -- Grön
    Color3.new(0, 0, 1),  -- Blå
    Color3.new(1, 1, 0),  -- Gul
    Color3.new(1, 0, 1)   -- Magenta
}

-- Ändra färg var 2:a sekund
for i = 1, 10 do
    del.Color = färger[färgNummer]
    print("Ändrade till färg nummer: " .. färgNummer)
    
    färgNummer = färgNummer + 1
    if färgNummer > 5 then
        färgNummer = 1  -- Börja om från början
    end
    
    wait(2)
end
```

## 🧮 Matematik med variabler

Du kan göra matematik med nummer-variabler:

```lua
local tal1 = 15
local tal2 = 7

local summa = tal1 + tal2        -- Addition
local skillnad = tal1 - tal2     -- Subtraktion
local produkt = tal1 * tal2      -- Multiplikation
local kvot = tal1 / tal2         -- Division

print("15 + 7 = " .. summa)      -- 22
print("15 - 7 = " .. skillnad)   -- 8
print("15 * 7 = " .. produkt)    -- 105
print("15 / 7 = " .. kvot)       -- 2.14...
```

## 🎪 Utmaning: Skapa ett enkelt spel

Prova att skapa detta enkla gissningsspel:

```lua
-- Hemligt nummer (mellan 1-10)
local hemligtNummer = 7
local spelarGissning = 5  -- Ändra detta för att testa!

print("Gissa vilket nummer jag tänker på (1-10)")
print("Du gissade: " .. spelarGissning)

if spelarGissning == hemligtNummer then
    print("🎉 Rätt! Du vann!")
    local vinnarMeddelande = Instance.new("Message")
    vinnarMeddelande.Text = "GRATTIS! Du gissade rätt!"
    vinnarMeddelande.Parent = workspace
    wait(3)
    vinnarMeddelande:Destroy()
elseif spelarGissning < hemligtNummer then
    print("📈 För lågt! Gissa högre!")
else
    print("📉 För högt! Gissa lägre!")
end

print("Det hemliga numret var: " .. hemligtNummer)
```

## 🔧 Användbara tips

### Namngivning av variabler
```lua
-- BRA namn (tydliga och beskrivande)
local spelarPoäng = 100
local ärDörrenÖppen = false
local maxHastighet = 50

-- DÅLIGA namn (otydliga)
local x = 100
local b = false
local s = 50
```

### Lokala vs globala variabler
```lua
-- LOKAL variabel (rekommenderas)
local minVariabel = "Bara synlig i detta script"

-- GLOBAL variabel (undvik om möjligt)
globalVariabel = "Synlig överallt"
```

## 🎉 Sammanfattning

Nu kan du:
- ✅ Skapa variabler för text, nummer och sant/falskt
- ✅ Ändra värden i variabler
- ✅ Använda variabler i meddelanden
- ✅ Göra matematik med variabler
- ✅ Jämföra variabler med if-satser

## 🚀 Vad kommer härnäst?

I nästa kapitel lär vi oss om **funktioner** - sätt att organisera vår kod i återanvändbara block!

---

**Nästa:** [Kapitel 4: Funktioner och events](../04-funktioner/README.md)

**Föregående:** [Kapitel 2: Ditt första script](../02-forsta-script/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)