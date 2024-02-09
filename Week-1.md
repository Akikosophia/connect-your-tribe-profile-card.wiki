##  Maandag 5 februari

We hebben eerst een college gehad hier zijn wat aantekeningen die ik heb gemaakt:

_Aantekeningen_
![20240207_103657](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/b93d2916-1022-4379-ae3a-2ddd4ece5f32)
![20240207_104630](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/af166611-12eb-42bd-b55a-e2aba45632ea)
![20240207_103745](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/9fc446be-f9cc-4c9c-868e-b0e07fb74476)
![20240207_103729 1](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/3e0b743f-a4ed-4e0a-a25a-33b4a327a276)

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



Schetsen _(ontwerpen)_:
![20240209_104918](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/4f015b34-2549-44e8-8141-6ae5cf58bfee)
![20240209_104843](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/2150d3b5-7e07-440b-8455-f330d6f68441)
![20240209_104828](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/64b4f404-316d-4396-b6cf-e06d40ec4df1)
![20240209_104805](https://github.com/Akikosophia/connect-your-tribe-profile-card/assets/144008863/67960b35-2cad-4b58-a993-9e715d0ae2e4)


## Donderdag 8 februari


Bouwen final visitekaart:
https://github.com/Akikosophia/connect-your-tribe-profile-card/blob/357dd8415b09d84ef25d4126a2472de77dce20b5/views/index.ejs#L1-L20

<%- include('./partials/head') %>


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
https://github.com/Akikosophia/connect-your-tribe-profile-card/blob/357dd8415b09d84ef25d4126a2472de77dce20b5/views/index.ejs#L1-L20

CSS
https://github.com/Akikosophia/connect-your-tribe-profile-card/blob/357dd8415b09d84ef25d4126a2472de77dce20b5/public/style.css#L1-L100

/*  <style> */
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@500;600&family=Roboto:ital,wght@0,100;0,500;1,300;1,400&display=swap');
/* </style> */ 


/* nieuw visitekaart */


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