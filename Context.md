## Wat is Context?
Context wordt vaak verward met Scope, maar het zijn toch twee verschillende termen. Scope is function-based terwijl Context Object-Oriented is. dit houdt in dat het een waarde is van een object die binnen iets wordt uitgevoerd. Met `this` wijzen we een code toe aan een object.

Een voorbeeld van context volgt:

```js
let horse = {
 sound: ‘Neigh’
 talk: function() {
 console.log(this.sound)
 }
}
horse.talk()
```

hierboven wordt de `talk()` function aangeroepen die in een object staat. Omdat de console.log in de context van het object `horse` staat roep je met `this` het object aan. In dit geval kun je dan dus ook zien dat `this.sound` hetzelfde is als `horse.sound`. In zo een simple code maakt het natuurlijk niet uit welke van de 2 je gebruikt om het aan te roepen, maar zodra je gecompliceerde stukken code gaat schrijven komt het voor dat stukken code worden overschreven door andere stukken code.

## CAB
Nu dat we het patroon van `this` hebben besproken kunnen we we het hebben over CAB. Er zijn een paar pre-defined methodes die het gedrag van `this` kunnen veranderen. CAB is een afkorting voor:
* Call
* Apply
* Bind

### Call
Stel dat je een function wilt aanroepen en deze een specifiek object wilt meegeven om aan `this` toe te wijzen, kun je dit doen met de call methode. Een voorbeeld hiervan:
```js
var sayName = () ={
 console.log(‘My name is ’ + this.name);
});
var martijn = {
name: ‘Martijn’, 
age: 21
};
```

Als we willen dat het object martijn de function sayName wilt callen kunnen we martijn meegeven als argument met de call methode. Dat doen we dus zo:
```js
sayName.call(martijn) // returns "My name is Martijn"
```

### Apply
De Apply methode is vergelijkbaar met de call methode, maar in dit geval kunnen we een collectie of array aan een argument meegeven. In de volgende code zie je hier een voorbeeld van.
```js
var sayName = function(lang1, lang2, lang3) {
 console.log(‘I know ’ + lang1 + ‘ , ’+  lang2 + ‘ and  ’+ lang3‘.’);
};
var languages = [‘JavaScript’, ‘Ruby’, ‘Python’]
sayName.apply(languages)
```

### Bind
Het verschil tussen call/apply en bind is dat bind een nieuwe functie returned die we later kunnen oproepen in plaats van de originele function aanroepen. 
Je bind dus een function om deze later op te kunnen roepen.

![this in bound function](https://miro.medium.com/max/700/1*8y5z7-NMQEl5lT-N8t52YQ.png)

### Bronnenlijst

Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75
