## Wat is Context?
Context wordt heel vaak verward met Scope, maar wat is context in Javascript nu dan eigenlijk? Context refereert naar het object waar een functie in zit. In JavaScript referenen we met `this` naar dat object. Wanneer je `this` aanroept in de global geeft deze ook het object terug. In dit geval is dit `window`.

```js
console.log(this) // dit geeft je window terug
```

Nog een voorbeeld:
```js
const user = {
    firstName: "John",
    lasName: "Doe",
    fullName() {
      console.log('${this.firstname} ${this.lastName}');
  }
}

user.fullName();
```

In de console verschijnt nu 'John Doe'.

## Call

## Apply

## Bind

### Bronnenlijst
Hitesh Choudhary. (2020, 23 juli). Understand the context in javascript [Video]. YouTube. https://www.youtube.com/watch?v=_JMXlGt3OSo

codeSTACKr. (2019, 21 december). JavaScript this Keyword Explained In 3 Minutes. YouTube. https://www.youtube.com/watch?v=Pi3QC_fVaD0