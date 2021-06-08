## Wat houdt Closures in?

Een closure is een javascript term die samen gaat met de eerder uitgelegde principes. Closure houdt ik in dat dat een nested function toegang heeft tot variabelen die buiten deze functie zitten. En closure geeft je dus toegang tot de outer scope van van een function vanuit de inner function. Een closure heeft dus toegang tot:
* Zijn eigen scope
* Een variabel in de buitenste functie
* Globale variabelen

hieronder volgt een voorbeeld

```js
var globalVal = "Martijn";

function outerFunction() {
var leeftijd = 21;
    function innerFunction(){
        console.log(globalVar); // Martijn
        console.log(leeftijd);  // 21
    }
    innerFunction();
}

```

`outerFunction` is een enclosed function van `innerFunction` innerFunction heeft net als outerFunction een eigen scope, maar door Lexical Scoping en Closures heb je binnen de innerFunction ook toegang tot de outerFunction.

Het volgende voorbeeld is misschien not iets interessanter:

```js
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```

In het voorbeeld hierboven is `makeAdder` een function factory. `makeadder(x)` neem een argument en returned een nieuwe function. Deze function neem ook een argument en returned de opsomming van x + y. makeAdder maakt dus een nieuwe function aan die een waarde toevoegd aand zijn eigen argument. 

`add5` en `add10` zijn beide een closure van die functie, maar hebben beide een andere lexical environment. Bij `add5` is x = 5 en bij `add10` is x = 10.

## Bronnen
Closures - JavaScript | MDN. (2021, 6 juni). Https://Developer.Mozilla.Org/. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
