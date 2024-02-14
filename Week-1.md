##  Maandag 5 februari

We hebben eerst een college gehad hier zijn wat aantekeningen die ik heb gemaakt:

* _Aantekeningen_
<img src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/b93d2916-1022-4379-ae3a-2ddd4ece5f32" width="400" height="400">
<img src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/af166611-12eb-42bd-b55a-e2aba45632ea" width="400" height="400">
<img src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/9fc446be-f9cc-4c9c-868e-b0e07fb74476" width="400" height="400">
<img src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/3e0b743f-a4ed-4e0a-a25a-33b4a327a276" width="400" height="400">

De opdracht is om een visitekaartje maken in Node. In _sprint 1_ hebben wij al eerder een visitekaart gemaakt en dit gaan we nu weer hergebruiken.

De data voor het visitekaartje staat in een database die te bereiken is via de API op [whois.fdnd.nl](https://whois.fdnd.nl/). 

Ik heb eerst de opdracht doorgelezen _(analyseren)_ en daarna ben ik verder gegaan met het _bouwen_ hier heb ik de stappen gevolgd die in de opdracht zijn aangegeven. 

* Zoek id, vul gegevens aan in het admin formulier [whois.fdnd.nl](https://whois.fdnd.nl/). 
* Installeren van Node JS.
* Visitekaart _sprint 1_ toevoegen aan Node

_Screenshots_
<img width="251" alt="Scherm­afbeelding 2024-02-07 om 11 34 33" src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/63007f74-09fb-4fe4-8579-e57211340b38">
<img width="1440" alt="Scherm­afbeelding 2024-02-07 om 11 34 21" src="https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/f855d5af-1743-4657-a453-e1de1bdb9e9e">

## Dinsdag 6 februari

_Aantekeningen_

![20240207_103839](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/590d3411-1cbf-4983-ad71-7d7180db7bff)
![20240207_103814](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/af15280f-9652-4d30-be1b-011b9b32c121)

Schetsen inspiratie _(ontwerpen)_:


##  Woensdag 7 februari

_Aantekeningen:_
![20240207_111306](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/9af5031e-88e0-4f7e-a224-77a5ab02ec0b)
![20240207_103839 1](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/bbb1ea0e-f091-4370-895d-72259a3ce0d9)
![20240207_103833](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/7b9e8aae-d836-4832-85a9-53bdd384b578)
![20240207_103823](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/fb456fbd-16c4-448c-b8ea-bc9893cb1284)

__Eerste visitekaart (bouwen)_:_

HTML
<main>
  
  <body>
    
   <article class="cardOne">

  
 <div class="animation">
      <div class="animation-left"><span>Akiko</span></div>
      <div class="animation-right"><span></span></div>

    
    </article>

    </body>
    </main>
    
    
CSS:


 h1 {
  text-align: center;
}

span {
   text-transform: uppercase;
  font-size: 50px;
}

body {
  display: flex;
  margin: auto;
  justify-content: center;
}

article {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 10px;
  
}

.cardOne {
  width: 350px;
  height: 400px;
  color: pink;
  background: black;
/*      background:url(https://i.imgur.com/uNWSHGy.png); */
  
background:url (https://postimg.cc/cKLVrYxQ);
  border: 1px solid pink;
}

.cardTwo {
  width: 350px;
  height: 400px;
  color: pink;
  background: grey;
  border: 1px solid pink;
}

.animation:hover {
 overflow: hidden;
  transition: 1s;
  display: flex;
/*   gap: 250px; */
  translate: +175% 0;

}

/* .animation-left:hover {
  transition: 1s ease-in-out;
	translate: +175% 0;
}

.animation-right:hover {
  transition: 1s ease-in-out;
	translate: -175% 0;
}  */

.circle {
  width: 300px;
  height: 300px;
  background-color: pink;
  border-radius: 50%;
  margin-right: 10px;
  margin-top: -5px;
}

.smallCircle{
  width: 80px;
  height: 80px;
  background-color: pink;
  border-radius: 50%;
  margin-top: -5px;
}
/* 
/* *, *::before, *::after {
	box-sizing:border-box;
}

li {
	display:flex;
	justify-content:center;
	align-items:center;
	flex-wrap:wrap;
	gap:5%;
}

div {
	width:40%;
	aspect-ratio:1;
	
	display:grid;
	place-items:center;
	place-content:center;
	border-radius:.5em;
}

div img {
	width:80%;
} */


[aria-label="heen en weer"] {
	// JOUW CODE HIER
	// wat uit de li steelt verbergen (met overflow)
	overflow: hidden;
	
}

[aria-label="heen en weer"] div {
	background-color:PeachPuff;
	
	// JOUW CODE HIER 
	// in 0.1 seconde terug
		transition: 1s;
	
}

[aria-label="heen en weer"]:hover div {
	// JOUW CODE HIER 
	// in 0.1 seconde heen
	// de div 175% naar links verplaatsen
	
		transition: 1s;
	translate:-175% 0;
} */

Afbeelding: 

Schetsen _(ontwerpen)_:
![20240209_104918](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/4f015b34-2549-44e8-8141-6ae5cf58bfee)
![20240209_104843](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/2150d3b5-7e07-440b-8455-f330d6f68441)
![20240209_104828](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/64b4f404-316d-4396-b6cf-e06d40ec4df1)
![20240209_104805](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/67960b35-2cad-4b58-a993-9e715d0ae2e4)


## Donderdag 8 februari


Bouwen final visitekaart:


<body>
  <article>


    <div class="card">
      <img src="/public/assets/DSC03832.jpg" alt="backgroundimg-akiko"  style="width:100%">


       <div class="card-body">


        <h1 class="card-title"><%= data.name %> <%= data.surname %></h1>
        <p class="card-info"> Hi, ik ben Akiko Schermer
Momenteel volg ik de opleiding frontend design & development (HVA). </p> 


   <a href="" class="card-btn">Follow</button></a>
       </div>
       </div>


      </article>
    </body>


CSS



:root {
  --primarycolor: #EA9AB2;
  --secondarycolor: white;
  --text-color: white;
}    


* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
 } 


body {
  width: 100%;
  height: 100vh;
  background: var(--primarycolor);
  font-family: 'roboto', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
}


.card {
  width: 320px;
  height: 450px;
  border-radius: 20px;
  overflow: hidden;
  border: 8px solid white;
  position: relative;
}


.card:hover .card-body {
    right: 0;
}


.card-img {
  width: 100%;
  height: 100%;
  object-fit: fill;
  border-radius: 15px;
}


.card-body {
  width: 100%;
  height: 100%;
  top: 0;
  right: -100%;
  position: absolute;
  background: rgba(88, 56, 79, 0.26);
  backdrop-filter: blur(5px);
  border-radius: 15px;
  color: var(--text-color);
  padding:  30px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  transition:  2s;
}


.card-title {
  text-transform: uppercase;
  font-size: 30px;
  font-weight:  300;
}


.card-sub-title {
  text-transform: capitalize;
  font-size: 30px;
  font-weight:300;
}


.card-info {
  font-size: 16px;
  line-height:  25px;
  margin: 40px 0;
  font-weight:300;
}


.card-btn {
  color: var(--text-color);
  width: 120px;
  background-color: var(--primarycolor);
  padding:10px 20px;
  border-radius: 5px;
  text-transform: capitalize;
  border: none;
  outline: none;
  font-weight: 400;
  cursor: pointer;
}


a {
  text-decoration: none;
}



##  Vrijdag 9 februari

_Integreren_ 

Hier is de link naar mijn visitekaart
https://fine-gold-beetle-fez.cyclic.app/

## Reflectie

###  Dit zijn mijn tips en tops van mijn mid term

Tops
* Dat je Mobile First werkt en die omschakeling maakt.
* Je inzicht bij de debriefing van Funda, dat je daar meer tijd in moet steken een volgende keer.
* Dat je van jezelf weet dat je in kleine stapjes werkt, ondanks dat je valkuil is dat je iets meteen goed wilt kunnen.
* Dat je de We <3 Webs al bijhoudt!

Tips
* Probeer beter grip te krijgen op wat je aan het doen bent. Verlies bijvoorbeeld die overkoepelende “fundamentele principes” niet uit het oog.
* Neem wat meer de regie over wat je aan het doen bent.
* 1.3 Focus je op de eindgebruiker, naast de opdrachtgever.
* Vraag vaker om feedback.
* Vraag om hulp als je bijvoorbeeld een conflict hebt met branches.
* 5.1 Kijk eens naar Codrops voor design inspiratie.

### Dit zijn mijn tips en tops van mijn end term

Tops
* Prima bezig, mooi op niveau.
* Je weet goed waar je staat, en je hebt al door waar je verbeterpunten zitten (meer om hulp/feedback vragen).

Tips
* Volgend semester gaan we iets meer doen met JavaScript; vraag om hulp als het niet lukt.
* Kom naar de JS challenges.
* Vraag om extra uitleg als je feedback in Portflow niet snapt.
* Ga je aanmelden voor mailinglists zoals [CSS Weekly](https://css-weekly.com/), of ga op zoek naar meer bronnen over toegankelijkheid.

### Plan van aanpak

Mijn plan is als ik vast loop of het niet begrijp dat ik dan om hulp moet vragen of dat nou via teams gaat of op school is dat maakt niet uit. 

Ook als ik de opdracht heb gekregen moet ik ook even de tijd nemen om de opdracht door te lezen. Omdat ik de neiging heb om meteen te gaan beginnen.

Verder zal ik ook meer moeten gaan lezen over de stof die we nu krijgen. Als thuis kom van school ben ik van plan om dan nog even de slide van Teams door te nemen. En ook even de aantekeningen door te nemen van het college zodat ik hierdoor beter de stof kan begrijpen. 

Laatst had ik ook de website freefrontender.com gevonden daar kon ik ook al wat inspiratie op doen. Voor inspiratie voor het web wil ik gaan kijken naar website zoals Codrops. 

Verder ben ik van de plan om te gaan kijken voor welke mailings lijst ik mij wil in gaan schrijven. 



