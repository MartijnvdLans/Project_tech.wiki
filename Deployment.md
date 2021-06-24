Software Deployment zijn alle activiteiten die een software systeem beschikbaar voor ons maken.

## Verschillende Deployment Apps
Er zijn meerdere deploment apps om te gebruiken bij bijvoorbeeld het deployen van een app. Bij studenten heb ik een paar apps voorbij zien komen. 2 hiervan zijn Heroku en DigitalOcean. Om te kijken welke software ik liever gebruik om mijn app te deployen ga ik deze 2 apps vergelijken.
|  | Heroku | DigitalOcean |
| -------- | -------- | -------- |
| laaS*/PaaS* | laaS en PaaS | PaaS |
| Manageablity | Focussen op beide applicatie developmet en backend | Veel vrijheid |
| Kosten | Gratis(voor nu) | Kost een beetje |
| Server Controle | Zelf managen met handleidingen | Managed |

**laaS** - cloud-based service

**PaaS** - software and hardware tools available on the Internet.

Volgens Back4App Blog, DigitalOcean vs Heroku kost Heroku meer geld dan DigitalOcean, maar in gebruik kan Heroku ook gratis. Zover ik zelf heb geprobeerd toen Heroku moeilijk deed bij mij, was er voor DigitalOcean geen gratis optie.

## Heroku 
Uiteindelijk heb ik ervoor gekozen om voor Heroku te kiezen. Vooral omdat studenten uit hogere jaren dit ook vaak gebruikten. Dit bleek tussendoor ook enorm handig te zijn toen ik er totaal niet uitkwam. Daniel van de Velde heeft mij toen enorm geholpen door te kijken waar mijn fouten zaten bij het deployen van de app naar Heroku. 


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
[https://netmatchapp.herokuapp.com/](https://netmatchapp.herokuapp.com/)

## Bronnen
GeeksforGeeks. (2019, 2 juli). Coding Standards and Guidelines. https://www.geeksforgeeks.org/coding-standards-and-guidelines/#:%7E:text=A%20coding%20standard%20gives%20a,increases%20efficiency%20of%20the%20programmers.

DigitalOcean vs Heroku | Which is better? (2021, 14 mei). Back4App Blog. https://blog.back4app.com/digitalocean-vs-heroku/