
<h3> Bouwfase 1 </h3>
Bij het bouwen in deze fase heb ik het voorbeeld gebruikt van de code die werd uitgelegd in de les en heb ik comments neergezet bij de gebruikte Node code om dit beter te begrijpen. Ik heb npm install uitgevoerd en gezorgd dat de mappenstructuur overeen kwam met het voorbeeld. Het is gelukt om het voorbeeld van de squadpage op een localhost te krijgen. Vanuit hier ben ik verder gaan bouwen en heb ik mijn design geprobeerd door te voeren. 

<br>

<h4> Codevoorbeeld cards met gebruik van Whois: </h4>

<br>

```html
   <!-- Onderstaande regel geeft aan dat voor elke member van de squad de  class .card van toepassing is  -->
        <% squad.members.forEach(member=> { %>
          <div class="card">
            <!-- Op het kaartje wordt bij onderstaande url + de ingevulde GithubHandle de avatar laten zien die in Whois is ingevuld.   -->
            <a href="<%= " https://github.com/" + member.gitHubHandle %>" target="_blank">
              <!-- Als de avatar is ingesteld wordt onderstaande  avatar + naam van member laten zien -->
              <% if (member.avatar) { %>
                <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
                <!-- Als de avatar niet is ingesteld wordt onderstaande placeholder laten zien -->
                <% }else{ %>
                  <img src="/img/placeholder.jpeg" alt="Placeholder avatar" />
                  <% } %>
                    <h2 class="name__card">
                      <%= member.name %>
                        <!-- <%= member.prefix %> -->
                        <%= member.surname %>
                    </h2>
```

<br>

<h4> Tekstanimatie met gebruik van Whois: </h4>

<br>

```html
<ul>
        <li><a class="A" href="/?squad=squad-a-2022">Squad A</a></li>
        <li><a class="B" href="/?squad=squad-b-2022">Squad B</a></li>
        <li><a class="C" href="/?squad=squat-c-2022">Squad C</a></li>
        <li><a class="A" href="/?squad=squad-a-2022">Squad A</a></li>
        <li><a class="B" href="/?squad=squad-b-2022">Squad B</a></li>
        <li><a class="C" href="/?squad=squat-c-2022">Squad C</a></li>
      </ul>
    </div>
```

<br>

<h3> Bouwfase 2 </h3>
Bij het bouwen in deze fase heb ik de bestanden van mijn oude visitekaartje gekopieerd naar verschillende mapjes.Ik heb nieuwe mappen aangemaakt en hier structuur in toegepast. Ik heb de style.css opnieuw gelinkt, omdat deze nu in een andere map zat in vergelijking met de vorige versie. Vervolgens heb ik mijn HTML code in 3 delen opgesplitst. Het overzetten van mijn oude visitekaartje was nog best een uitdaging, omdat deze eerst niet werkte door het JS deel. Dit is uiteindelijk opgelost.

<h4>HTML</h4>
Ik heb de html geprobeerd netter te maken. Hieronder zie je een voorbeeld van hoe ik de data uit de database gebruik in html. 
<br>
<br>

```html

     <h2 class="name__person">
              <%= member.name %>
                <%= member.prefix %>
                  <%= member.surname %>
            </h2>

```

<h4> CSS </h4>
Ook met de CSS heb ik mijn best gedaan om netjes en DRY te werken. Dit vind ik soms nog wel lastig. Hieronder zie je hoe ik het visitekaartje laat draaien. 
<br>
<br>

```css

.flip-card-container.flip .flip-card {
    transform: rotateY(180deg);
}

```

<h4> JS</h4>
Ik heb geprobeerd om met Javascript het kaartje te laten draaien. Het lukte in het begin niet om het kaartje terug te laten draaien, maar dit heb ik met behulp van een student kunnen oplossen. Hieronder een voorbeeld hoe ik de verschillende kaartjes aanspreek en laat flippen:
<br>
<br>

```js

no.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-3");
    flipCardContainer.classList.add ("flip");
    console.log('NOPE')
});

info.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-2");
    flipCardContainer.classList.add ("flip");

    console.log('INFO')
});

yes.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-1");
    flipCardContainer.classList.add ("flip");

    console.log('YES')
});

```

