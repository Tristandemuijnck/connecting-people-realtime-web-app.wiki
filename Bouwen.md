# Setup
De bouwfase van dit project is begonnen met het opzetten van het project. Hier wordt gebruik gemaakt van de volgende commands:
* `npm init`
* `npm install express ejs nodemon dotenv`

Vervolgens hebben we de basis code in de server.js file gezet. Hieronder valt het importeren van benodigde functies uit packages, het instellen van de server en het opzetten van een index get.

```javascript
import express from "express";
import bodyParser from "body-parser"
```

```javascript
const server = express();

server.set("view engine", "ejs")
server.set("views", "./views")
server.set("port", process.env.PORT || 8000)

server.use(express.static("public"))
server.use(bodyParser.json())
server.use(bodyParser.urlencoded({extended: true}))

server.listen(server.get("port"), () => {
    console.log(`Application started on http://localhost:${server.get("port")}`)
})
```

```javascript
server.get("/", async (req, res) => {
    res.render("index")
})
```

Daarnaast hebben we de mappenstructuur opgezet met daarin:
* **Public** folder voor _assets_, _fonts_, _scripts_ & _styles_.
* **Views** folder voor alles wat te maken heeft met pages. Denk hierbij aan een _modules folder_, _partials folder_ en een _index.ejs_ file.
* **.gitignore** file om ervoor te zorgen dat de een aantal files en folders niet mee worden gestuurd met een commit, zoals de _node_modules_ folder.

# Styleguide

Vorige sprint waren we er niet aan toe gekomen om een living styleguide te maken voor onze wedstrijd. Deze sprint hebben aan de hand van onze ontwerpen in Figma een styleguide gemaakt. In Figma hebben een kleurgebruik afgesproken voor de website. Daarnaast hebben we de custom properties gebruikt om deze kleuren weer te kunnen geven op de website.

De volgende fonts en kleuren hebben wij gebruikt voor onze website. Deze staan in de styleguide beschreven.

![](@attachment/Clipboard_2023-06-01-21-23-34.png) ![](@attachment/Clipboard_2023-06-01-21-23-39.png)

Uiteindelijk hebben we een simpel ontwerp gemaakt voor het weergeven van ons kleurgebruik, lettertypes & iconen.

Link naar styleguide - https://ultitv-realtime-webapp.adaptable.app/styleguide

![](@attachment/Clipboard_2023-06-01-21-24-39.png)

# Sidemenu navigation

Natuurlijk is het handig om een navigatie menu te hebben in je website. Voor deze website was het belangrijk dat menu compact maar bruikbaar blijft. Er is erg veel data wat ten alle tijde zichtbaar moet blijven om de experience van het verslaggeven te verbeteren.

Om dit probleem op te lossen is er een ontwerp gemaakt voor een dicht- en opengeklapt navigatie menu. Hierbij hebben we gebruik gemaakt van icoontjes om in een dichtgeklapt menu nog steeds de navigatie opties te kunnen visualiseren.

Voor de icoontjes hebben we svg's gebruikt. 

<img width="300" alt="image" src="https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/assets/43402897/0f038741-3b6d-4b02-87f9-455234a8521f">

Snelkoppeling naar de destbetreffende schets: 
https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/wiki/Ontwerpen/_edit#navigatie-menu


# Commentate view
De volgende onderdelen zijn aangepast/toegevoegd op de commentate view page.

## Heading
Bovenaan de commentate view komt een heading te staan met scrollende tekst. Deze tekst bevat info over de game die op dat moment wordt gespeeld. Denk hierbij aan het veld waar op wordt gespeeld, de divisie, game status en broadcaster. 

Hier gebruiken we de volgende html code voor. 

```html
<section class="header component">
    <img src="/assets/logo.svg" alt="Commentary source logo" class="logo-sm">
    <div class="scroll-text-container">
        <div class="scroll-text">
            <span><%- gameData.games[0].field %> -</span>
            <span><%- gameData.games[0].broadcaster %> -</span>
            <span><%- gameData.games[0].division %> -</span>
            <span><%- gameData.games[0].gameStatus %> -</span>
        </div>

        <div class="scroll-text">
            <span><%- gameData.games[0].field %> -</span>
            <span><%- gameData.games[0].broadcaster %> -</span>
            <span><%- gameData.games[0].division %> -</span>
            <span><%- gameData.games[0].gameStatus %> -</span>
        </div>

        <div class="scroll-text">
            <span><%- gameData.games[0].field %> -</span>
            <span><%- gameData.games[0].broadcaster %> -</span>
            <span><%- gameData.games[0].division %> -</span>
            <span><%- gameData.games[0].gameStatus %> -</span>
        </div>
    </div>
    <p class="live-icon">Live</p>
</section>
```
Vervolgens maken we in css gebruik van een animatie om de tekst oneindig te laten scrollen. Het is van belang om 3 keer dezelfde html te gebruiken, omdat de tekst anders niet genoeg tijd heeft om weer rechts aan te sluiten. 

```css
.scroll-text{
    animation: scrollText 10s linear infinite;
}

@keyframes scrollText{
    from{
        transform: translateX(0);
    }
    to{
        transform: translateX(-100%);
    }
}
```

## Gamescore & Team info

Het design van de weergave van de score is veranderd met het nieuwe ontwerp. In de Gamescore komt ook data uit de API. De scores van beide teams, de teamnamen en uiteindelijk ook de teamlogo's.

```html
<div class="wrapper">
<!-- Display Flex & Row & space between-->
	<div class="logo">
		<img src="/assets/leeuwen.svg">
		<span class="team-name"><%- gameData.games[0].team1.name %></span>
	</div>
	<div class="score">
		<% let team1Score %>
		<% let team2Score %>

		<!-- Check if points array has content -->
		<% if (gameStats.stats[0].point.length > 0) { %>
		<!-- Get last index of stats point array -->
		<%  let lastPointIndex = gameStats.stats[0].point.length - 1
			team1Score = gameStats.stats[0].point[lastPointIndex].team1Score ?? 0
			team2Score = gameStats.stats[0].point[lastPointIndex].team2Score ?? 0
		} else {
			team1Score = 0
			team2Score = 0
		} %>

		<span class="scored-point" id="scoredPointTeam1"><%- team1Score %></span>
		<span>-</span>
		<span class="scored-point" id="scoredPointTeam2"><%- team2Score %></span>
	</div>
	<div class="logo">
		<img src="/assets/goudvissen.svg">
		<span class="team-name"><%- gameData.games[0].team2.name %></span>
	</div>
</div>
```

De data van de scores en teamnamen is afkomstig van `/stat` endpoint uit de database. Hier wordt eerst gekeken met een `if-statement` of er punten bestaan. Daarna wordt het laatste punt gepakt en weergegeven op de website.

De Gamescore heeft ook een leuke real-time functionaliteit met Socket.io Beschreven 

## Player list
De player list is onderverdeeld in 2 delen. De players van team 1 en de players van team 2. Elke player krijgt een eigen card, of in dit geval een 'row', met daarin het rugnummer, de naam en de statistieken van de player tijdens de wedstrijd. 

Tijdens het maken van de player list zijn we er achter gekomen dat het handig is om beide teams van elkaar gescheiden te houden. Dit zorgt ervoor dat het schuiven binnen de layout makkelijker wordt. We hebben hier de volgende modules voor gebruikt:
* TeamOne - Alle spelers uit team 1
* TeamTwo - Alle spelers uit team 2
* Actions - Statistieken van een speler tijdens een wedstrijd

Het plaatsen van een module binnen de pagina gaat als volgt:
```javascript
// Team one
<%- include('./modules/Commentate/Players/TeamOne', {gameData, playerData}) %>
```
De data binnen de player list modules komt uit de ultitv api. Deze data kan met de volgende code worden opgehaald:
```javascript
// Api url
const apiUrl = "https://ultitv-api.netlify.app/api/v2"

// Api call function
async function dataFetch(url) {
    const data = await fetch(url)
        .then((response) => response.json())
        .catch((error) => error)
    return data
}
```
Deze data kan vervolgens meegestuurd worden naar de juiste page met behulp van een route.

```javascript
server.get("/commentate", async (req, res) => {
    const gameData = await dataFetch(`${apiUrl}/games?id=111`)
    const playerData = await dataFetch(`${apiUrl}/players?orderBy=jerseyNumber&direction=ASC&first=100`)
    const gameStats = await dataFetch(`${apiUrl}/stats?id=111`)

    const allTeams = await dataFetch(`${apiUrl}/teams`)
    const questionData = await dataFetch(`${apiUrl}/questions?type=Player`)

    res.render("commentate", {
		gameData,
		playerData,
		gameStats,
		allTeams,
		questionData
    })
})
```
Met deze data kunnen we nu per speler het rugnummer, de naam en de statistieken weergeven.

Als eerst maken we gebruik van de `filter` functie binnen javascript. Deze functie zorgt ervoor dat we een nieuwe array kunnen maken met de data die we willen hebben. In het geval van de team 1 players list zijn dit alle spelers die bij team 1 horen.

```javascript
// Get all players from team 1
<% const team1Players = playerData.players.filter(player => player.team.name === gameData.games[0].team1.name) %>
```

Vervolgens maken we gebruik van een `forEach` loop om door de gemaakt array van team 1 players te loopen. 
```javascript
<% team1Players.forEach(player => { %>
	<!-- Player row -->
	<button class="player-card">
		<div class="card-left">
			<p class="player-number"><%- player.jerseyNumber %></p>
			<p class="player-name"><%- player.name %></p>
		</div>
		<div class="card-right">
			<div class="actions">
				<%- include('./Actions', { player: player, gameStats }) %>
			</div>
		</div>
	</button>
```
## Player statistics
De player statistics staan in een aparte module genaamd 'Actions'. Dit houdt de code overzichtelijk en makkelijk aan te passen. We kunnen het player object en de benodigde statistieken data meegeven met de volgende line code:

```javascript
<%- include('./Actions', { player: player, gameStats }) %>
```
Binnen Actions maken we voor elke statistiek een variabele aan.

* Goals - Het ophalen van het totaal aantal goals per speler in een wedstrijd wordt gedaan met de `filter` functie. Vervolgens gebruik ik `.length` om het aantal elementen binnen de array bij elkaar op te tellen, om zo tot een totaal aantal goals te komen.
* Assists - Dit zelfde principe passen we toe voor het berekenen van het aantal assists.

```javascript
let goal = gameStats.stats[0].point.filter(pt => pt.scoredBy.id === player.id).length ?? 0
let assist = gameStats.stats[0].point.filter(pt => pt.assistBy.id === player.id).length ?? 0
```

Het berekenen van blocks en turnovers is iets complexer, omdat dit velden betreft die uit meerdere waardes kunnen bestaan.

We gebruiken de `reduce` functie om de waardes binnen de array bij elkaar op te tellen. De waarde is afhankelijk van het feit dat er een block heeft plaatsgevonden. Als er een block heeft plaatsgevonden wordt er gekeken naar hoeveel blocks er zijn gedaan. Dit wordt gedaan met behulp van de `filter` functie in combinatie met de `.length` functie, net zoals dat wordt gedaan bij de goals en assists. Voor turnovers geldt hetzelfde principe, `reduce` om op te tellen en `filter` om het aantal te vinden om op te tellen.

```javascript
let block = gameStats.stats[0].point.reduce((count, pt) => {
    return (pt.blockPlayers ? count = count + pt.blockPlayers.filter(bp => bp.id === player.id).length : count = 0)
}, 0)

let turnover = gameStats.stats[0].point.reduce((count, pt) => {
    return (pt.turnoverPlayers ? count = count + pt.turnoverPlayers.filter(tp => tp.id === player.id).length : count = 0)
}, 0)
```

Nu alle variabele een juiste waarde hebben gekregen kunnen we beginnen met het printen van deze statistieken. We maken een array aan van 'actions'. Hierin staan de 4 verschillende variabelen.

```javascript
const actions = ["goal", "assist", "block", "turnover"] 
```

Deze waardes binnen de array gebruiken we vervolgens in een `forEach` loop. Reden voor de array is het efficient maken van de `forEach` loop. Het is de bedoeling dat statistieken die een waarde hebben van 0, doorzichtig worden. Dit bereiken we met het gebruiken van een if statement om te checken of het getal hoger is dan 0. Ook maken we gebruik van de `eval` functie. Deze zorgt ervoor dat we strings om kunnen zetten naar bruikbare variabele. Dit zorgt ervoor dat we maar 1 if statement hoeven te schrijven i.p.v. 1 voor elke statistiek.

```javascript
actions.forEach(action => {
    if (eval(action) > 0) { %>
        <p class="action <%- action %>"><%- eval(action) %></p>
    <% } else { %>
        <p class="action <%- action %> reduced-opacity"><%- eval(action) %></p>
    <% }
})
```

## Player legend
De player legend wordt gebruikt om context te geven voor de kleuren die gebruikt worden binnen de player statistieken. De legend heeft de volgende html structuur: 

```html
<section class="legend component">
    <div class="legend-items">
        <div class="legend-item goal">Goals</div>
        <div class="legend-item assist">Assists</div>
        <div class="legend-item block">Blocks</div>
        <div class="legend-item turnover">Turnovers</div>
    </div>
</section>
```

## Player facts
Een commentator kan tijdens de wedstrijd feiten vertellen over de verschillende spelers. Hier is een aparte modal voor gemaakt, zodat een commentator op elk moment een speler kan aanklikken en snel feiten kan zien over deze speler. 

Deze modal is gemaakt met behulp van de `dialog` tag in html. Deze zorgt ervoor dat we op een simpele manier een modal kunnen maken. Het modal component wordt in de `forEach` loop van de player card geplaatst en het player object wordt meegestuurd met het component.

```javascript
<%- include('./FactsModal', { player }) %>
```

Binnen deze dialog gebruiken we een `if` statement om te checken of er facts beschikbaar zijn voor een speler. Als dit niet het geval is komt de tekst 'No facts available' tevoorschijn. Als er wel facts beschikbaar zijn wordt er met een `forEach` loop door de verschillende facts gelooped. In de facts card wordt dan de vraag en het antwoord weergegeven.

```javascript
<div class="dialog-content">
    <% if (player.facts.length > 0){ %>
        <% player.facts.forEach(fact => { %>
            <div class="fact-group">
                <div class="fact-title">
                    <p><%- fact.question.title %></p>
                </div>
                <div class="fact-answer">
                    <p><%- fact.answer %></p>
                </div>
            </div>
        <% }) %>
    <% } else { %>
        <div class="fact-group">
            <div class="fact-title">
                <p>No facts available</p>
            </div>
        </div>
    <% } %>
</div>
```

## Scoreboard
Het scoreboard component is verantwoordelijk voor het weergeven van score informatie tijdens een goal. We zijn begonnen met het maken van een legenda voor het scoreboard. Deze geeft de verschillende classes van een goal weer. 

```html
<div class="sb-legend">
        <button type="button" class="info-button" id="sb-legend-btn">i</button>
        <div class="sb-legend-content">
            <div class="sb-legend-item">
                <img src="/assets/hold.svg" alt="Hold icon">
                <p>Hold</p>
            </div>

            <div class="sb-legend-item">
                <img src="/assets/broken.svg" alt="Broken icon">
                <p>Broken</p>
            </div>

            <div class="sb-legend-item">
                <img src="/assets/conceded.svg" alt="Conceded icon">
                <p>Conceded</p>
            </div>

            <div class="sb-legend-item">
                <img src="/assets/break.svg" alt="Break icon">
                <p>Break</p>
            </div>
        </div>
    </div>
```

Vervolgens zijn we aan de slag gegaan met het maken van de html voor de aparte rows die worden weergegeven per goal. Hier wordt de naam weergegeven van de speler die heeft gescoord, de stand op dat moment en de class van de goal met bijbehorend icon.

```javascript
<div class="scoreboard-item">
    <div class="scoreboard-team">
        <p><%- scorePoint.scoredBy.name %></p>
    </div>

    <div class="point">
        <p><span><%- scorePoint.team1Score %></span>-<span><%- scorePoint.team2Score %></span></p>
    </div>

    <div class="sb-class-icon">
        <img src="/assets/<%- teamOneClass %>.svg" alt="<%- teamOneClass %> icon">
    </div>
</div>
```

Deze rows worden weergegeven met behulp van een `forEach` loop door de array met alle gescoorde punten. 

```javascript
<% gameStats.stats[0].point.forEach(scorePoint => { %>
```

We maken gebruik van een `switch` statement om de juist class per goal te bepalen. Beide teams hebben een eigen `switch`, omdat de class per goal ligt aan het feit of een team op offence of defence is gestart. 

```javascript
// Switch for Team 1 class
<% switch (scorePoint.team1Class) {
    case "hold":
        teamOneClass = "hold"
        break;

    case "broken":
        teamOneClass = "broken"
        break;

    case "conceded":
        teamOneClass = "conceded"
        break;

    case "break":
        teamOneClass = "break"
        break;

    default:
        break;
} %>
```

### Empty state
Er staat niet altijd een item op het scoreboard. Dit is bijvoorbeeld het geval als een game net is begonnen en er nog niet is gescoord. Dit hebben we opgelost met een empty state. Hier geven we het volgende bericht weer: 

```html
<!-- No goal scored yet -->
<p class="scoreboard-item no-content">Game has not started yet.<br> Points will be displayed here</p>
```

## Score point input
Tijdens een wedstrijd moet er een mogelijkheid zijn om een goal in te voeren. Hier hebben wij het volgende formulier voor gemaakt: 

```javascript
<form class="add-point-form" action="/addpoint" method="post" name="addPointForm" id="addPointForm">
    <div class="form-content">
        <div class="form-group">
            <label for="startedOnOffence">Team on offence</label>
            <select name="startedOnOffence" id="startedOnOffence" required>
                <option disabled selected>--- Select ---</option>
                <option value="<%- gameData.games[0].team1.id %>"><%- gameData.games[0].team1.name %></option>
                <option value="<%- gameData.games[0].team2.id %>"><%- gameData.games[0].team2.name %></option>
            </select>
        </div>

        <div class="form-group">
            <label for="startedOnDefence">Team on defence</label>
            <select name="startedOnDefence" id="startedOnDefence" required>
                <option disabled selected>--- Select ---</option>
                <option value="<%- gameData.games[0].team1.id %>"><%- gameData.games[0].team1.name %></option>
                <option value="<%- gameData.games[0].team2.id %>"><%- gameData.games[0].team2.name %></option>
            </select>
        </div>

        <div class="form-group">
            <label for="team1Score">Team 1 score</label>
            <input type="number" name="team1Score" id="team1Score" required min="0">
        </div>

        <div class="form-group">
            <label for="team2Score">Team 2 score</label>
            <input type="number" name="team2Score" id="team2Score" required min="0">
        </div>

        <div class="form-group">
            <label for="scored">Team scored</label>
            <select name="scored" id="scored" required>
                <option disabled selected>--- Select ---</option>
                <option value="<%- gameData.games[0].team1.id %>"><%- gameData.games[0].team1.name %></option>
                <option value="<%- gameData.games[0].team2.id %>"><%- gameData.games[0].team2.name %></option>
            </select>
        </div>
    </div>
    <input class="form-submit point-submit" type="submit" value="Add Point" id="form-submit-btn">
</form>
```

Binnen deze form zijn een aantal velden die javascript nodig hebben om data weer te geven. De "Scored by" & "Assist by" `select` heeft bijvoorbeeld de namen nodig van alle spelers in team 1 en team 2. Dit hebben wij gefiltered uit de api data met behulp van de `filter` functie. 

```javascript
<% const players = playerData.players.filter(player => player.team.name === gameData.games[0].team1.name || player.team.name === gameData.games[0].team2.name) %>
```
Vervolgens hebben we met een `forEach` loop een `select` input gemaakt om door de players array heen te loopen.

```html
<select name="scoredBy" id="scoredBy" required>
    <option disabled selected>--- Select ---</option>
    <% players.forEach(player => { %>
        <option value="<%- player.id %>"><%- player.name %></option>
    <% }) %>
</select>
```

Naast de zichtbare input fields zijn er een aantal `hidden` input fields met benodigde informatie voor een succesvolle `POST` naar de api.

```html
<input type="text" name="gameId" id="gameId" value="<%- gameData.games[0].gameId %>" hidden>
<input type="text" name="team1Id" id="team1Id" value="<%- gameData.games[0].team1.id %>" hidden>
<input type="text" name="team2Id" id="team2Id" value="<%- gameData.games[0].team2.id %>" hidden>
<input type="text" name="team1Class" id="team1Class" value="" hidden>
<input type="text" name="team2Class" id="team2Class" value="" hidden>
<input type="text" name="team1OorD" id="team1OorD" value="" hidden>
<input type="text" name="team2OorD" id="team2OorD" value="" hidden>
<input type="text" name="stat" id="stat" value="<%- gameStats.stats[0].id %>" hidden>
```

### Server side add point POST
De server side van deze POST ziet er als volgt uit:

```js
server.post("/addpoint", async (req, res) => {
```
Dit zorgt ervoor dat er wordt geluister naar de post method van het formulier. De inhoud van het formulier is vervolgens beschikbaar onder het `req.body` object.

Voor het succesvol posten van de data naar de api is het van belang dat de data voldoet aan de correcte types. Een aantal fields zijn numbers/int. Deze kunnen we converten van string naar numbers/int met `Number(req.body.team1Score)`. 

Daarnaast zijn er nog een aantal lege fields die moeten worden ingevuld. Hier hebben wij een aantal `if` statements voor geschreven. Hier volgen een aantal voorbeelden van deze statements:

```js
// Team 1 Start offence && goal
if (req.body.startedOnOffence === req.body.team1Id && req.body.scored === req.body.team1Id){
  req.body.team1Class = "hold"
}

// Team 1 Start offence && goal against
if (req.body.startedOnOffence === req.body.team1Id && req.body.scored === req.body.team2Id){
  req.body.team1Class = "break"
}

// Check for start on offence or defence
if (req.body.startedOnOffence === req.body.team1Id){
  req.body.team1OorD = "O"
  req.body.team2OorD = "D"
} else {
  req.body.team1OorD = "D"
  req.body.team2OorD = "O"
}
```

Nu we de juiste data hebben kunnen we een `postData` object maken met alle data.

```js
const postData = {
  "startedOnOffence": req.body.startedOnOffence,
  "startedOnDefence": req.body.startedOnDefence,
  "scored": req.body.scored,
  "team1Score": req.body.team1Score,
  "team2Score": req.body.team2Score,
  "scoredBy": req.body.scoredBy,
  "assistBy": req.body.assistBy,
  "team1Class": req.body.team1Class,
  "team2Class": req.body.team2Class,
  "team1OorD": req.body.team1OorD,
  "team2OorD": req.body.team2OorD,
  "stat": req.body.stat
}
```

Vervolgens kunnen we deze data posten naar de api.

```js
postJson(postPointUrl, postData).then((data) => {
  let newPoint = postData

  if (data.status == 200) {
    res.redirect("/commentate/" + req.body.gameId)
    console.log("Status 200: Done!")
  } else if (data.status == 400) {
    const errormessage = `${data.message}`
    const newPointMsg = {
      error: errormessage,
      values: newPoint
    }
    console.error("Status 400:" + errormessage)
  } else if (data.status == 500) {
    const errormessage = `${data.message}`
    const newPointMsg = {
      error: errormessage,
      values: newPoint
    }
    console.error("Status 500:" + errormessage)
  }
})
```

## Component navigation

# Schedule
De schedule page is verantwoordelijk voor het weergeven van aankomende wedstrijden. We hebben hier de volgende html voor gebruikt: 

```html
<section class="schedule component">
  <h1 class="schedule-heading">Tournament Schedule</h1>

  <!-- First row games -->
  <div class="schedule-row">
    <h2 class="schedule-date">01 WED</h2>

    <!-- Game cards -->
    <div class="game-cards">
      <% allGames.games.forEach(game => { %>
      <!-- Game card -->
      <%- include('./modules/Schedule/GameCard', { game }) %> <% }) %>
    </div>
  </div>

  <!-- Second row games -->
  <div class="schedule-row">
    <h2 class="schedule-date">02 THU</h2>
    <!-- Game cards -->
    <div class="game-cards">
      <% allGames.games.forEach(game => { %>
      <!-- Game card -->
      <%- include('./modules/Schedule/GameCard', { game }) %> <% }) %>
    </div>
  </div>
</section>
```
Op dit moment zijn de games nog niet gesorteerd per datum, omdat dit niet een field is binnen de api om op te filteren. Dit kan in een latere fase van dit project toegevoegd worden. 

De game cards worden met een `forEach` in de "schedule-row" gezet. De cards bevatten informatie over het veld, de game ID, de divisie en de game status. Ook worden de teams weergegeven met hun logo en naam. 

```html
<div class="game-card">
    <!-- Top of game card -->
    <div class="card-top">
        <div class="card-top-left">
            <img src="./assets/leeuwen.svg" alt="Team 1 logo" class="team-logo">
            <p class="team-name"><%- game.team1.name %></p>
        </div>

        <div class="card-top-center">
            <p>VS</p>
        </div>

        <div class="card-top-right">
            <img src="./assets/goudvissen.svg" alt="Team 2 logo" class="team-logo">
            <p class="team-name"><%- game.team2.name %></p>
        </div>
    </div>

    <!-- Middle of game card -->
    <div class="card-divider"></div>


    <!-- Bottom of game card -->
    <div class="card-bottom">
        <div class="card-tags">
            <p class="tag"><%- game.division %></p>
            <p class="tag"><%- game.gameId %></p>
            <p class="tag"><%- game.field %></p>
            <p class="tag"><%- game.gameStatus %></p>
        </div>

        <div class="card-buttons">
            <a class="card-link" href="">
                <img src="./assets/stats.svg" alt="Stats icon" class="card-btn-svg">
                Stats
            </a>
            <a class="card-link" href="/commentate/<%- game.gameId %>">
                <img src="./assets/commentate.svg" alt="Commentate icon" class="card-btn-svg">
                Commentate
            </a>
        </div>
    </div>
</div>
```

# Teams
De teams page laat alle bestaande teams zien. We hebben hier de volgende html voor gebruikt:

```html
<section class="teams component">
    <div class="teams-header">
        <h1 class="teams-heading">Teams</h1>
        <div class="teams-buttons">
            <div class="filter-buttons">
                <button class="filter-btn assist">All</button>
                <button class="filter-btn goal">Mixed</button>
            </div>
            <a class="card-link" href="/addteam">+ Add Team</a>
        </div>
    </div>

    <div class="team-cards">
        <% allTeams.teams.forEach(team => { %>
            <!-- Team card -->
            <%- include('./modules/Teams/TeamCard', { team }) %>
        <% }) %>
    </div>
</section>
```
Ook hier wordt met een `forEach` loop door alle teams gelooped. Binnen de gamecard wordt het team logo, de teamnaam, iso3 en seeding weergegeven.

## Players
De players list geeft alle players binnen een team weer. Deze list is dan ook verbonden aan een team ID. Het players component ziet er als volgt uit: 

```html
<section class="teams component scroll-y">
    <div class="teams-header">
        <h1 class="teams-heading">Players</h1>
        <div class="teams-buttons">
            <div class="filter-buttons">
                <button class="filter-btn assist">All</button>
                <button class="filter-btn goal">Mixed</button>
            </div>
            <a class="card-link" href="/addplayer">+ Add Player</a>
        </div>
    </div>

    <div class="player-cards">
        <% teamPlayers.forEach(player => { %>
            <!-- Player card -->
            <%- include('./modules/Players/PlayerCard', { player }) %>
        <% }) %>
    </div>
</section>
```
Elke player krijgt een eigen card, waar op geklikt kan worden om naar player details te gaan.

## Player details
De player details page bevat alle basisinformatie over een specifieke player, samen met enkele feiten over deze speler. Deze page is verbonden met de team page door middel van een player ID. 

```html
<div class="player-bio">
    <div class="detail-group">
        <h4>Name</h4>
        <p><%- playerData.players[0].name %></p>
    </div>
    <div class="detail-group">
        <h4>Jersey Number</h4>
        <p><%- playerData.players[0].jerseyNumber %></p>
    </div>
    <div class="detail-group">
        <h4>Gender</h4>
        <p><%- playerData.players[0].gender %></p>
    </div>
    <div class="detail-group">
        <h4>Height</h4>
        <p><%- playerData.players[0].height %></p>
    </div>
    <div class="detail-group">
        <h4>Pronounced</h4>
        <% if (playerData.players[0].pronounced == '' || typeof playerData.players[0].pronounced === "undefined" || playerData.players[0].pronouns === null  ) { %>
            <p>-</p>
        <% } else { %>
            <p><%- playerData.players[0].pronounced %></p>
        <% } %>
    </div>
    <div class="detail-group">
        <h4>Pronouns</h4>
        <% if (playerData.players[0].pronouns == '' || typeof playerData.players[0].pronouns === "undefined" || playerData.players[0].pronouns === null ) { %>
            <p>-</p>
        <% } else { %>
            <p><%- playerData.players[0].pronouns %></p>
        <% } %>
    </div>
</div>
```

```js
<div class="player-facts">
    <% if (playerData.players[0].facts.length > 0) { %>
        <% playerData.players[0].facts.forEach(fact => { %>
            <div class="fact">
                <h4><%- fact.question.title %></h4>
                <p><%- fact.answer %></p>
            </div>
        <% }) %>
    <% } else { %>
        <p>No facts added yet</p>
    <% } %>
</div>
```

# Forms
Dit project bevat een aantal formulieren. We hebben vijf functionerende formulieren waar informatie ingevoerd ingevuld en naar de database verstuurd kan worden.

## Team

Voor het maken van wedstrijden zijn er teams nodig. In dit formulier is het mogelijk om nieuw team aan te maken. Deze kunnen dan later gekoppeld aan een officiële wedstrijd.


De HTML van dit formulier is redelijk standaard. 
https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/blob/7b72d914ee62c1f0b77d371819a2110b1820435c/views/addteam.ejs#L10C3-L48

De afhandeling gebeurt na het klikken op de `Add team` knop. Dan wordt het formulier server-side afgehandeld met dit stuk code.

Een belangrijk stuk code hier is het aanpassen van de URL. Aangezien wij een eigen API gebruiken kunnen wij ook deze data in de database zetten, maar dan moet wel de goede endpoint aangesproken worden. De endpoint om nieuwe teams toe te voegen is `/teams`.

```Javascript
/* ------------------------------ Add team form ----------------------------- */
server.post("/teamform", async (req, res) => {
	const postTeamURL = apiUrl + "/teams";
	req.body.seeding = Number(req.body.seeding);
	console.log(req.body);

	postJson(postTeamURL, req.body).then((data) => {
		let newTeam = req.body;

		if (data.succes) {
			res.redirect("/?memberPosted=true");
		} else {
			const errormessage = `${data.message}: Mogelijk komt dit door de slug die al bestaat.`;
			const newteam = {
				error: errormessage,
				values: newTeam
			};
		}
	});
	res.redirect("/");
});
```

## Player

Het formulier van een nieuwe speler toevoegen gaat iets anders. Hier is de mogelijk om een speler gelijk aan een team te koppelen. De HTML blijft voornamelijk hetzelfde, los van de veldnamen. Het enige interessante in dit formulier is, is dat we API data hebben gerendered naar deze pagina om alle teams in het formulier weer te kunnen geven.

```Html
 <div class="form-group">
    <label for="team">Team *</label>
    <select name="team">
        <option disabled selected>--- Select ---</option>

        <!-- If statement to check whether teams exist -->
        <!-- For each loop to through each team -->
        <!-- new <option> for each team -->
        <!-- Else -> no team available? Create new team -->
        
        <% allTeams.teams.forEach(team => { %>
        <option value="<%- team.id %>"><%- team.name %></option>
        <% }) %>
    </select>
</div>
```

Door de `forEach` kunnen we een speler makkelijk aan een team toevoegen. 

## Player

Het formulier van een nieuwe speler toevoegen gaat iets anders. Hier is de mogelijk om een speler gelijk aan een team te koppelen. De HTML blijft voornamelijk hetzelfde, los van de veldnamen. Het enige interessante in dit formulier is, is dat we API data hebben gerendered naar deze pagina om alle teams in het formulier weer te kunnen geven.

```Html
 <div class="form-group">
    <label for="team">Team *</label>
    <select name="team">
        <option disabled selected>--- Select ---</option>

        <!-- If statement to check whether teams exist -->
        <!-- For each loop to through each team -->
        <!-- new <option> for each team -->
        <!-- Else -> no team available? Create new team -->
        
        <% allTeams.teams.forEach(team => { %>
        <option value="<%- team.id %>"><%- team.name %></option>
        <% }) %>
    </select>
</div>
```

Door de `forEach` kunnen we een speler makkelijk aan een team toevoegen. 

## Player fact

Dit formulier kan worden ingevuld via een `playerID`. Bij een speler kunnen `Facts` of feiten worden toegevoegd. Een feit is gekoppeld aan een `Question` of vraag.

```html
<form class="add-team-form" action="/factform" method="post" name="addPlayerFactForm">
    <div class="form-content">
        <div class="form-group">
            <label for="question">Question</label>
            <select name="question" id="question">
                <% questions.forEach(question => { %>
                    <option value="<%- question.id %>"><%- question.title %></option>
                <% }) %>
            </select>
        </div>

        <div class="form-group">
            <label for="answer">Answer</label>
            <input type="text" name="answer" id="answer" value="">
        </div>

        <input type="text" name="reference" value="<%- playerID %>" hidden>
    </div>
    <input class="form-submit" type="submit" value="Add Fact">
</form>
```

In de form staat een `forEach` om alle `Questions` uit de database te halen. Deze worden gestopt in een `<option>` zodat er keuze is om een van de questions te selecteren.

## Question

De laatste en simpelste form bestaat uit twee velden. Hier wordt een nieuwe question aangemaakt die aan spelers gekoppeld kunnen worden. In eerste instantie was het idee dat een Question aan een speler of een team gekoppeld kon worden. Maar wegens database complicaties was dat niet mogelijk voor dit tijdsbestek.

# Socket IO
Binnen dit project hebben wij gebruik gemaakt van SocketIO om een realtime webapp te maken voor UltiTV. We zijn begonnen met het opzetten van een verbinding. 

```js
const http = createServer(server)
const io = new Server(http, {
	connectionStateRecovery: {
		maxDisconnectionDuration: 2 * 60 * 1000, // 2 minutes
		skipMiddlewares: true,
	},
})
```

Vervolgens hebben we een aantal events geschreven, zoals een connect, nieuwe goal of disconnect.

```js
io.on('connection', (socket) => {
	console.log('a user connected')

	socket.on('score update', (score) => {
		io.emit('score update', score)
	})

	socket.on('scoreboard update', (scoreboard) => {
		io.emit('scoreboard update', scoreboard)
	})

	socket.on('disconnect', () => {
		console.log('user disconnected')
	})
})
```

Bovenstaande code is alle benodigde server-side code voor socketIO binnen dit project. Nu rest ons alleen de client-side.

We beginnen met een connectie met socketIO. Waarna we kunnen beginnen met aparte usecases voor socketIO binnen dit project.

```js
const socket = io({
    reconnectionAttempts: 2,
})
```

## Score update
Het score input formulier is verbonden met socketIO, zodat alle verbonden clients een score update ontvangen op het moment dat er wordt gescoord. 

De database achter deze webapp heeft enige vertraging wat betreft het weergeven van nieuwe data. Dit hebben wij opgelost door een `eventListener` op het formulier toe te passen. Hier hebben wij een `preventDefault()` op gezet om ervoor te zorgen dat de pagina niet wordt gerefreshed. (Dit zorgt ervoor dat de connectie met SocketIO verloren gaat.)

Om ervoor te zorgen dat wij toch de nieuwe score weer kunnen geven gebruiken wij de volgende `emit`: 

```js
// Emit score update
socket.emit("score update", socketData)

// Score update functie
socket.on("score update", (score) => {
    const scoreField1 = document.getElementById("scoredPointTeam1")
    const scoreField2 = document.getElementById("scoredPointTeam2")
    scoreField1.innerHTML = score.team1Score
    scoreField2.innerHTML = score.team2Score
})
```
Hiermee veranderen wij de text binnen de html naar de nieuwe waardes. 

Naast de score moet ook het scoreboard met aparte info per goal bijgewerkt worden. 

```js
// Emit scoreboard update
socket.emit("scoreboard update", scoreboardData)

// Scoreboard update functie
socket.on("scoreboard update", (scoreboard) => {
    scoreboardElement.insertAdjacentHTML("beforeend", scoreboard)
})
```

Het invullen van data in een apart scoreboardElement(Goal) doen we met een aantal if statements. Deze zorgen ervoor dat we de juiste class en bijbehorende icons kunnen weergeven.

```js
// Team 1 Start offence && goal
if (startedOnOffence === team1Id && teamScored === team1Id){
  team1Class = "hold"
}

// Team 1 Start offence && goal against
if (startedOnOffence === team1Id && teamScored === team2Id){
  team1Class = "break"
}
```

Vervolgens checken we wie er heeft gescoord om er voor te zorgen dat de naam aan de juiste kant van het scoreboardElement komt te staan. Hier komen aan het einde van de if statement bovenstaande `emit` functies terug

```js
if(teamScored == team1Id){
    team1Score++

    let socketData = {
        team1Score: team1Score,
        team2Score: team2Score
    }

    let scoreboardData = `
        <div class='scoreboard-item'>
            <div class='scoreboard-team'>
                <p>${scoredByName}</p>
            </div>
            <div class="point">
                <p><span>${team1Score}</span>-<span>${team2Score}</span></p>
            </div>
            <div class="sb-class-icon">
                <img src="/assets/${team1Class}.svg" alt="${team1Class} icon">
            </div>
        </div>
    `

    // Emit score update
    socket.emit("score update", socketData)

    // Emit scoreboard update
    socket.emit("scoreboard update", scoreboardData)
}
```

Nu alle data juist wordt weergegeven op de client-side kunnen we de data uit het formulier versturen naar de server-side. Dit doen wij met een `fetch`. We maken gebruik van een `FormData` object om alle data mee te sturen met de `fetch`.

```js
const formData = new FormData(form)
const searchParams = new URLSearchParams(formData)

// Form submit
fetch(form.action, {
    method: form.method,
    body: searchParams
})
```

## SocketIO Connection
Naast webapp specifieke functionaliteiten hebben we ook een aantal connection listeners toegepast binnen socketIO.

### Error
Als de verbinding met SocketIO verloren gaat wordt het volgende stuk code uitgevoerd. We zorgen ervoor dat het formulier niet meer kan worden verstuurd door de button uit te schakelen en de value te veranderen naar "Connection lost".

```js
socket.io.on("error", (error) => {
  submitBtn.setAttribute("disabled", "")
  submitBtn.value = "Connection lost"
  submitBtn.classList.add("form-disabled")
})
```

### Reconnect
SocketIO heeft als backup Long-polling. Dit houdt in dat er elke x seconden een request wordt gestuurd om te kijken of er weer verbinding is met de SocketIO server. Als dit succesvol is wordt de volgende code uitgevoerd.

```js
socket.io.on("reconnect", (attempt) => {
    submitBtn.removeAttribute("disabled")
    submitBtn.value = "Add point"
    submitBtn.classList.remove("form-disabled")
    reconnectBtn.classList.add("hide")
    console.log("Reconnected!")
})
```
Het formulier kan weer verstuurd worden en de text verandert weer terug naar "Add Point".

Als het reconnecten niet lukt wordt de volgende code uitgevoerd.

```js
socket.io.on("reconnect_failed", () => {
    console.log("Reconnect failed!")
    form.classList.toggle("hide")
    reconnectBtn.classList.remove("hide")
})
```

Het formulier verdwijnt en er komt een reconnect button tevoorschijn.