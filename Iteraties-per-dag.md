# Vindt hier alle gewerkte dagen 

***

## Dag 1: 4-3-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Wij hebben een briefing gehad met OBA, hier hebben wij direct een debriefing over geschreven [Bekijk hier](https://github.com/TomDeeterink1/server-side-rendering-server-side-website/wiki/1.-Analyseren#de-opdracht)
* We hebben met het team ook een sitemap gemaakt [Bekijk hier](https://github.com/TomDeeterink1/server-side-rendering-server-side-website/wiki/2.-Ontwerpen#sitemap)

Ook ben ik vandaag begonnen aan het ontwerpen van mijn pagina in Figma.

## Dag 2: 5-3-2024
**Belangrijke punten die ik vandaag gedaan heb** 
* Ik heb een desktop design gemaakt voor de opdracht [Bekijk hier](https://www.figma.com/file/bbTDxKkMbrvHBXNqf05dZa/Oba-pages?type=design&node-id=0%3A1&mode=design&t=naHIkEb7sclwNseA-1)
* Ik heb een mobile design gemaakt voor de opdracht [Bekijk hier](https://www.figma.com/file/bbTDxKkMbrvHBXNqf05dZa/Oba-pages?type=design&node-id=0%3A1&mode=design&t=naHIkEb7sclwNseA-1)
* Ik heb verder gewerkt aan de wiki en documentatie.

## Dag 3: 6-3-2024
**Belangrijke punten die ik vandaag gedaan heb** 
* Vandaag heb ik gewerkt aan het opbouwen van de `server.js`.
* Ik heb vandaag ook mijn mappen structuur gemaakt.
* Ook ben ik bezig geweest met het team om een database te maken.

## Dag 4: 7-3-2024
**Belangrijke punten die ik vandaag gedaan heb** 
* vandaag heb ik grote stappen gemaakt in het bouwen van de pagina, ik heb de basis van de overview page gemaakt. Dit bestaat uit 3 carousels, die met buttons bedient kunnen worden. Ook heb ik hier een ejs functie gebruikt om json data te filteren:
```ejs
 <div class="carousel">
        <% data.forEach(book => { %>
            <% if(book.item_type == "book") { %>
                <div class="card" >
                    <div class="upper-card">
                        <img src="https://fdnd-agency.directus.app/assets/<%= book.afbeelding %>" alt="">
                    </div>
                    <div class="lower-card">
                        <a href= "/detail/<%= book.id %>"> <%= book.title %></a>
                    </div>
                </div>  
                <% } %>
                <% }) %> 
    </div>
```

* Ik heb de pagina's linkbaar gemaakt, waardoor elk item een eigen detail page heeft:
```js
// Maak een GET route voor een detailpagina met een request parameter id
app.get('/detail/:id', function (request, response) {
    // Gebruik de request parameter id en haal de juiste persoon uit de WHOIS API op
    fetchJson('https://fdnd-agency.directus.app/items/oba_item' + request.params.id).then((apiData) => {
      // Render detail.ejs uit de views map en geef de opgehaalde data mee als variable, genaamd person
      response.render('detail', {detail: apiData.data } )
    })
  })

app.get('/detail/:id', function (request, response) {
    response.render(303, '/detail/' + request.params.id)
  })


```

```ejs
<a href= "/detail/<%= book.id %>"> <%= book.title %></a>

```
## Dag 5: 11-3-2024
**Belangrijke punten die ik vandaag gedaan heb** 
* Refactored code, dit heb ik toegepast op mijn volledige project. Zo ziet de code er een stuk cleaner uit, en zorg ik voor een structuur.
Hier heb ik 10-30 lines code mee gered.

* Ik heb mijn server code veranderd voor de detailpagina, waardoor de data goed doorkomt.
```js
app.get('/detail/:id', function (request, response) {
    // Gebruik de request parameter id en haal de juiste persoon uit de WHOIS API op
    fetchJson(`https://fdnd-agency.directus.app/items/oba_item/${request.params.id}`).then((items) => {
    response.render('detail', { items: items.data} );
})

```

Verder heb ik gewerkt aan de carousel op de detail page, helaas is deze nog niet helemaal goed werkend.
```ejs
    <section id="carousel-detail" class="carousel--component">
        <h2>Boeken</h2>
        <% if (items && items.length) { %>
            <div class="carousel">
                <% items.forEach(item => { %>
                    <% if (item.item_type === "book") { %>
                        <div class="card">
                            <div class="upper-card">
                                <img src="https://fdnd-agency.directus.app/assets/<%= item.afbeelding %>" alt="">
                            </div>
                            <div class="lower-card">
                                <a href="/detail/<%= item.id %>"><%= item.title %></a>
                            </div>
                        </div>
                    <% } %>
                <% }) %>
            </div>
        <% } else { %>
            <p>No items found.</p>
        <% } %>
        <div class="carousel--buttons">
            <button class="next">previous</button>
            <button class="previous">next</button>
        </div>
    </section>

```

## Dag 6/7: 14-3-2024
**Belangrijke punten die ik vandaag gedaan heb** 
Vandaag hebben wij een sprint review met de opdracht gever gehad, hier kwamen de volgende punten uit:
* Graag de carousel button met icons bepalen in plaats van next en previeus.
* Graag een overview maken voor verschillende familieleden.
* De zoekbalk graag los in de header, zodat hij goed bereikbaar is.
* Fonts aanpassen naar het juiste font van OBA
* Site flow veranderen naar nader besproken model.


Ook heb ik hier op een nieuwe sitemap gemaakt, die moet helpen bij de volgende sprint:

<img width="1035" alt="sitemap new" src="https://github.com/TomDeeterink1/server-side-rendering-server-side-website/assets/144009665/0e3e39d5-31a7-4f03-abb2-61ab65ec2f0f">

