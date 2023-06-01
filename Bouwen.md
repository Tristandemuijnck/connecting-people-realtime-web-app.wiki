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

# Sidemenu navigation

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

## Player list

## Player statistics

## Player legend

## Player facts

## Scoreboard

## Score point input

## Component navigation

# Schedule
De schedule page is verantwoordelijk voor het weergeven van aankomende wedstrijden.

# Teams
De teams page laat alle bestaande teams zien. 

## Players

## Player details

# Forms
Dit project bevat een aantal formulieren.

## Team

## Player

## Player fact

## Question
