# Back end Topic: User authentication with passport.js
Ik ga topic #12 onderzoeken en implementeren. 

## Wat is passport?
Passport is een authenticatie middleware wat gebruikt kan worden in Node.js projecten. Door gebruik te maken van passport kan je gemakkelijk een gebruiker bij het inloggen verifiëren gebaseerd op bijvoorbeeld een gebruikersnaam en wachtwoord. In onze app maken we gebruik van het inloggen via een emailadres en wachtwoord, dit werkt in principe hetzelfde. 

### Packages
Voor het gebruik van passport moeten eerst enkele packages geïnstalleerd worden via npm install. `npm install passport passport-local`. Hiermee installeer je de twee benodigde packages: "passport" en "passport-local". Nu moeten we deze packages natuurlijk requiren, dit doen we door te schrijven `const passport = require('passport');`. Onze passport-local strategie maken we in dit geval aan in een los JavaScript bestand om onze app.js bestand wat overzichtelijker te houden. Hier schrijven we `const LocalStrat = require('passport-local');`.