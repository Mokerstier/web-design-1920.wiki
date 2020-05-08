## Study situation
Met het ontwerpen voor 1 persoon in mijn geval Roger Ravelli is er uitgebreid onderzoek gedaan naar de situatie van Roger. Zo heeft hij beperkt zicht en kan hij met moeite nog teksten lezen op een web-pagina. Ook heeft hij moeite met witte of hele lichte achtergronden het doet pijn aan zijn ogen kost hem veel energie.

## Ignore conventions
Omdat Roger een visuele beperking heeft maar niet compleet blind is, is de interface aangepast op zijn voorkeuren. Uiteraard zijn conventies als werken met hoge contrast (tekst vs achtergrond) wel gewaarborgd. Ook is er gekozen om de tabellen en grafieken compleet uit te sluiten omdat deze m.b.v. een screen reader een gedrocht zijn om naar te luisteren.

## Prioritise identity
Na aanleiding van de interviews en tests met Roger zijn een paar persoonlijke voorkeuren naar voren gekomen:
- Contrasten, contouren
- Consistentie
- RAW-Bestanden (veel pixels, extreem inzoomen)
- Heldere uitleg
- Spraak als ondersteuning, niet als uitgangs positie
Door de screenreader als ondersteuning te gebruiken en niet als uitgangspositie word de ervaring voor Roger al een stuk plezieriger. Er is daarom ook voor gekozen om punctueel feedback te geven en niet oneindig lange teksten.
Er was in eerste instantie nog gekozen om kleur te gebruiken in de feedback (score's van de audit), maar deze werd door Roger niet goed ontvangen waarna er voor is gekozen om deze subtieler te maken waardoor het contrast niveau van de tekst vs achtergrond beter werd gewaarborgd.

## Add nonsense
Als nonsens heb ik functioneel geluidseffecten toegevoegd als feedback. Het sluit het beste aan bij Roger omdat zijn zicht beperkt is en nu dus in een ooropslag al kan afleiden of de accessibility test een positieve of negative uitslag geeft. De feedback werd door Roger goed ontvangen.

## Conclusies
- Study situation
  - Door gericht te kijken naar wat Roger wel en niet goed kan is het design zo veel mogelijk naar zijn wensen aangepast.
- Ignore conventions
  - Na wat [onderzoek](https://www.accessibility.nl/kennisbank/artikelen/toegankelijke-datatabellen) naar tabellen en toegankelijkheid ben ik erachter gekomen dat de aria-labels een goede toevoeging kunnen zijn maar inde praktijk Roger meer baat heeft bij een custom screen reader die speciaal wordt ingericht om tabellen voor te lezen

Stukje over tabellen en accessibility
https://www.accessibility.nl/kennisbank/artikelen/toegankelijke-datatabellen

- Prioritise identity
  - Roger geeft tijdens interviews al aan dat hij de screen reader als bijkomstigheid ziet en er niet afhankelijk van wilt zijn het is daarom zaak de interface zo veel mogelijk aan zijn wensen aan te passen, zodat hij met het zicht dat hij nog heeft de website goed kan bedienen.
- Add nonsense 
  - Door geluid als feedback te gebruiken ben ik erachter gekomen dat dit wellicht een goede oplossing zou kunnen zijn voor niet alleen mensen met een visuele beperking maar ook voor mensen die laag geletterd zijn of moeite hebben met taal.