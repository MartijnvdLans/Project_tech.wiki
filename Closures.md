## Wat houdt Closures in?

Een closure is de combinatie van een fuuncties die samengebundeld zijn. Een closure kan je dus toegang geven tot een functie buiten de functiescope. Een voorbeeld:
```js
function init() {
  var name = 'Mozilla'; 
  function displayName() { 
    alert(name); 
  }
  displayName();
}
init();
```
init() creeërd een locale variabele genaamd `name` en een functie genaamd `displayName()`. De `displayName()` functie is een inner functie die in `init()` gedefinieerd word en is alleen bruikbaar binnen de funtie `init()`

## Waarom zou je Closures gebruiken?