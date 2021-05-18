## Waarom Coding Standards?
Het hebben van coding standards is een goede manier om ervoor te zorgen dat je codes overdraagbaar zijn, het zorgt voor consisency bij jezelf en maakt coderen overal een stuk makkelijker. Ook zorgt het ervoor dat je zelf minder snel errors krijgt en zorgt voor efficientie in het coderen.

## Belangrijke Coding Standards

**Wees constant in je variabelen**

Het consistent zijn in de namen van je variabelen is enorm belangrijk om errors te voorkomen. Zo is de standaard die we gebruiken om het eerste woord met en kleine letter te schrijven en de opeenvolgende woorden te schrijven met een hoofdletter.

```
var helloWorld = true // dit is de standaard
var helloWorldAgain = true // dit voldoet ook aan de standaard

var helloworld = false // dit voldoet niet aan de standaard (werkt wel, maar is niet fijn)
var HelloWold = false // dit voldoet ook niet aan de standaard
```

**Witruimte**

Het gebruik van witruimte in je code is een manier om de code goed te kunnen lezen, maar hier zitten ook standaarden aan! zo doen we een spatie tussen 2 functie argumenten en gebruiken we bij css 2 enters bij een style.

zo zien we dit niet graag:
```
function helloWorld(x,y); // :(

.classNaam {color:red;background:orange}
.classTwo {color: blue;background:red;}
```

Maar zien we liever:
```
function helloWorld(x, y); // :)

.classNaam {
    color:red;
    background:orange
}

.classTwo {
    color: blue;
    background:red;
}
```

**comments**

Ondanks dat je zelf je eigen code begrijpt wordt er verwacht dat je alsnog comments schrijft. Mocht iemand naar je code kijken of werk je in een project, dan verwachten mensen dat ze overzichtelijk kunnen lezen wat er gemaakt is en welke classes waarvoor dienen.


## Bronnen
GeeksforGeeks. (2019, 2 juli). Coding Standards and Guidelines. https://www.geeksforgeeks.org/coding-standards-and-guidelines/#:%7E:text=A%20coding%20standard%20gives%20a,increases%20efficiency%20of%20the%20programmers.