## Hoofdstuk 4: Data Structures: Objects and Arrays

### Data set
Om te werken met een data set hebben we eerst een manier nodig om het te representeren. Deze data types kunnen bv. "2 3 5 7 11" zijn. Voor deze data set gebruiken we dan ook een Array.

```
let listOfNumbers = [2, 3, 5, 7, 11];
```

### Eigenschappen
Bijna alle JavaScript values hebben eigenschappen. De uitzondering hiervan zijn `null` en `undefined`.

### Methods
Methods zijn eigenschappen die kunnen worden toegekent aan een string of een array value. 
Zo kun je bijvoorbeeld de method `push` gebruiken om een cijfer aan je Array toe te voegen en `pop` om er eertje af te halen.

```
let sequence = [1, 2, 3];
sequence.push(4);
sequence.push(5);
console.log(sequence);
// → [1, 2, 3, 4, 5]
console.log(sequence.pop());
// → 5
console.log(sequence);
// → [1, 2, 3, 4]
```

### Objects
Een object is een data type dat meerdere eigenschappen in één groep stopt. Een object kan er dan ook als volgt uit zien:

```
let kamer = {
type: tweepersoons,
uitzicht: strand,
prijs per nacht: 30
};
```


