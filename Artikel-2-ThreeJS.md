# ThreeJS

## Introductie - wat is ThreeJS?

ThreeJS is een open-source JavaScript-bibliotheek die is gebaseerd op WebGL, een webstandaard voor het renderen van 3D-graphics in de browser. Het biedt 
een set tools en functies om complexe 3D-graphics eenvoudiger te maken. Met ThreeJS kan je interactieve 3D-omgevingen, games, datavisualisaties en nog veel meer maken, die je in de browser kunt uitvoeren zonder extra plug-ins of software.

***

## Waarom zou je ThreeJS gebruiken?

* Renderer: ThreeJS biedt met behulp van WebGL de krachtige renderingtechnologie aan, die mensen in staat zet om complexe scènes en  visuele effecten te creëren door 3D-objecten direct in de browser te weergeven
* Scènegrafiek: je kunt objecten, lichten, camera's en andere elementen van de 3D-scène organiseren. Dit versimpelt het beheer van complexe scènes en het uitvoeren van transformaties, animaties en interacties.
* Geometrie en materialen: ThreeJS biedt een breed scala aan geometrische vormen, zoals kubussen en bollen. Daarnaast ondersteunt het verschillende materialen, zoals kleuren, texturen en shaders, om 3D-objecten realistisch te renderen
* Animaties: je kunt objecten soepel laten bewegen, roteren, schalen en vervormen. Daarnaast ondersteunt het keyframe-animaties, morphing en het afspelen van animaties via een tijdlijn
* Interactiviteit: je kunt interactieve ervaringen creëren door het toevoegen van gebruikersinteractie met behulp van bijvoorbeeld, muisbewegingen en aanrakingen. Je kunt reageren op gebeurtenissen zoals klikken, slepen en neerzetten
* Ondersteunt externe bronnen: ThreeJS ondersteunt het importeren van externe bronnen zoals 3D-modellen, texturen, geluiden en video's. Hierdoor kunnen mensen gebruik maken van bestaande 3D-middelen. Populaire formaten zoals OBJ, FBX en glTF worden ondersteund, waardoor mensen toegang hebben tot een breed scala aan kant-en-klare 3D-middelen
* Ondersteunt shaders: met ThreeJS kunnen mensen shaders maken en aanpassen en deze toepassen op 3D-objecten. Shaders zijn programma's die worden uitgevoerd op de grafische kaart en de mogelijkheid bieden om visuele effecten te creëren, zoals reflecties, schaduwen, vervormingen en meer
* VR en AR ondersteuning: het ondersteunt VR en AR ervaringen. Met behulp van het WebXR API kan ThreeJS worden gebruikt om 3D-inhoud te maken. Dit kan worden bekeken en geïnteracteerd met behulp van VR-headsets of AR-apparaten

***

## Hoe zou ik het kunnen gebruiken?

### Importeer de JavaScript-bibliotheek

```HTML
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
```

### Scene maken

Om dingen op je pagina te laten zien, heb je HTML canvas elementen nodig. Een canvas is een gebied op de pagina waar je de grafische inhoud kunt weergeven.ThreeJS werkt met een 3D-coördinatensysteem. Je kunt de X, Y en Z assen gebruiken om objecten te positioneren. Als je een render van een scene maakt en je camera erop zet, kun je bepalen wat er zichtbaar is in de 3D ruimte.

```js
import * as THREE from 'three';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );

const renderer = new THREE.WebGLRenderer();
renderer.setSize( window.innerWidth, window.innerHeight );
document.body.appendChild( renderer.domElement );
```

### Vormen maken

Je kunt een cube maken met BoxGeometry. Met MeshBasicMaterial kun je textuur en kleur toevoegen aan je vorm.

```js
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );

camera.position.z = 5;
```

### Animaties maken

Je kunt ook animeren met de volgende code:

```js
function animate() {
	requestAnimationFrame( animate );

	cube.rotation.x += 0.01;
	cube.rotation.y += 0.01;

	renderer.render( scene, camera );
}

animate();
```

***

## Conclusie

ThreeJS is een goede JavaScript-bibliotheek dat gebruik maakt van WebGL om complexe 3D-objecten en visuele effecten in de browser weer te geven. Het heeft uitgebreide set tools en functies biedt het mensen de mogelijkheid om 3D-ervaringen te creëren. Daarnaast ondersteunt het shaders en lichteffecten. 

***

Bronnen

* https://threejs.org/docs/#manual/en/introduction/Installation