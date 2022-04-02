# Back end Topic: Error Handling 

Onderzocht door: Keïsha Alexander.

Als backend topic heb ik error handling gekozen. Er zijn twee manieren van Error handeling. Client side en Server side error handling. Ik heb gefocust op het server side error handling. 

## Server side Error handling
Wat is server side error handling ? 

> Foutafhandeling die verwijst naar het anticiperen, detecteren en oplossen van programmeer-, applicatie- en communicatiefouten. In mijn geval wordt de fouten via de server gedecteerd.
> Bron: https://www.techtarget.com/searchsoftwarequality/definition/error-handling

Maar de fouten wordt binnen de server gedectecteerd. 

## Formulier validatie als error Handling 
Om het makkelijk voor mij te maken heb ik express validator gebruikt. Express validator is een npm package die ervoor zorgt dat de data die ingevoerd wordt door de gebruiker eerst gecontroleerd voordat die in het database komen te staan. Gebruikers kan niet alle soorten data in het formulier invullen.v Als de gebruiker toch onjuiste data in het formulier invoert krijgt die foutmeldingen. De berichten geven aan welke soort data ingevoerd moet worden.

Om het proces gebruikersvriendelijk te maken, heb ik de foutmelding zichtbaar gemaakt via de browser. Onderaan ziet u een geval wanneer de gebruikers op aanmelden klikt zonder iets in te vullen. 

### Lege formulier indienen
![validatie](https://user-images.githubusercontent.com/90068272/161398616-99a4f4c7-92ed-4542-8386-beb42a1ab4ce.png)


### Geen email ingevuld 
Dit gebeurt er wanneer de gebruiker geen email in het formulier invult.
![email](https://user-images.githubusercontent.com/90068272/161398638-976fcdae-afce-49bf-b02b-edf3f3fd899c.png)
Hier is een instantie waar de gebruiker geen geldige email had ingevoerd. 

--- 
### Express validator
Zoals ik eerder heb gezegd ga ik gebruik maken van Express validator. Om de package te gebruiken, moest ik een paar stappen doorlopen met hulp van het deze [documentatie van Express Validator](https://express-validator.github.io/docs/6.0.0/index.html). Ik heb ook deze stappen gedocumenteert.


### Installatie
Ten eerste heb ik de package geinstalleerd volgens de documentatie van express validator. 
#### Package installeren.
`npm install --save express-validator`

#### Validatie code
Ik heb daarna een js bestand gemaak, die heet user-validation.js. In dit bestand komt de code van de validatie te staan. In de express-validator library heb je verschillende functie en methodes gebruiken om data vanuit de server te valideren. Bijvoorbeeld:

- `check()`: Express validator gaat opzoek naar de data naam die ingevoerd moet worden via het formulier
- `isEmpty().withMessage('een foutmelding')`: Als de imput veld leeg blijft dan komt het volgende bericht te staan.
-`withMessage()`: Hiermee kun je de foutmeldingen en berichten schrijven en die naar de client sturen. 
- `isLength(   min: 3,  max: 20)`: Ga bekijken of de data de aantaal karakters heeft voldaan. 
- `isEmail()`: Methode ga bekijken of de data een geldige email is. 


```Javascript
exports.validateUserSignUp = [
    check('voornaam').trim().not().isEmpty().withMessage('Voornaam is leeg').isLength({
        min: 3,
        max: 20
    }).withMessage('Voornaam moet tussen 3 en 20 karakters zijn'),

    check('achternaam').trim().not().isEmpty().withMessage('Achternaam is leeg').isLength({
        min: 3,
        max: 20
    }).withMessage('Achternaam moet tussen 3 en 30 karakters zijn'),

    check('email').normalizeEmail().isEmail().withMessage('Email is niet geldig'),
    check('gebruikersnaam').trim().not().isEmpty().withMessage('Gebruikersnaam is leeg').isLength({
        min: 3,
        max: 30
    }).withMessage('Voornaam moet tussen 3 en 30 karakters zijn'),

    check('wachtwoord').trim().not().isEmpty().withMessage('Wachtwoord is leeg').isLength({
        min: 3,
        max: 20
    }).withMessage('Wachtwoord moet tussen 3 en 20 karakters lang zijn')
]
```

Ik heb daarna de user-validation.js bestand in het server als een module gekopeld met de volgende code onederaan.

```Javascript
// app.js
const {check , validationResult } = require('express-validator');

const {
	validateUserSignUp,
	userValidation,
} = require('./middleware/user-validation');
```