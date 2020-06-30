Hierbij kun je mijn reflectie op eigen niveau lezen:

- [1. web app from scratch](#1-web-app-from-scratch)  
- [2. Css to the rescue](#2-css-to-the-rescue)  
- [3. Browser tech](#3-browser-tech)  
- [4. Web Design](#4-web-design)  
- [5. Progressive web apps](#5-progressive-web-apps)  
- [6. Real time web](#6-real-time-web)  
- [7. Eind conclusie](#7-eind-conclusie)  


## 1. Web app from scratch

### App structuur en code kwaliteit:

Stefan had voor onze app de dev omgeving opgezet met modules. Er viel voor mij nog veel te leren, omdat ik zelf bij wafs helemaal niet met modules gewerkt had. Door het samenwerken ben ik er achter gekomen dat het werken in modules erg fijn is, omdat je op deze manier zo min mogelijk merge conflicten krijgt met elkaar. Ook is het fijn om elk onderwerp in zijn eigen module te stoppen, zo vervuil je ook niet de global scope.

### Data ophalen, manipuleren en tonen:

Ook kun je modules hergebruiken. Zo heeft stefan een fetcher module gemaakt die wij dan weer allemaal konden gebruiken om een API call uit te voeren.

```js
require('dotenv').config();
const Fetcher = require('../modules/fetch.js');

// Render home page
async function compliment(req, res) {

    try {
        // URLS
        const baseURL = 'https://lyvup.com/api/';
        const query = `getTeamsOfUser/2/?token=${process.env.TOKEN}&lang=dutch`;
        const teamsURL = baseURL.concat(query);

        // Get all teams
        let userTeams = await Fetcher.get(teamsURL);
        userTeams = userTeams.getTeamsOfUser.data;
        console.log(userTeams);

        res.render('team.hbs', {
            data: userTeams,
            team: true
        });
    } catch (error) {
        res.render('team.hbs', {
            team: true
        });

        console.log(error);
    }
}

module.exports = compliment;
```
Bovenstaande code gebruikte ik eerst om de teams van een gebruiker binnen te halen. Maar uiteindelijk bleek dit overbodig te zijn, omdat onze opdrachtgever liever had dat wij aan de styling gingen werken en dit zonde zou zijn van de tijd. Vond dat wel jammer dat ik dit niet echt kon toepassen, omdat ik dit onderdeel graag wilde toepassen.

### States en routes afhandelen:

Onze routes worden serverside afgehandeld, waardoor we geen micro library nodig hadden of een hash router. 

Wanneer je een url invoert, waar geen route voor is krijg je deze pagina te zien:
<img width="1177" alt="Screenshot 2020-06-30 at 17 25 01" src="https://user-images.githubusercontent.com/36171561/86144985-addec380-baf6-11ea-8a02-781585442070.png">

We wilden ook nog empty states toevoegen en loading states, maar hier was helaas geen tijd meer voor.

## 2. Css to the rescue
Met css ben ik lekker gaan expirementeren, onze opdracht draaide vooral om styling. Ik probeerde daarom ook het meeste uit de css te kunnen halen en de gebruikerservaring door middel van css te verbeteren.

### ::after
Voor de meesterproef begreep ik nooit wat de `::after` selector nou precies deed en maakte hier ook nooit gebruik van. Nu heb ik het toegepast om de groene lijntjes tussen de bolletjes te trekken en snap ik ook wat de `::after` selector nu doet. 

<img width="309" alt="Screenshot 2020-06-30 at 17 43 58" src="https://user-images.githubusercontent.com/36171561/86147339-8f2dfc00-baf9-11ea-9afd-a4eac15e8b9c.png">

```css
.step {
    position: relative;
    height: 40px;
    width: 40px;
    text-align: center;
    background-color: $green;
    margin: auto;
    border: none;
    border-radius: 50%;
    display: inline-block;
    transition: all 150ms ease-in-out;

    &::after {
        content: "";
        height: 8.5em;
        border-left: 2px $green solid;
        top: 0;
        position: absolute;
        z-index: -1;
    }

    &:last-child::after {
        content: "";
        height: 0em;
        border-left: 2px $green solid;
        top: 0;
        position: absolute;
        z-index: -1;
    }
}
```

### expirement border animatie
Om gebruikers die uitgelicht zijn te laten opvallen, heb ik de border geanimeerd van de afbeeldingen.

![border-animation](https://user-images.githubusercontent.com/36171561/86147804-1f6c4100-bafa-11ea-8f05-709fc0dd0068.gif)

Ik kwam er alleen achter dat het animeren van de border niet mogelijk is. Hoe ik het heb opgelost is door de achtergrond van de afbeelding een gradient te geven en een padding. Die achtergrond animeer ik door het rustig te laten rond draaien.

```css
display: block;
background: linear-gradient(-90deg,#ffd000,#ffd000,#fc1e61,#ffd000,#ffd000);
    background-size: auto;
    background-clip: border-box;
background-size: 400% 400%;
animation: gradient 15s ease-in-out infinite;
```

### The student understands the interactive parts of CSS

- Kaartje uitlaten klappen
  Door middel van het klikken op het icontje wordt de kaart breeder en hoger. De button heeft zelf ook een kleine animatie, om de gebruiker feedback te geven dat hij geklikt heeft.
![collapse](https://user-images.githubusercontent.com/36171561/86137309-71f33080-baed-11ea-877a-c6019a77fd56.gif)

- Ik heb de svg's geanimeerd en interactief gemaakt als je er overheen hovert. Bijvoorbeeld bij de balonnen van de onboarding, of wanneer over de cirkels heen gaat met je muis. Dit geeft een leuk speels effect en zorgt er voor dat de pagina wat levendiger aanvoelt.

![animations](https://user-images.githubusercontent.com/36171561/86138737-1de94b80-baef-11ea-8442-a2e4ed8b978d.gif)

### You can show that you can use the cascade, inheritance and specificity in your project
Wij hebben als team met scss gewerkt(wat ik nog nooit eerder had gedaan). Met scss is het erg gemakkelijk om elementen binnen elkaar te nesten en aan te roepen.

```css
#balloons {
    position: absolute;
    width: 20%;
    margin-top: -15%;
    margin-left: 55%;
    z-index: 0;
    transition: all 350ms ease-in-out;

    .st0 {
        fill: $green;
    }

    .st0:hover {
        fill: $yellow;
    }

    path {
        stroke: #E8E8ED;
        stroke-width: 2;
        stroke-linejoin: round;
    }
}
```

## 3. Browser tech
In de eerste week hebben wij use cases en customer journeys opgesteld. Ook hebben wij wireframes opgesteld, met wat nou precies de hoofd functionaliteiten zijn van onze complimenten app. [meer documentatie](https://reinier-van-limpt.gitbook.io/lyvup-complimenten-app/)

Helaas door de tijdsdruk van onze opdrachtgever en hij al heel snel al pagina's wilde zien, ben ik er niet aan toe gekomen om alles netjes in lagen op te delen. Bij de onboarding heb ik standaard alles op `display:none` staan, dit had ik beter andersom kunnen doen. Nu krijg je niks te zien als je js uit zet. Wel had ik de onboarding netjes serverside gemaakt.


### accesibility
Ik heb op input velden focus styles gezet en als je iets niet invult dat het rood word. De focus styles op onze elementen mag ook wat opvallender en niet alleen met kleur. Nu kunnen kleuren blinden niet begrijpen wat er gebeurd. Ik had er ook graag nog ervoor gezorgd dat de screenreader ook feedback terug geeft aan de gebruiker, wanneer er iets niet is ingevuld.  Ook mochten we voor wat meer contrast zorgen, sommige buttons zijn erg licht met een lichte font kleur. 

![accesibility](https://user-images.githubusercontent.com/36171561/86153590-3878f000-bb02-11ea-8f94-a189eb48ea40.gif)

![performance](https://user-images.githubusercontent.com/36195440/86145636-74f31e80-baf7-11ea-87a6-3b1048d52df4.gif)

## 4. Web Design

### User Tests
Helaas hebben wij als team zijnde helemaal geen tests kunnen uitvoeren. Graag had ik dit nog wel willen doen, vooral om te kijken of gebruikers wel lekker door de applicatie heen gaan en of ze wel begrijpen wat app in houdt. Ik denk ook zeker dat de opdrachtgevers hier veel aan gehad zouden hebben.

Wel hebben wij steeds geïtereerd op het design na feedback van de opdrachtgever, design reviews en gesprekken met onze coach. Je merkte ook zeker dat na de feedback onze app er steeds beter uit ging zien en een beter flow kreeg.

## 5. Progressive web apps

Voor onze app hebben wij de critical render path geoptimaliseerd door:

- gzip compressie te gebruiken
- css te minifyen
- html te minifyen
- fonts worden gesiplay swapped

## 6. Real time web
Van dit vak heb ik niks toegepast. Onze opdrachtgever wilde dat wij alleen de focus gingen leggen op de UX en de css van de app. Hij gaf aan dat hij daar veel meer aan had, dan dat wij aan technische functionaliteiten gingen werken.

## 7. Eind conclusie
Achteraf gezien had ik heel graag nog een hoop willen doen. We hebben met zijn vijfen enorm veel gebouwd en onze opdrachtgever is er ook oprecht blij mee, dat we zo veel voor elkaar hebben gekregen. 

Ik merkte dat bepaalde onderwerpen, zoals accesibility en progressive enhancement voor een opdrachtgever snel als bijzaak gezien wordt. Omdat onze opdrachtgever zo pushde dat alle pagina's van zijn applicatie af moesten komen, vond ik het erg lastig om er dan over te beginnen. 

Zo zie je maar dat wat wij tijdens minor geleerd hebben, lang niet altijd de standaard is. In het vervolg zal ik het beter moet plannen, zodat ik vanaf het begin aan dingen zoals progressive enhancement en accesibility kan werken en er op verder kan borduren. En niet moet nadenken dat ik dat achteraf wel eventjes doe, wat dan natuurlijk niet meer gaat lukken.

Ook heb ik tijdens de meesterproef veel geleerd over communicatie met de opdrachtgever. In het begin verliep het allemaal erg stroef en merkte we dat er van beide kanten totaal andere behoeftes waren. Gelukkig hebben we dit na een paar weken kunnen oplossen en hebben we een middenweg kunnen vinden. Na een goed gesprek met Koop heb ik ook geleerd wat verwachtingsmanagement is en hoe je dit ook in het vervolg beter kunt aanpakken. Dit is zeker een punt wat ik ga meenemen in het werkveld.