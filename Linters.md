## Wat zijn Linters?
Linting is een process dat een code scant opzoek naar mogelijke errors. Wanneer er een error is zien we zit in de console, maar Linters zorgen er voor dat je deze error al kan zien voor je de code test in de client

## Verschillende Linters
Er komen op het internet veel linters naar voren wanneer je opzoek gaat naar linters. Wanneer je kijkt naar linters voor Javascript codes komen er al snel een paar naar boven. Omdat ik nog wel eens fouten maak bij het schrijven van Javascript code, is het fijn om te zien waar er fouten zitten. Om te kijken welke linter ik ga gebruiken ga ik 2 linters met elkaar vergelijken.

## ESLint vs JSHint
|  | ESLint | JSHint |
| ------ | ------ | ------- |
| Ranked | #1 | #2 |
| Error Messages | Gedetaileerde error berichten | Geeft aan waar de error is, maar niet wat de error is |
| Installatie | npm install | npm install (Beide even makkelijk) |
| Setup | Bij installatie | Extra file in de rootmap nodig |

## ESLint
Na deze punten op een rij te hebben gezet ben ik er van overtuigd om ESLint te gebruiken voor mijn project. deze kies ik voornamelijk omdat de error messages erg gedetaileerd zijn in tegenstelling tot die van JSHint, wat ik erg goed kan gebruiken. Daarnaast is het intalleren van ESLint en de setup er van een stuk makkelijker.

## Deployment
Om ESLint te installeren gebruik je simpelweg de command `npm install ESLint`

## Bronnen
What is “Linting”? (2011, 14 december). Stack Overflow. https://stackoverflow.com/questions/8503559/what-is-linting

www.slant.co. (z.d.). Slant. Geraadpleegd op 20 juni 2021, van https://www.slant.co/versus/8627/8628/%7Ejshint_vs_eslint

T. (2020, 18 april). ESLint vs. JSHint: A Comparison and How to Choose. AI-Driven E2E Automation with Code-like Flexibility for Your Most Resilient Tests. https://www.testim.io/blog/eslint-vs-jshint/