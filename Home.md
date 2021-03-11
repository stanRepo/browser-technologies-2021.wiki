# Wiki Browser Technologies 2021 
## Opdracht 2: Breek het web
### Features: **Cookies, Afbeeldingen**
***

_Bij Chrome werkte de ingebouwde functie om cookies geheel uit te zetten **NIET**._
betreft:- instellingen - privacy en beveiliging - alle cookies blokkeren

### Methode:
1. Het uitzetten van zowel Cookies als Afbeeldingen wordt gedaan met plugins. Er wordt op meerdere Browsers getest 
 - Chrome: https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm
 - Firefox: https://addons.mozilla.org/en-US/firefox/addon/web-developer/

De onderstaande Url's zijn gebruikt voor dit onderzoek.
- https://bol.com
- https://mediamarkt.nl
- https://marktplaats.nl

## Cookies Uitgeschakeld:
- Chrome & Firefox. Direct is zichtbaar dat hier niet rekening is gehouden met progressive enhancement. Zodra op Bol.com de cookies uitstaan is het niet mogelijk om de cookie-banner te sluiten. Dit maakt de website volledig **ontoegankelijk** en **onbruikbaar**. Op marktplaats.nl kan het venster gesloten worden door op alles accepteren te drukken (echter staan cookies uit). Daarna is de homepagina zo goed als leeg. De zoekfunctie is ook kapot. Ook marktplaats.nl is direct **onbruikbaar**. Op mediamarkt.nl is er op een constant terugkerende banner weinig aan de hand. Na het accepteren kan ik nog steeds zoeken naar producten en informatie zonder nare neveneffecten te constateren.

__
## Afbeeldingen Uitgeschakeld
- Chrome & Firefox. Het valt op dat mediamarkt.nl variabel gebruik vertoont van de HTML alt attribute.

- Afbeeldingen altijd ingeladen via https

### Afbeeldingen Problemen
- Volgens dit artikel (1) kan de gemiddelde browser 6 afbeeldingen tegelijk downloaden. Op websites waar dus veel afbeeldingen (svg, icoontjes) worden ingeladen kan dit voor vertraging zorgen omdat de browser hier relatief lang mee bezig kan zijn. 

## Referenties

1. [https://cloudinary.com/blog/top_10_mistakes_in_handling_website_images_and_how_to_solve_them](https://cloudinary.com/blog/top_10_mistakes_in_handling_website_images_and_how_to_solve_them)