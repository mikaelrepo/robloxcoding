# 🎯 Kapitel 2: Ditt första script

Nu är det dags att skriva din allra första kod! I detta kapitel kommer du att lära dig grunderna och få se magi hända på skärmen.

## 🎪 Vad är ett script?

Ett script är som en lista med instruktioner som berättar för datorn vad den ska göra. Tänk på det som ett recept:
- **Recept:** "Blanda mjöl och ägg, baka i 30 minuter"
- **Script:** "Skriv ut 'Hej världen!', vänta 2 sekunder"

## 🚀 Din första kod: "Hej världen!"

Låt oss skriva vår första kod tillsammans!

### Steg 1: Skapa ett nytt script
1. Öppna Roblox Studio
2. Skapa ett nytt "Baseplate" projekt
3. I Explorer-panelen, högerklicka på "ServerScriptService"
4. Välj "Insert Object" → "Script"
5. Döp scriptet till "MittForstaScript"

### Steg 2: Skriv koden
Dubbelklicka på ditt script och skriv denna kod:

```lua
-- Detta är mitt första script!
print("Hej världen!")
print("Jag lär mig Roblox programmering!")
print("Det här är så kul! 🎉")
```

### Steg 3: Kör scriptet
1. Tryck på "Play" knappen (▶️) i Studio
2. Öppna "Output" fönstret (View → Output)
3. Se din text visas i Output!

## 🎨 Låt oss göra det roligare!

Nu ska vi skapa något som alla spelare kan se:

```lua
-- Skapa en välkomsttext i spelet
local message = Instance.new("Message")
message.Text = "Välkommen till mitt spel!"
message.Parent = workspace

-- Vänta 3 sekunder
wait(3)

-- Ta bort meddelandet
message:Destroy()

-- Skriv i Output
print("Meddelandet visades och försvann!")
```

## 🔍 Vad betyder koden?

Låt oss bryta ner vad varje del gör:

### Kommentarer (`--`)
```lua
-- Detta är en kommentar
```
- Kommentarer förklarar vad koden gör
- Datorn ignorerar dem
- Använd dem för att komma ihåg vad du tänkte!

### Print-funktionen
```lua
print("Hej!")
```
- Skriver text i Output-fönstret
- Bra för att testa och felsöka kod
- Endast du (utvecklaren) ser detta

### Skapa objekt
```lua
local message = Instance.new("Message")
```
- Skapar ett nytt objekt (i detta fall ett meddelande)
- `local` betyder att variabeln bara finns i detta script

### Sätta egenskaper
```lua
message.Text = "Min text här"
```
- Ändrar vad som står i meddelandet
- Olika objekt har olika egenskaper

### Wait-funktionen
```lua
wait(3)
```
- Pausar scriptet i 3 sekunder
- Användbart för att skapa timing

## 🎮 Rolig övning: Skapa en räknare

Prova denna kod som räknar från 1 till 5:

```lua
-- Räkna från 1 till 5
for i = 1, 5 do
    print("Räknar: " .. i)
    local message = Instance.new("Message")
    message.Text = "Nummer: " .. i
    message.Parent = workspace
    
    wait(1)  -- Vänta 1 sekund
    message:Destroy()
end

print("Räkningen är klar!")
```

## 🌟 Utmaning: Gör det till ditt eget!

Prova att ändra koden:
1. **Ändra texten** - Skriv ditt eget meddelande
2. **Ändra tiden** - Gör meddelandet längre eller kortare
3. **Ändra räkningen** - Räkna till 10 istället för 5
4. **Lägg till emojis** - Gör det roligare! 🎈🎊🎁

## 🐛 Vanliga fel och hur man fixar dem

### Fel 1: "attempt to index nil"
**Problem:** Du glömde skriva `local` eller stavade fel
```lua
-- FEL:
mesage.Text = "Hej"  -- stavfel!

-- RÄTT:
local message = Instance.new("Message")
message.Text = "Hej"
```

### Fel 2: Inget händer
**Problem:** Glömde sätta Parent
```lua
-- FEL:
local message = Instance.new("Message")
message.Text = "Hej"
-- Glömde: message.Parent = workspace

-- RÄTT:
local message = Instance.new("Message")
message.Text = "Hej"
message.Parent = workspace
```

## 🎉 Grattis!

Du har nu skrivit ditt första riktiga Roblox script! Du kan:
- ✅ Skriva kommentarer
- ✅ Använda print() för att testa kod
- ✅ Skapa objekt som spelare kan se
- ✅ Använda wait() för timing
- ✅ Fixa enkla fel

## 🎯 Vad kommer härnäst?

I nästa kapitel kommer vi att lära oss om **variabler** - sätt att komma ihåg information i våra spel!

---

**Nästa:** [Kapitel 3: Variabler och datatyper](../03-variabler/README.md)

**Föregående:** [Kapitel 1: Introduktion](../01-introduktion/README.md)

**Tillbaka till:** [Huvudmeny](../README.md)