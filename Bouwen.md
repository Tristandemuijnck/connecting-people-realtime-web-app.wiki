# Bouwen & werken met feature branches

Voor het bouwen van de website hebben wij afgesproken om te werken met Feature Branches. Deze 


## Planning via het project board

In de project board hebben we een boel features en taken neergezet waaraan wij hebben gewerkt. In de foto hieronder zie je van welke kolommen gebruik hebben gemaakt en hoe sommige taken gestructueerd waren aan de hand van de user-stories in de linker kolom.

![image](https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/assets/64197688/bbf027d2-5caf-48ca-944b-3ddfd7dfaa5a)

We hebben ook geprobeerd om met de 'Planning' view te werken, zie foto:

![image](https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/assets/64197688/18f5f40e-a8df-4400-b520-c945a3751e9e)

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
