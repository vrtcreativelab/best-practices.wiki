# Gebruik van externe JS-bibliotheken in React

Soms (heel soms hopelijk) wil je een externe Javascript library gebruiken in React. Overloop dan even dit stappenplan:

## Bestaat er al een React-integratie?

Soms bestaat er al een React-integratie die alle voordelen van reactive-data mogelijk maakt. Bijvoorbeeld voor D3: [https://github.com/esbullington/react-d3](https://github.com/esbullington/react-d3)

## Bestaat er een beter alternatief voor React?

Veel voorkomende problemen zoals form validation zijn al getackeld door de community. Het is daarom beter om die zaken te gebruiken dan bijvoorbeeld `jquery-validation`.

## Is er echt geen andere uitweg?

Roep je externe script op in `componentDidMount` en geef false terug in `shouldComponentUpdate`. Zo voorkom je dat je externe script meerdere keren uitgevoerd wordt bij een rerender van een parent component.

Voorbeeld: [http://krasimirtsonev.com/blog/article/react-third-party-library-integration](http://krasimirtsonev.com/blog/article/react-third-party-library-integration)