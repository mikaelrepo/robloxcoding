# 📚 Ordlista

Här hittar du förklaringar till alla viktiga ord och begrepp som används i Roblox LUA programmering.

## A

**Anchored** - En egenskap som gör att objekt inte kan flyttas av fysik. Använd `part.Anchored = true` för att låsa fast objekt.

**API** - Application Programming Interface. Roblox API är alla funktioner och tjänster som Roblox tillhandahåller.

**Array** - En lista med värden. I LUA kallas det ofta "table". Exempel: `{1, 2, 3, "hej"}`

## B

**Boolean** - En datatyp som bara kan vara `true` (sant) eller `false` (falskt).

**Baseplate** - Den grundläggande plattan som finns i nya Roblox Studio projekt.

## C

**CanCollide** - Egenskap som bestämmer om spelare kan gå igenom objekt. `part.CanCollide = false` låter spelare gå igenom.

**ClickDetector** - Ett objekt som upptäcker när spelare klickar på något.

**Color3** - Datatyp för färger. Använd `Color3.new(röd, grön, blå)` med värden mellan 0 och 1.

**Comment** - Kommentar i kod som börjar med `--`. Datorn ignorerar kommentarer.

**CFrame** - Coordinate Frame. Beskriver position och rotation av objekt i 3D-rymden.

## D

**Datatyp** - Typ av information som en variabel kan innehålla (text, nummer, boolean, etc.).

**Destroy()** - Funktion som tar bort objekt permanent. Exempel: `part:Destroy()`

## E

**Event** - En händelse som inträffar, som när någon klickar eller rör vid något.

**Explorer** - Panelen i Roblox Studio som visar alla objekt i spelet.

## F

**Function** - En grupp kod som kan köras flera gånger. Skapas med `function` nyckelordet.

**FindFirstChild()** - Funktion för att hitta objekt. Exempel: `workspace:FindFirstChild("Part")`

## G

**GUI** - Graphical User Interface. Knappar och menyer som visas på spelarens skärm.

**Game** - Referens till hela spelet. Används för att komma åt olika tjänster.

## H

**Humanoid** - Objekt som styr spelarkaraktärer och NPCs. Hanterar hälsa, rörelse, etc.

**HumanoidRootPart** - Huvuddelen av en karaktär som används för position och rörelse.

## I

**Instance** - Grundklassen för alla objekt i Roblox. `Instance.new()` skapar nya objekt.

**if-sats** - Kod som bara körs om ett villkor är sant. `if villkor then ... end`

## L

**Local** - Nyckelord som skapar lokala variabler. `local minVariabel = 5`

**LocalScript** - Script som körs på spelarens dator istället för servern.

**Loop** - Kod som upprepas. `for` och `while` är olika typer av loopar.

**LUA** - Programmeringsspråket som används i Roblox.

## M

**Material** - Egenskap som bestämmer hur ytan på objekt ser ut (metall, trä, neon, etc.).

**MoveTo()** - Funktion för att flytta karaktärer. `character:MoveTo(position)`

## N

**nil** - Värde som betyder "inget" eller "tomt".

**Number** - Datatyp för siffror (både heltal och decimaler).

## O

**Object** - Allt i Roblox är objekt (Parts, Scripts, Models, etc.).

**Output** - Fönster i Studio som visar meddelanden från `print()` och fel.

## P

**Parameter** - Information som skickas till en funktion. `function hej(namn)` - här är `namn` en parameter.

**Parent** - Egenskap som bestämmer var objekt placeras. `part.Parent = workspace`

**Part** - Grundläggande byggblock i Roblox (kuber, bollar, cylindrar).

**Players** - Tjänst som hanterar alla spelare i spelet.

**PointLight** - Typ av ljus som lyser åt alla håll från en punkt.

**Position** - Egenskap som bestämmer var objekt finns i 3D-rymden.

**print()** - Funktion som skriver text i Output-fönstret.

**Properties** - Egenskaper som objekt har (storlek, färg, position, etc.).

## R

**return** - Nyckelord som gör att funktioner skickar tillbaka värden.

**Roblox Studio** - Programmet där du skapar Roblox spel.

## S

**Script** - Fil som innehåller LUA-kod.

**ServerScriptService** - Plats där server-scripts placeras.

**Size** - Egenskap som bestämmer hur stora objekt är.

**String** - Datatyp för text. Skapas med citattecken: `"Hej världen!"`

**SurfaceGui** - GUI som placeras på ytan av objekt istället för på skärmen.

## T

**Table** - LUA:s version av listor/arrayer. `{1, 2, 3}` eller `{namn = "Anna", ålder = 10}`

**TextLabel** - GUI-objekt som visar text.

**TextButton** - GUI-objekt som är en klickbar knapp med text.

**Touched** - Event som utlöses när något rör vid ett objekt.

**Transparency** - Egenskap som bestämmer hur genomskinligt objekt är (0-1).

**TweenService** - Tjänst för att skapa mjuka animationer.

## U

**UserInputService** - Tjänst för att läsa tangentbord och mus-input.

## V

**Variable** - En "låda" som kan innehålla information. `local minVariabel = 5`

**Vector3** - Datatyp för 3D-positioner och storlekar. `Vector3.new(x, y, z)`

## W

**wait()** - Funktion som pausar koden i ett visst antal sekunder.

**workspace** - Platsen där alla synliga objekt i spelet finns.

**while** - Typ av loop som fortsätter så länge ett villkor är sant.

---

**Tillbaka till:** [Huvudmeny](../README.md)