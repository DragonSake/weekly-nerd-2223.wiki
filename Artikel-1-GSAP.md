# GSAP

## Introductie - wat is GSAP?

GSAP is ontwikkeld door GreenSock. Het is een JavaScript-bibliotheek die speciaal is ontworpen voor het creëren van animaties op het web. Het biedt een breed scala aan mogelijkheden voor het animeren van HMTL-elementen, SVG's, CSS en meer. GSAP werkt op alle moderne browsers. Vanwege zijn betrouwbaarheid en prestaties heeft het een solid reputatie opgebouwd in de webontwikkelingsgemeenschap.

***

## Waarom zou je GSAP gebruiken?

* Eenvoudig te gebruiken: GSAP biedt een goede API en een eenvoudige syntax, waardoor het gemakkelijk te leren en te gebruiken is. Zelfs voor mensen met een beperkte ervaring op het gebied van animaties.
* Cross-browser compatibiliteit: de animaties werken soepel en consistent op alle moderne browsers, zoals Chrome, Firefox, Safari en Edge
* Hoge prestaties: GSAP is geoptimaliseerd voor prestaties, waardoor animaties vloeiend en responsive zijn, zelfs op mobiel. Het maakt gebruik van hardwareversnelling als dat mogelijk is, wat zorgt voor snellere en efficiëntere animaties 
* Uitgebreide animatiemogelijkheden: GSAP biedt een breed scala aan animatiemogelijkheden, onder andere het aanpassen van eigenschappen zoals positie, grootte, rotatie, schaal, transparantie en meer. Het ondersteunt ook lastigere animaties, zoals sequenties, herhalingen, tijdlijnen en het beheersen van de timing van animatie-eigenschappen
* Plug in architectuur: GSAP heeft een plug-in systeem waarmee mensen extra functionaliteit kunnen toevoegen aan de bibliotheek. Hierdoor kunnen ze specifieke animaties creëren of effecten toepassen, zoals scrollanimaties en 3D-transformaties

***

## Hoe zou ik het kunnen gebruiken?

```js
import { gsap } from "gsap";

// Selecteer het element dat je wilt animeren
const element = document.querySelector('.mijn-element');

// Maak een nieuwe animatie met GSAP
  const animatie = gsap.to(element, {
  duration: 2, // Duur van de animatie in seconden (in dit gevak 2 seconden)
  x: 500, // Verplaats het element 500 pixels naar rechts
  opacity: 0.5, // Verandert de doorzichtigheid naar 0.5
  scale: 2, // Schaal het element met een factor van 2
  ease: 'power2.out', // Animatie-easing
  onComplete: () => {
  // Functie die wordt uitgevoerd wanneer de animatie is gedaan
    console.log('Animatie done!');
  } 
});
```

### Timelines

Timeline is een tool die je gebruikt om de timing van je tweens te bepalen. Hiermee kun je complexe animaties maken.

Voorbeeldcode:
```js
const tl = gsap.timeline({repeat: 2, repeatDelay: 1});
tl.to("#id", {x: 500, duration: 1});
tl.to("#id", {y: 100, duration: 2});
tl.to("#id", {opacity: 0.5, duration: 3});

tl.pause();
tl.resume();
tl.seek(1.5);
tl.reverse();

```

***

## Conclusie

GSAP is een goede JavaScript-bibliotheek voor het maken van animaties en interacties op het web. Het is compatible met moderne browsers en het is makkelijk te leren en gebruiken voor beginners.

***

## Bronnen

* https://greensock.com/docs/