## Soorten Scope
In JavaScript kun je 2 soorten Scope gebruiken. Global Scope and Local Scope. Variabelen in een functie worden beschreven als een **local scope** en die buiten een functie worden beschreven als een **global scope**.

### Global Scope
Wanneer je begint met schrijven in een JavaScript bestand begin je dus eigenlijk meteen met Global scope te schrijven. Er is maar **één** Global Scope.

```js
var naam = 'Martijn';

console.log(naam); // logs 'Martijn'

function logNaam() {
    console.log(naam); // 'name' is overal beschikbaar
}

logNaam(); // logs 'Martijn'
```

Je ziet dus in dit geval dat je de var die je in de Global Scope hebt geschreven in elke function gebruikt kan worden.

### Local Scope
Variabelen in een functie zijn variablen in een **Local Scope**. Dit betekend dus dat de variabel alleen in deze local scope gebruikt kan worden!

```js
// Global Scope

function randomFunctie() {
   var naam = "Martijn";
   // Local Scope
   console.log(naam); // logs Martijn
}

console.log(naam); // console log gaat hier NIET werken omdat naam in een local scope staat.

// Global Scope
```

### Bronnenlijst

Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript