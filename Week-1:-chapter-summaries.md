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

## JavaScript en het Web

### Netwerk en het internet.
Het computernetwerk is er al sinds 1950. In deze tijd kon je 2 computers met elkaar verbinden en zo data heen enw eer sturen. In 1980 konden zij dit uitbreiden tot een heel netwerk computers dat aan elkaar verbonden kon worden. Vandaag de dag noemen wij dit het Internet.
Een netwerkprotocol wordt beschreven als een stijl van communicatie over een netwerk. Er zijn verschillende protocolen voor het versturen van e-mails, het ontvangen van e-mails en voor het delen van bestanden.

Een voorbeeld van een protocol is _Hypertext Transfer Protocol_ ook wel bekend als HTTP. Dit protocol kennen wij als het ophalen van stukken informatie zoals een website en foto's.

### Het Web
het wereld wijde web is een set protocolen dat gebruikers toelaat om verschillende pagina's in een browser te bezoeken. "Web" staat er dan ook voor dat deze pagina's makkelijk met elkaar te linken zijn, een grote rommel aan connecties waar de gebruiker doorheen kan. 

Elk document op het Web is genoemd naar een _Uniform Resource Locator_ (URL). Een URL bestaat uit een protocol, een server en een path.

https:// = protocol

bol.com = server

/nl/klantenservice/index.html = path

### HTML
HTML staat voor _Hypertext Markup Language_. Dit format wordt gebruikt om websites hun stuctuur te geven. Een kort HTML document kan er als volgt uit zien:

```
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>My home page</title>
  </head>
  <body>
    <h1>My home page</h1>
    <p>Hello, I am Marijn and this is my home page.</p>
    <p>I also wrote a book! Read it
      <a href="http://eloquentjavascript.net">here</a>.</p>
  </body>
</html>
```

### HTML en JavaScript
Een belangrijke HTML-tag is `<script>`. Deze zorgt er namelijk voor dat er JavaScript kan worden toegepast in het HTML document. Om dit script toe te voegen zetten we in de tag een `src` neer. Dan ziet het er ongeveer als volgt uit:

```
<script src="code/hello.js"></script>
```

## De DOM (Docment Object Model)

### Document Structuur
Je kunt de DOM voorstellen als een aantal dozen die in elkaar zitten. Wanneer een <body> wordt aangemaakt kan deze niet sluiten tot dat alle elementen in deze body weer zijn gesloten. Bijvoorbeeld:

```
// GOED
<body>
 <h1>dit is een h1 titel</h1>
 <p>dit is text</p>
</body>

//FOUT
<body>
 <h1>Dit is een h1 titel</h1>
 <p>Dit is text
</body>
</p>
```

En goede weergave hiervan is deze foto:

![DOM](https://tariqaustralia.files.wordpress.com/2013/03/dom_tree.gif)

