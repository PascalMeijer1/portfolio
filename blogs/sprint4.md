# Project afronden

Het probleem:   
We hebben 5 individuele systemen die eigenlijk samen moeten werken, maar dat nu nog niet doen.

* Videos voor de immersive room
* Een LLM waar je een gesprek mee kan voeren (met tts)
* Een verhaallijn in een docs bestand
* Een 3D vtuber
* Hardware waardoor je met een microfoon tegen de LLM kan praten

## Verhaallijn
Het idee is dat je een kleine verhaallijn volgt, waar je een student bent met sociale angst. Je moet tegen een docent praten. 

Omdat mijn teamgenoten de mogelijkheid moeten hebben om makkelijk de verhaallijn aan te passen. Gebruikt de controller verschillende yaml bestanden om dynamisch een verhaal af te spelen.

Je kan de volgende dingen doen
* Videos afspelen
* Special effects afspelen
* Verschillende audio afspelen op basis van difficulty
* De 3D Mentor een emotie laten tonen

<img src="../images/sprint4/story_vid.png" alt="Description" width="100%">

<img src="../images/sprint4/story_convo.png" alt="Description" width="100%">




## Moeilijkheid
Het idee is dat de AI steed gemener wordt tijdens de verhaallijn. Dus ik heb een systeem gemaakt die geleidelijk in moeilijkheid toeneemt. Het is afhankelijk van de level waar de gebruiker begint. 


## Cutscene stemmen / audio opnames
Vorige sprint had ik videos gemaakt in blender voor het project. Origineel had ik met mijn eigen stem de voicelines opgenomen en als audio erin gestopt. Maar het probleem hierbij is dat het project text to speech gebruikt, en dan heb je plotseling een andere stem in de cutscenes.

<video width="100%" controls>
  <source src="../images/sprint4/cutscenes.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>

<video width="100%" controls>
  <source src="../images/sprint4/audiolab.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>

## Gesprekken
Een teamgenoot had een LLM aan het project toegevoegd. Tijdens het verhaal kan je met 2 verschillende LLM's een gesprek voeren. Hiervoor heb ik een systeem gebouwd die de LLM context geeft over het verhaal. En een richtlijn geeft voor wat hun huidige taak is. En op basis van die taak kan de LLM zelf iets verzinnen.

Hiervoor heb ik een systeem gebouwd 

<img src="../images/sprint4/llm_context.png" alt="Description" width="100%">

Dat resulteerd in de vragen die de LLM stelt:

<img src="../images/sprint4/llm_vraag.png" alt="Description" width="100%">

Nou de kwaliteit van de gesprekken is niet mijn verantwoordelijkheid, maar de mogelijkheid om context te geven wel.

## Expositie
Voor de expo, omdat ik de beelden doe, had ik bedacht hoe we het beste de gebruiker een soortgelijke ervaring kunnen geven. Hiervoor heb ik deze prachtige concept getekend.

We hebben dan 3 schermen, met een tafel in het midden. De tafel heeft een knop en microfoon, en grote start knop zodat de gebruiker makkelijk de verhaallijn kan starten. 

<img src="../images/sprint4/expo_design.png" alt="Description" width="100%">

<img src="../images/sprint4/expo_viewer.png" alt="Description" width="100%">

# Inzicht op gebruikersinteractie
Voor onze opdrachtgever is het interesant om te zien hoe gebruikers reageren wanneer de LLM gemeen wordt. Dus ik heb een systeem gemaakt dat het gesprek van het hele verhaal bijhoud. Zodat die aan de opdrachtgever gegeven kunnen worden. Moeten we wel mensen van informeren wanneer ze komen testen



## Wat ik heb geleerd
Ik vind camera's super leuk... En simpelweg omdat onderdelen al bestaan, betekend niet dat het integreren ervan makkelijk is.. Ik heb oprecht veel te veel gewerkt deze sprint en zwaar onderschat hoeveel tijd het zou kosten.
