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

In deze datbase heb ik een clusters met verschillende collecties. één voor de shows die in de app staan en één voor matches die ontstaan uit de likes.

Database voor de shows:
```js
"_id":      // objectID
"name":     // string
"year":     // number
"lastEp"    // number(year) or string(doorlopend)
"seizoenen" // number
"foto":     // string
"desc":     // string
```

Naast deze database moeten de matches in een lijst komen. Deze komen in het profiel van de gebruiker. Die code ziet er als volgt uit:
```js
let profile = {
  naam: "Naam", // string
  liked: [],    // array
  disliked: []  // array
};
```