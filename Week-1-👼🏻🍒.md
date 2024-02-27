# Analyseren 
Wij zijn begonnen met de opdracht globaal te gaan lezen, en een figma bestand aan te maken om hier vervolgens onze team canva en andere dingen in te verwerken!

Ik heb hier een [live linkje](https://www.figma.com/file/1KkjVxPH69z7z4Mo5ZdJlF/squadpage?type=whiteboard&node-id=0%3A1&t=znMOxWi07nR772KZ-1) naar onze team canva's om het beter te lezen.

<img width="1508" alt="Screenshot 2024-02-25 at 20 56 04" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/2094e546-55d1-4fed-b4b1-d1f9048c6694">

Hierna hebben we gekeken naar wat wilde gaan gebruiken uit de presentatie, we hebben namelijk een presentatie gekregen over mogelijkheden waarop je kan filteren. Namelijk 'Exact or Ambigue'. Hieruit hebben wij samen een selectie gemaakt:

<img width="1508" alt="Screenshot 2024-02-25 at 21 02 11" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/183c81b9-e385-4ab6-a76d-a732afd681eb">

# Ontwerpen 
Mijn favoriete fase!!! Tijd om mijn creatieve brein te werk te zetten! Ik ben begonnen met kijken op pinterest en behance, alles wat mij er leuk uit zag maar ook user friendly was. Ik heb dus stiekem een kleine obsessie met Sonney Angles dat zijn eigenlijk gewoon hele bekende angeltjes uit Japan. Dit is dan ook waarom ik dit super graag wilde gebruiken.

## Mijn inspiratie:

<img width="1508" alt="Screenshot 2024-02-25 at 21 19 56" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/1c817272-d0a5-4af1-805f-ca60dba489c6">
<img width="1508" alt="Screenshot 2024-02-25 at 21 19 47" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/891e9398-f363-47c3-bb66-63ac5f98a909">

### Mijn creatie: 

<img width="1508" alt="Screenshot 2024-02-25 at 21 21 36" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/9e6366b0-68bf-43db-a344-d57355e0be08">

<img width="1508" alt="Screenshot 2024-02-25 at 21 21 42" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/1d2ee987-fd27-4afc-8467-31f4b4797612">

<img width="1508" alt="Screenshot 2024-02-25 at 21 21 46" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/e2d3a1d0-c21e-4e10-9da4-43039c546c80">


# Bouwen 
Hoe begin je? Ik ben begonnen met terug kijkend een beetje verkeerd. Ik heb namelijk te weinig tijd besteed aan het doel, ik ben namelijk begonnen met het stylen van de pagina zoals normaal maar ben ik stap vergeten in het process namelijk, hoe wil ik de database gaan gebruiken? Hoe maak ik gebruik hiervan etc. Dit waren eigenlijk de belangrijkste vragen die ik pas mid week 2 ben gaan onderzoeken. Deze week heb ik mij vooral gefocused op hoe maak ik deze pagina met css, wat natuurlijk niet al te interessant is omdat ik hier niks nieuws in heb verwerkt. Mocht je toch een kijkje willen nemen: [css ](https://github.com/MisahSaid/connect-your-tribe-squad-page/blob/main/public/styles/style.css) 

Wel heb ik samen met Krijn gekeken naar hoe ik gebruik kon maken van de data en minder code hoefde te schrijven door gebruik te maken van de data

```js 

    <ul class="person">
        <% persons.forEach(person => { %>
          <li>
            <a href="./person/<%= person.id %>"><%= person.name %></a>
            <img src="/images/<%= person.name.toLowerCase() %>-sonny.png">
          </li>
        <% }) %>
    </ul>    

```
# Integeren 
Helaas is dit onderdeel nog niet gelukt omdat ik cycle niet meer kan gebruiken zonder te betalen:
<img width="1382" alt="Screenshot 2024-02-27 at 13 31 57" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/94b3a076-bf96-43e6-81eb-929d5cc91034">

# Testen 
Er staat niet super veel maar toch kunnen we kijken naar wat we eventueel volgende week al kunnen aanpakken.
Ik heb gekeken naar tab en lighthouse. 

## RESULTAAT 
Bij het tabben kwam ik erachter dat tot nu toe je alleen door de namen heen kan tabben, daar kan dus nog wel wat aan gedaan worden.
<img width="1499" alt="Screenshot 2024-02-27 at 13 35 39" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/6ff47bc9-f719-4fa8-8e8a-198b685a067e">


Lighthouse resultaat:
<img width="1499" alt="Screenshot 2024-02-27 at 13 38 30" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/e0d61d17-7541-4dd7-8c32-21226ac4d6e8">

<img width="698" alt="Screenshot 2024-02-27 at 13 39 06" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/27a9334d-98a0-4690-a8a1-f5d6d9639977">

<img width="698" alt="Screenshot 2024-02-27 at 13 39 20" src="https://github.com/MisahSaid/connect-your-tribe-squad-page/assets/144008464/bc2fcf49-08d2-4d55-9554-e2102fd6cc03">
