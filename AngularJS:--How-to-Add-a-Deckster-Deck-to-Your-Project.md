#### Step-by-step instructions to add a Deckster dashboard to an Angular app:

1. Add the following to your bower.json file and run `bower install`:  
`"decksterjs": "https://github.com/DecksterTeam/DecksterJS.git#^0.2.28"`  
Also ensure that Deckster's dependencies are installed:  
    `"jquery": "~1.11.2",`   
    `"bootstrap-css-only": "~3.3.2",`   
    `"gridster": "https://github.com/DecksterTeam/gridster.js.git#~0.6.5",`   
    `"spin.js": "~2.0.2"`

2. Create three Deckster directives, one for decksterDeck, one for decksterCard, and one for decksterPopout. See [Example Deckster Directives](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Deckster-Directives) for examples.

3. Add Data Manager and Card factories, if desired. See [Example Factories](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Factories) for examples.

4. Configure your deck in the relevant controller and add content to those cards. See [Example Card Configuration](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Card-Configuration) for an example.

5. Add a decksterDeck directive to the desired HTML page. This example will show the cards in a mainDeck array if the user is logged in:   
`<deckster-deck ng-show="authentication.user" deck="mainDeck" initialized="initialized" ng-if="initialized"></deckster-deck>`