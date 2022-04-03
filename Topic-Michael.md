# Currency API
We wilden graag meer informatie tonen voor de beschikbare landen. Dit hebben we gedaan met twee extra API's. Sjoerd heeft de Weather API neergezet en ik de Currency API. Hiervoor heb ik de API Exchange Rates gebruikt. Voor de site van de API: [Klik hier](https://exchangeratesapi.io)

Ik heb gekozen voor deze API omdat ze gebruik maken van de meeste currency rates. Ik had Frankfurter API eerder ook werkend gekregen maar kwam er later achter dat er te weinig currency rates in stonden waardoor veel van onze landen niks te zien kregen. 

<img width="180" alt="Schermafbeelding 2022-03-31 om 16 06 23" src="https://user-images.githubusercontent.com/90198801/161074545-8b39194b-1f60-45c3-8f14-a44e7f4a2891.png">

## Code API
Eerst heb ik de data uit de API gefetched, hier had ik ook een key voor nodig die na een dag in mijn mail was gekomen na een goedkeuring.
 
<img width="686" alt="Schermafbeelding 2022-03-31 om 16 34 06" src="https://user-images.githubusercontent.com/90198801/161080544-0628cb1e-cab0-43c7-9f1e-f8819628ed38.png">

Const nummer is voor het getal dat je zelf aan kan geven in de box. De enige rate die je zelf kan aangeven is EURO, als je een andere rate daarvoor zou willen gebruiken moet je een betaalde versie hebben. 

<img width="454" alt="Schermafbeelding 2022-03-31 om 16 38 18" src="https://user-images.githubusercontent.com/90198801/161081555-70237f31-2716-447e-be43-f357859289ee.png">

In de tweede box wordt de currency rate van het land waarop je klikt aangegeven. Deze wordt uit de API van REST Countries gehaald zodat de API rate Currencies weet welke waarde wordt gebruikt voor dat land. Doordat de codes van het land zelf niet in de Currency API staan moet je die code ophalen via REST Countries. En via die code kan je aangeven wat de Currency Code is waarmee je de rate daarvan weer uit de Currency API kan halen.
Onderaan de pagina wordt tussen een p element de rate aangegeven met: <%= data.currencies[0].code %>. 
Hierdoor weet de API welke currency er gebruikt wordt in dat land.

<img width="515" alt="Schermafbeelding 2022-03-31 om 17 03 47" src="https://user-images.githubusercontent.com/90198801/161087335-138c0df1-8efa-42d5-9d6b-b376534c1892.png">

In de functie haal ik dus de CountryCode op die je via REST Countries aan hebt gegeven. Hierdoor weet de Currency API naar welke code hij moet kijken en haalt daar de Rate uit op. In de functie kan je bij nummer zelf aangeven hoeveel euro je hebt. Hier wordt weer een keer som mee gedaan bij de rate van het aangegeven CountryCode. 

<img width="555" alt="Schermafbeelding 2022-03-31 om 17 19 03" src="https://user-images.githubusercontent.com/90198801/161090615-f4e08db7-c136-4e05-bfb3-7568ee3e1d4a.png">


# #2 - Minify assets that get send to the client
Het minifyen van code doe je zodat het laden van een site minder lang duurt. Je maakt de code korter door onnodige regels en spaties uit de code te halen. Er zijn verschillende Minify(uglify voor JS) tools die je kan gebruiken. Een paar voorbeelden van populaire tools zijn Grunt, Gulp, Parcel en Babel. Ook zou je een website kunnen gebruik genaamd minifier.org, [Kijk hier](https://www.minifier.org). Op deze site kan je jouw CSS of JS code plakken en dan wordt het automatisch verkleind. 

Zelf heb ik ervoor gekozen om Gulp te gebruiken. Om gulp te kunnen gebruiken moet je eerst een paar stappen doorlopen. 
Het is belangrijk dat de volgende packages in je package.json onder de devDependencies vallen:
> Gulp - NPM install --save-dev gulp: om gebruik te maken van Gulp.

> Gulp-cli - NPM install --save-dev gulp-cli: om gebruik te maken van Gulp in de command line interface.

> Gulp-clean-css - NPM install --save-dev gulp-clean-css: om css te minifyen.

> Gulp-concat - NPM install --save-dev gulp-concat: om alle css of alle js bestanden de bundlen.

> Gulp-uglify - NPM install --save-dev gulp-uglify: om js te uglifyen.

Met gulp kan je in een gulpfile.js bestand je eigen code schrijven. Ik heb voor gulp gekozen omdat de site goede informatie bied en er veel tutorials op het internet over zijn die mij makkelijk op weg konden helpen.
In de gulpfile.js heb ik op de volgende manier de code geschreven om de css te minifyen en vervolgens te bundelen. Dit gaat op dezelfde manier met de javascript bestanden. De gebundelde bestanden geven wij aan in layout.ejs waardoor we niet in elk bestand apart de css of javascript file moeten linken.

<img width="359" alt="Schermafbeelding 2022-04-02 om 14 43 30" src="https://user-images.githubusercontent.com/90198801/161383882-29501459-84e7-4349-b4f1-2fb15dc7baa8.png">

Wanneer je in een css of js bestand aan het werk ben kan je de CSS automatisch bij laten werken in het gebundelde bestand door in de terminal: gulp automatisch neer te zetten. Voor JS zet je gulp automatischJs neer. 

# #5 - Bundlers
Er zijn een aantal populaire bundlers met allemaal hun eigen plus en min punten. Bundlers voegen bestanden samen in 1 bestand. Je kan al je CSS bestanden samenvoegen in 1 bestand en al jouw JS bestanden samenvoegen in 1 bestand. 

Wanneer je veel JS bestanden hebt kan het onoverzichtelijk worden om deze files op volgorde te linken in je html bestand, daarom is het makkelijk om 1 bestand te kunnen linken. Bundlers zorgen er ook voor dat de pagina niet meerdere files hoeft te laden, dus bijvoorbeeld ipv 4 JS files wordt er 1 JS file ingeladen.

Verschillende voorbeelden van bundlers zijn:
> Browserify [Kijk hier](https://browserify.org)

> Webpack [Kijk hier](https://webpack.js.org)

> Parcel [Kijk hier](https://parceljs.org)

Ik had eerst Parcel geprobeerd, alleen werkte dit niet samen met EJS, ook niet als ik een extra package speciaal voor Parcel en EJS installeerde. Het moest met EJS werken omdat je vanuit een Entry Point aan de gang moest in Parcel.

Zelf maak ik gebruik van Gulp omdat ik daarvoor hiermee ook al bezig was voor het minifyen en uglifyen van de CSS en JS bestanden.
Met Gulp kan je zelf je code schrijven en had ik geen Entry Point nodig maar kon je zelf zeggen welke files je wilt bundelen.

In de code minify ik de code eerst, daarna bundle ik het in 1 aparte file. 
<img width="401" alt="Schermafbeelding 2022-04-03 om 12 32 34" src="https://user-images.githubusercontent.com/90198801/161423402-4075c404-78e6-49ac-bf60-b5e0e0d9c435.png">

De gebundelde files link ik in het bestand layout.ejs, deze is gekoppeld aan de routes waardoor ik het maar 1 keer hoef te koppelen in plaats van meerdere keren.

<img width="401" alt="Schermafbeelding 2022-04-03 om 12 33 51" src="https://user-images.githubusercontent.com/90198801/161423439-b9400728-f1e3-44d0-a16c-2918e642fb9b.png">

 