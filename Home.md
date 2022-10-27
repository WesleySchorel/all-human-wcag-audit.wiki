# WCAG-Audit
## Lighthouse audit
Ik heb de toegankelijkheids test van Lighthouse uitgevoerd op de Nederlandse website: [9292.nl](https://9292.nl/)

## Lighthouse score:
Volgens de accessibility test van lighthouse heeft de [9292.nl](https://9292.nl/) website een score van 92.

![image](https://user-images.githubusercontent.com/112857487/197853145-8b6249cf-0a44-4f89-8fc6-287a9ec3b4a3.png)

Volgens de toegankelijkheids test van Lighthouse is de [9292.nl](https://9292.nl/) website geslaagd voor de volgende audits:

![image](https://user-images.githubusercontent.com/112857487/197983975-1d22531f-1ad4-4801-bcc3-ecb01ca026e7.png)

![image](https://user-images.githubusercontent.com/112857487/197984127-4077dec5-43b4-41aa-b388-347e804bdbb4.png)

![image](https://user-images.githubusercontent.com/112857487/197984198-624e520e-0db5-4494-bf50-dc28cea6170f.png)


Een uitgebreidere uitleg van een paar audits:

* `<html>` element heeft het juiste `[lang]` attribute. Dit helpt een screenreader de juiste tekst voor telezen.
* De buttons hebben een toegankelijke naam, dit houd in dat de class namen een goede benaming hebben. Als dit niet het geval is lezen screenreaders hem aan als "button". Dit is onhandig want gebruikers die een screenreader nodig hebben kunnen de website niet meer gebruiken.
* Form elements hebben geassocieerde labels. Labels zorgen ervoor dat form controls de juiste beschikbare hulptekst voorlezen.



## Vastgestelde problemen:
Volgens de accessibility test van lighthouse heeft de [9292.nl](https://9292.nl/) website deze problemen:
* [aria-*] attributes komen niet overeen met hun roles.
* Achtergrond- en voorgrondkleuren hebben onvoldoende contrastverhouding.

![image](https://user-images.githubusercontent.com/112857487/197987655-54a3966e-ab66-45b1-b042-903b21903bfa.png)

![image](https://user-images.githubusercontent.com/112857487/197987716-41909979-476a-43d3-abb4-fd5a3599f80c.png)


## Uitleg vastgestelde problemen:
* Elke ARIA `role` ondersteunt een specifieke subset van `aria-*` attributes. Als deze niet overeenkomen, worden de `aria-*` attributes ongeldig.
* Tekst met een laag contrast is voor veel gebruikers moeilijk of onmogelijk te lezen.

## Oplossing vastgestelde problemen:
* Gebruik de juiste ARIA Attributes en verander deze op toegestaande de plaatsen.
* Test met de toegestaande de contrast verhoudingen en pas de huidige aan.


## Handmatig testen:
Ik heb de [9292.nl](https://9292.nl/) website handmatig getest zoals het artikel "How To Do an Accessibility Review" aanraad.
### Navigatie met toetsenbord:
**Key points:**
Ik ben begonnen met het doorlopen van de website. Met behulp van de tab toets kan je volledig besturen.

**Just because something is focusable doesn’t mean it’s usable:**
Er is sprake van focus op de website. Als je iets selecteert zie je wat er is geselecteerd. Overal waar je door middel van de tab toets kan komen kan je een interactie doen. Dit is goed. Het is erg toegankelijk voor mensen die alleen het toetsenbord gebruiken.

**Don’t forget offscreen content:**
Er is geen sprake van content die niet zichtbaar is.

### Navigatie met screenreader
Screenreader niet beschikbaar. De screenreader werkt niet op de [9292.nl](https://9292.nl/) website.


### Conclusie:
**Lighthouse**
Met een score van 92 is de website al een hele eind opwweg. De website is erg toegankelijk, maar er zijn een paar dingen die verbeterd kunnen worden waardoor de website nog toegankelijker wordt. 

**Handmatig**
De website is erg toegankelijk voor mensen die alleen het toetsenbord gebruiken. Alles werkt zoals het hoort. Echter kan de screenreader de website niet lezen waardoor mensen die afhankelijk zijn van een screenreader de website niet gebruiken. Dit is niet goed dus hier moet aangewerkt worden.
