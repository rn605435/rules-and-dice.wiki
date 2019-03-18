## Choix de solutions  
Notre application repose sur des technologies web, nous avions choisi de la rendre accessible via un site internet. Afin de la proposer aux utilisateurs de smartphones et tablettes plusieurs choix s'offraient à nous :   
* développer une application hybride (ex: ionic) pour la publier en webview sur les différents marchés (play store, appstore..)  
* développer une application native et adapter notre solution à des langages complètement différents (swift, java...)  
* développer une progressive web application pour transformer notre site en application  

Pour prendre une décision nous nous sommes appuyés sur plusieurs critères comme le temps de développement, les performances et ce que nous offraient chaque option. Nous sommes partis sur la dernière en poursuivant notre optique de solution légère et car le temps nous était limité, cette solution offrant le coût de développement le plus faible.  

Le principal inconvénient de ce choix résidait dans l'impossibilité supposée de la publication sur les marchés d'applications mobiles. Ce qui était en réalité une fausse information. Il faut savoir que la technologie PWA est le plus nouveau des choix présentées précédemment et également celui possédant le plus grand essor actuellement. Du fait de cette nouveauté la documentation est faible et la solution évolue très rapidement. Après l'étude de celle-ci et les tests faits lors de ce projet je peux affirmer qu'il est actuellement possible de publier une PWA sur TOUS les marchés d'applications mobiles.

## Comment ?
Afin de publier une PWA il faut :
- avoir une progressive web app valide, c'est à dire qui répond à de nombreuses exigences qui seront développées lors de la présentation
- aller sur un site proposant de générer des packages pour les différentes plateformes (android, ios, windows)

Le site générera des packages tels que l'on retrouverait si l'on avait développé une application sur android studio ou xcode, l'application sera générée via une webview qui reliera notre site internet à l'application. Grâce aux différentes possibilité des PWA il sera possible d'obtenir un résultat identique à une application native, fonctionnant sans connexion internet grâce au système de mise en cache.