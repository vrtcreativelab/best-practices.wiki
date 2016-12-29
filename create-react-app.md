Snelste manier om een React applicatie (frontend-only) op te zetten.

# Installatie
    npm i -g create-react-app

# Project opzetten

    create-react-app naamvanuwapplicatie
    cd naamvanuwapplicatie
    npm start

Komt standaard met een goede webpack-config voor zowel lokaal (hot module replacement) als productie.

# Builden

Wanneer je klaar bent met je project:

    npm run build

## Builden voor hosting in subdirectory

Bij build veronderstelt hij dat je project in de root van een webserver gedeployed zal worden. Om in een subdirectory te deployen dien je het veld `homepage` in `package.json` in te vullen.

# Eject

Als de standaard webpack-config niet voldoet aan je vereisten kan je een `eject` doen. create-react-app gaat dan de config-bestanden wegschrijven, zodat je ze kan aanpassen. Dit kan handig zijn als je bijvoorbeeld SASS-support wil toevoegen.

   npm run eject

# Redux

Komt standaard niet met `redux`, maar kan je zelf eenvoudig toevoegen.