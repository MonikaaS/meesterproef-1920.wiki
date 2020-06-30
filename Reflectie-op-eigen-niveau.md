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

| Server side pagina's

| pleasurable laag, usable laag

| Accesibility

## 4. Web Design