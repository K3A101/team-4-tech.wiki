# Back end Topic: User authentication with passport.js
Ik ga topic #12 onderzoeken en implementeren. 

## Wat is passport?
Passport is een authenticatie middleware wat gebruikt kan worden in Node.js projecten. Door gebruik te maken van passport kan je gemakkelijk een gebruiker bij het inloggen verifiëren gebaseerd op bijvoorbeeld een gebruikersnaam en wachtwoord. In onze app maken we gebruik van het inloggen via een emailadres en wachtwoord, dit werkt in principe hetzelfde. 

### Packages
Voor het gebruik van passport moeten eerst enkele packages geïnstalleerd worden via npm install. `npm install passport passport-local`. Hiermee installeer je de twee benodigde packages: "passport" en "passport-local". Nu moeten we deze packages natuurlijk requiren, dit doen we door te schrijven `const passport = require('passport');`. Onze passport-local strategie maken we in dit geval aan in een los JavaScript bestand om onze app.js bestand wat overzichtelijker te houden. Hier schrijven we `const LocalStrat = require('passport-local');`.

### Opzet passport
In het passport.js bestand maken we een functie aan genaamd `initialize`. Hierin gaan we de gebruiker verifiëren. We selecteren de user eerst gebruik te maken van `getUserByEmail(email)`. Hier checken we of er überhaupt een gebruiker bestaat met deze email. Als dit niet zo is kunnen we via passport ook gelijk een bericht teruggeven, in dit geval bijvoorbeeld: "Er bestaat geen account met dit emailadres". Daarna vergelijken we het wachtwoord wat de gebruiker heeft ingevuld met het wachtwoord dat gekoppeld is aan de gebruiker. 

Vervolgens maken we een nieuwe LocalStrategy aan waarin we aangeven wat we verwachten dat er wordt ingevuld in de twee login velden. In ons geval schrijven we `passport.use(new localStrat({ usernameField: 'email', passwordField: 'wachtwoord' }, authenticateUser))`. Zo geven we aan dat we in het eerste veld de email verwachten en in het tweede veld het wachtwoord. Uiteindelijk exporteren we deze gehele functie: `module.exports = initialize;`.

Vervolgens gebruiken we passport in onze app.js bestand wanneer een gebruiker probeert in te loggen om de login te checken en de gebruiker door te sturen.

![app.post-login](https://user-images.githubusercontent.com/26922676/161555754-b4f91480-4e84-4a8b-aeb0-818043da7658.png)

Bij een succesvolle login wordt de gebruiker doorgestuurd naar de profielpagina, bij een niet succesvolle login blijft de gebruiker echter op de login pagina. Met de "failureflash" kunnen we een flash bericht doorgeven met bijvoorbeeld een foutmelding. Deze staat hier geactiveerd, maar we maken er op dit moment geen gebruik van omdat we met een andere manier van error handling hebben geëxperimenteerd.


### Extra functionaliteiten passport
Passport geeft ook de mogelijkheid om de gebruiker te laten inloggen via bijvoorbeeld Facebook of Google. Dit kan natuurlijk een handige feature zijn, vooral als je van plan bent een applicatie waarbij de sociale interactie tussen gebruikers een van de belangrijkste onderdelen is. Wij hebben dit echter niet gebruikt voor ons project omdat we dit als redelijk overbodig zagen en daarnaast ook wilden oefenen met het aanmaken, opslaan en onderhouden van eigen accounts.
