# Integratie via Railway & Adaptable

De afgelopen sprints hebben we gewerkt met sockets en deze kunnen niet zomaar gehost worden. Cyclic was deze sprint geen optie mocht je dus Socket.IO/Websockets gaan gebruiken in je project. Hiervoor hebben we een alternatief aangeboden gekregen die dit wel kon! Met Railway of Adaptable is het mogelijk om sockets te gebruiken. 

## Hosten via Railway
De eerste optie was hosten via Railway. We kwamen er echter al gauw achter dat dit niet ging lukken, omdat er wordt gewerkt met x aantal uren host tijd. Aangezien dit project online moet blijven was dit geen optie voor ons.

## Dan maar hosten via Adaptable
Het hosten met Adaptable ging niet meteen goed, omdat Adaptable gebruik maakt van NodeJS 16. Ons project is gemaakt met NodeJS 19 en een belangrijk onderdeel is de fetch package. Deze is niet ingebouwd in versie 16 van NodeJS, waardoor het builden niet goed ging. Dit hebben wij opgelost door node-fetch te importeren. Vervolgens is het builden gelukt en is het hosten succesvol.

# Feature branches

Binnen dit project is gebruik gemaakt van feature branches. Elke nieuwe feature krijgt een eigen branch. Dit maakt het makkelijk voor collaborators om de verschillende features gescheiden te houden van elkaar. 

## Planning via het project board

In de project board hebben we een aantal features en taken neergezet waaraan wij hebben gewerkt. In de foto hieronder zie je van welke kolommen wij gebruik hebben gemaakt en hoe sommige taken gestructureerd waren aan de hand van de user-stories in de linker kolom.

![image](https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/assets/64197688/bbf027d2-5caf-48ca-944b-3ddfd7dfaa5a)

We hebben ook geprobeerd om met de 'Planning' view te werken, zie foto:

![image](https://github.com/Tristandemuijnck/connecting-people-realtime-web-app/assets/64197688/18f5f40e-a8df-4400-b520-c945a3751e9e)