## Wat is Hoisting?

Hoisting is bedacht als een generale manier van denken over hoe je contexten uitvoeren werkt in JavaScript. Een strenge definitie van Hoisting suggerreert dat variabelen en functie declarations boven aan de code moeten staan, maar dit is niet wat er gebeurd. De variabelen en de funtie declarations worden in het geheugen gezet tijdens de compile fase, maar blijven precies waar je ze in je code had getypt.

Javascript staat dus toe dat je een functie declaration neerzet voordat je hev verklaard wat het is. hieronder volgt een voorbeeld:
```js
function matchNaam(name) {
  console.log("Jij en " + name " zijn gematched!");
}

matchNaam("Jessica");

/*
Het resulaat is: "Jij en Jessica zijn gematched!"
*/
```

Maar wat gebeurd er als je het andersom doet?

```js
matchNaam("Jessica");

function matchNaam(name) {
  console.log("Jij en " + name " zijn gematched!");
}

/*
Het resulaat is: "Jij en Jessica zijn gematched!"
*/
```

Ondanks dat we de functie eerst oproepen werkt de code nogsteeds! Dit komt door hoe context in JavaScript werkt!

## Alleen Declerations zijn Hoisted

Javascript hoists alleen delcarations, maar geen initializations. Wanneer een variabele declared is en initialized na het gebruik er van zal de value `undefined` aangeven. Bijvoorbeeld:

```js
console.log(num); // geeft 'undefined' terug omdat de declaration wel hoisted was, maar de initialization niet.
var num; // Declaration
num = 6; // Initialization
```

Een ander voorbeeld waar dit voorkomt:

```js
console.log(num); // Geeft ReferenceError exception
num = 6; // Initialization
```

`let` en `const` worden ook niet gehoised.

## Bronnen

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 28 april). Developer.Mozilla.Org. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting?retiredLocale=nl