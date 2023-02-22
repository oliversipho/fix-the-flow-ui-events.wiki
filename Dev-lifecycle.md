## Intro

Het doel van het project was om 10 animatie toe te voegen aan de verschillende knoppen. In deze oefening experimenteerde ik met verschillende ui-events met mouse- en click-events. Waarmee de afhandeling doormiddel van javascript werd geregeld.

## Analyseren

Ik heb als aller eerst uitgezocht welke event listeners er allemaal waren. Ik heb research gedaan via een link die ik van de docent heb gekregen. Hier uit is een lijst gekomen en vanuit daar ben ik gaan werken en was de opdracht helder. https://developer.mozilla.org/en-US/docs/Web/API/UI_Events.

## Ontwerpen

Voor mij was java script nog redelijk nieuw. Vandaar ben ik eerst uit gaan denken wat voor verschillende animaties ik wil. Hierbij heb ik 10 schetsen getekend voor de animaties. Daarna heb ik uitgekozen welke animatie er reageert op welke event listener. Voordat ik begon met schetsen had ik wel al bedacht dat ik verschillende manieren wil gebruiken om een interactie aan te roepen. Dit zijn "click", "dblclick" en "mouseover" geworden. Dit is ook opgenomen in de schetsen.

## Bouwen

Het bouwen was naar mijn mening leuk. Het was interessant om te zien wat voor mogelijkheden je allemaal kan behalen met javascript. Ook vond ik het leuk om te zien dat je pagina een stuk levendiger wordt.

Mijn interacties hebben vrijwel allemaal dezelfde bouw, deze heb ik kunnen overnemen uit het voorbeeld dat al in de opdracht stond: 

### Javascript

```js
// "Design Animation"
// ==========

let fadingAnimation = document.querySelector('a:nth-of-type(2)')

fadingAnimation.addEventListener('click' , fadingAnimationHandler)
fadingAnimation.addEventListener('animationend' , fadingAnimationHandler)

function fadingAnimationHandler () {
  fadingAnimation.classList.toggle('fading')
}

// =========

```


In javascript selecteer je het gewilde component. Vervolgens kies je aan de hand van bijvoorbeeld een event listener wanneer er gereageerd wordt bij een interactie en welke funcite er dan in gang wordt gezet. In dit voorbeeld heb ik in de functie geschreven welk animatie er wordt afgespeeld in CSS. Hierbij heb ik gebruik gemaakt van .classList.toggle('fading'). Hier bij wordt het element vervaagd totdat deze niet meer zichtbaar is door erop te klikken, de fading-animatie wordt in CSS aangeroepen.

Dit is de code voor de animatie "fading" in dit stukje CSS bepaal ik de eigenschrappen. Ook heb ik gebruik gemaakt van "key frames". Dit is als het waren de tijdlijn van de functie met de bijbehorende eigenschrappen.

### CSS
```css
/* The */
/* --- */
.fading {
  animation: fading;
  animation-duration: 6s;
  animation-iteration-count: 1;
}

@keyframes fading {
  50% {
    filter: blur(50px);

  }
  
}

/* --- */

```

## Testen

Het testen is tijdens het proces al vaak gebeurt om te kijken of de code die ik steeds aan het toevoegen was ook de gewenste output had, ik heb een aantal klasgenoten ook laten spelen met de buttons om te kijken of zij de interacties opgang kregen zonder er van te voren uitleg te geven. Dit liep allemaal gesmeerd dus kon ik door naar de laatste stap in de cycle.


## Integreren

Ook deze stap verliep vlekkeloos na het pushen, en het aanpassen van de domeinnaam had ik een werkbare link waar mijn werk op te zien is. Het maakte het wel makkelijk dat deze opzetjes van de bestanden al gemaakt was, wat er voor zorgde dat het eigenlijk een invulopdracht was.