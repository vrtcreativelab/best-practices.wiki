Snelste manier om een React applicatie (frontend-only) op te zetten.

    npm i -g create-react-app
    create-react-app naamvanuwapplicatie
    cd naamvanuwapplicatie
    npm start

Komt standaard met een goede webpack config voor zowel lokaal (hot module replacement) als productie.

Wanneer je klaar bent met je project:

    npm run build

Bij build veronderstelt hij dat je project in de root van een webserver gedeployed zal worden. Om in een subdirectory te deployen dien je het veld `homepage` in `package.json` in te vullen.