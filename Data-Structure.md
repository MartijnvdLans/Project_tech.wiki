## Database
Voor mijn feature maak ik gebruik van een database, MongoDB. De code die ik gebruik om te connecten met mijn database ziet er als volgt uit:

```js
let db = null;
async function connectDB() {
  const url = process.env.DB_URL;
  const options = { useUnifiedTopology: true };
  const client = new MongoClient(url, options)
  await client.connect();
  db = await client.db(process.env.DB_NAME) 
}

connectDB()
  .then(() => {
    console.log('connected to Mongo!')
  })
  .catch( error => {
    console.log(error)
  })
```

In deze database bmaak ik gebruik van 2 collecties. De eerste collectie is een collectie met series en de informatie over deze series. Naast deze informatie krijgen all series ook een boolean mee genaamd 'beoordeeld' om er voor te zorgen dat deze niet nog een keer wordt laten zien in de lijst.

Collection voor de shows:
```js
"_id":        // objectID
"name":       // string
"year":       // number
"lastEp"      // number(year) or string(doorlopend)
"seizoenen"   // number
"foto":       // string
"desc":       // string
"Beoordeeld": // boolean
```

De tweede collection is een simpele collection met he huidige gebruikersprofiel er in. In dit profiel komen de likes en de dislikes te staan, zodat deze later in de lijst kunnen worden opgehaald.

Collection voor het profiel:

```js
let profile = {
  naam: "Naam", // string
  liked: [],    // array
  disliked: []  // array
};
```