#### Step-by-step instructions to add a Deckster dashboard to an Angular app:

1. Install DecksterJS:  

    #### Bower ####
    ```
    $ bower install --save https://github.com/DecksterTeam/DecksterJS.git 
    ``` 
    A [jQuery](https://jquery.com/), [bootstrap-css-only](https://github.com/fyockm/bootstrap-css-only), [Gridster.js](https://github.com/DecksterTeam/gridster.js), and [spin.js](http://spin.js.org/) will be installed as dependencies automatically. If it doesn't install them automatically, install them manually.

    ```
    $ bower install --save jquery#~1.11.2
    $ bower install --save bootstrap-css-only#~3.3.2
    $ bower install --save https://github.com/DecksterTeam/gridster.js.git#~0.6.5
    $ bower install --save spin.js
    ```

    Add the css dependencies to the `<head>` section of your main html file (index.html)

    ``` html
    <link rel="stylesheet" href="bower_components/bootstrap-css-only/css/bootstrap.min.css">
    <link rel="stylesheet" href="bower_components/gridster/dist/jquery.gridster.css">
    <link rel="stylesheet" href="bower_components/decksterjs/dist/jquery.deckster.css">
    ```

    Append the css dependencies to the bottom of `<body>` section of your main html file (index.html)

    ``` html
    <script src="bower_components/jquery/dist/jquery.js"></script>
    <script src="bower_components/angular/angular.js"></script>
    <script src="bower_components/angular-route/angular-route.js"></script>
    <script src="bower_components/gridster/dist/jquery.gridster.js"></script>
    <script src="bower_components/decksterjs/dist/jquery.deckster.js"></script>
    ```

2. Create three Deckster directives, one for decksterDeck, one for decksterCard, and one for decksterPopout. See [Example Deckster Directives](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Deckster-Directives) for examples.

3. Add Data Manager and Card factories, if desired. See [Example Factories](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Factories) for examples.

4. Configure your deck in the relevant controller and add content to those cards. See [Example Card Configuration](https://github.com/DecksterTeam/DecksterJS/wiki/AngularJS:-Example-Card-Configuration) for an example.

5. Add a decksterDeck directive to the desired HTML page. This example will show the cards in a mainDeck array if the user is logged in:   
`<deckster-deck ng-show="authentication.user" deck="mainDeck" initialized="initialized" ng-if="initialized"></deckster-deck>`