Software Deployment zijn alle activiteiten die een software systeem beschikbaar voor ons maken. Ik heb er voor gekozen om met Heroku te deployen.

## Installatie van Heroku

Er zijn verschillende manieren om Heroku te installeren. Dit ligt aan het systeem waar je laptop of pc op draait. Die van mij draait op Windows. Hierdoor hoefde ik geen command in te voeren in mijn CLI maar moest ik een software downloaden voor mijn [windows](https://devcenter.heroku.com/articles/heroku-cli).  Na deze installatie checkte ik in de opdrachtenprompt of het daadwerkelijk was geïnstalleerd door ``heroku`` in te typen.

nu dat het werkt type je ``heroku login`` en voer je de gegevens van je account in om een connectie te maken.

Na het inloggen is het tijd om de app te deployen. Hiervoor moet je eerst een app creëren. Type hiervoor ``heroku create naamvanjeapp`` Vervolgens maakt Heroku deze aan, mits de naam niet al bezet is. Nu kun je ``git push heroku master`` in typen om de app te deployen.

## Errors

Ik kwam zelf tijdens installeren van Heroku een error tegen waardoor die na het installeren Heroku niet kon vinden. Dit was de error die zich voordeed:

```
c/Program Files/heroku/bin/../client/bin/heroku.cmd: 1: @echo: not found
c/Program Files/heroku/bin/../client/bin/heroku.cmd: 1: setlocal: command not found
c/Program Files/heroku/bin/../client/bin/heroku.cmd: 1: syntax error near unexpected token `('
```

Dit heb ik uiteindelijk op kunnen lossen door ``curl https://cli-assets.heroku.com/install.sh | sh`` in de terminal te typen en visual code opnieuw op te starten.

Link naar de app:
[https://netmatch.herokuapp.com/](https://netmatch.herokuapp.com/)

## Bronnen
GeeksforGeeks. (2019, 2 juli). Coding Standards and Guidelines. https://www.geeksforgeeks.org/coding-standards-and-guidelines/#:%7E:text=A%20coding%20standard%20gives%20a,increases%20efficiency%20of%20the%20programmers.