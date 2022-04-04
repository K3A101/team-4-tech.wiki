# Registratie & inlog functie
## Registratie
Bezoekers van de website kunnen een account registreren. Hiervoor hebben wij een registratie pagina toegevoegd. De bezoeker kiest vult hier zijn/haar voornaam, achternaam en emailadres in en kiest daarnaast een gebruikersnaam en een wachtwoord. Deze informatie wordt opgeslagen in de database zodat er later ingelogd kan worden op dit account.

![registratie-pagina](https://user-images.githubusercontent.com/26922676/161383099-c463e4d2-2b17-4f7f-8ac6-d36049db4cee.png)

De registratie pagina is opgebouwd uit een simpel formulier waarin de bezoeker zijn/haar gegevens kan invoeren. Door gebruik te maken van `app.post` wordt het ingevulde formulier opgeslagen in de database als "user". 

![user-in-database](https://user-images.githubusercontent.com/26922676/161383367-1f1b66fb-f4e5-4f65-9cda-8815b04174ae.png)

De database die we gebruiken bij dit project is MongoDB, daarnaast gebruiken we ook Mongoose zodat we een schema van de user hebben. Hier maken we dus een losse user.js bestand aan waarin we aangeven uit welke properties een user als het ware bestaat. We geven dus bijvoorbeeld aan dat er een voornaam is en dat deze van het type String moet zijn. Daarnaast kunnen we per property aangeven of deze unique moet zijn, bijvoorbeeld omdat we niet willen dat er twee accounts zijn met dezelfde gebruikersnaam. We kunnen ook aangeven of een property required is. 

Bij het opslaan van de user in de database wordt het wachtwoord van de gebruiker gehashed door middel van bcryptjs. Dit houdt in dat het wachtwoord door een algoritme wordt omgezet in een lange ingewikkelde code waardoor het vrijwel onmogelijk is het originele wachtwoord te achterhalen. Dit is om te voorkomen dat de wachtwoorden van accounts makkelijk gehacked kunnen worden.

## Login
De login pagina bestaat ook uit een form, maar dit keer maar met twee invoervelden. Hier voert de gebruiker zijn emailadres en wachtwoord in. Eerst wordt er gekeken of er een user bestaat met dit emailadres. Als er een gebruiker is gevonden met dit emailadres wordt het ingevoerde wachtwoord vergeleken met het wachtwoord dat bij deze user hoort. Als deze overeen komen is de login succesvol en wordt de gebruiker automatisch doorgestuurd naar zijn/haar profielpagina.

![login-pagina](https://user-images.githubusercontent.com/26922676/161401584-d6c97251-d71f-4aca-ba3d-5c25897a4304.png)

# Profielpagina
Wanneer de gebruiker succesvol inlogt wordt hij/zij automatisch doorgestuurd naar de profielpagina. Hier ziet de gebruiker zijn/haar naam, email en gebruikersnaam. Deze pagina is beschermd en kan dus alleen gezien worden door een ingelogde gebruiker. Als een niet ingelogde gebruiker de profielpagina probeert te openen zal deze automatisch worden doorgestuurd naar de login pagina.

# Landen 
Deze pagina geeft een overzicht van alle landen. De gebruiker kan hier door de lijst met landen scrollen om een specifiek land te vinden. Al deze landen en de bijbehorende informatie worden opgehaald uit een API.

![landen-pagina](https://user-images.githubusercontent.com/26922676/161400037-d0e6b0af-201e-4148-8c37-4af808872e64.png)

Om het makkelijker te maken voor de gebruiker om bepaalde landen te vinden heeft deze pagina ook nog extra functionaliteiten. Allereerst kan de gebruiker zoeken naar een land door te typen in de zoekbalk. De resultaten van de zoekopdracht updaten continu, dus tijdens het typen worden de resultaten al gefilterd. 

![zoekfunctie](https://user-images.githubusercontent.com/26922676/161400167-44aa8fef-cac9-447e-a93b-e17a11505069.png)

Daarnaast kan de gebruiker ook filteren. Er kan gefilterd worden op regio of op taal. Zo kan een gebruiker bijvoorbeeld alleen maar landen waar Engels de hoofdtaal is laten zien. 

De gebruiker kan een land dat zij interessant vinden toevoegen aan hun favorieten door op de groene knop te klikken. Om dit te doen moeten ze wel ingelogd zijn, aangezien dit land dus aan hun account gekoppeld moet worden. Deze informatie wordt opgeslagen in de database, dus als de gebruiker uitlogt en de volgende dag weer terugkomt zullen dezelfde landen nog steeds in hun favorieten staan. 

De gebruiker kan ook op een land klikken om de detailpagina van dit land te openen. Hierin krijgen zij meer informatie te zien over het land waarop zij hebben geklikt. Ze zien hier de standaard informatie van een land zoals de naam van het land, de hoofdstad en de taal die er gesproken wordt. Daarnaast laten we via een weather API de weersvoorspelling voor de komende dagen zien. Ook maken we gebruik van een currency API waardoor de gebruiker makkelijk en snel kan kijken wat de wisselkoers is tussen de euro en de valuta van desbetreffende land. 

# Currency Api
We wilden graag meer informatie tonen voor de beschikbare landen. Dit hebben we gedaan met twee extra API's. Sjoerd heeft de Weather API neergezet en ik de Currency API. Hiervoor hebben we de API Exchange Rates gebruikt. Voor de site van de API: [Klik hier](https://exchangeratesapi.io)

We hebben gekozen voor deze API omdat ze gebruik maken van de meeste currency rates. We hadden de Frankfurter API eerder ook werkend gekregen maar kwamen er later achter dat er te weinig currency rates in stonden waardoor veel van onze landen niks te zien kregen. 

<img width="180" alt="Schermafbeelding 2022-03-31 om 16 06 23" src="https://user-images.githubusercontent.com/90198801/161074545-8b39194b-1f60-45c3-8f14-a44e7f4a2891.png">

## Code currency API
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

# Weather Api
Wanneer we het hebben over vakantie informatie is het natuurlijk erg praktisch om de actuele weerinformatie te zien. Hier hebben we een externe API voor gevonden.

Om de data van deze API te fetchen heb je twee dingen nodig: de naam van een land (engels) en een API key. Door gratis te registreren krijg je een API key die je mee kan sturen in de headers. Dan heb je nog de naam van het land nodig. In de applicatie van Michael zat al een API met 250+ landen, hierin staat veel informatie waaronder de engelse naam van het land. 

API:
https://www.visualcrossing.com/weather-data

Nu we all benodigdheden hebben om de API te gebruiken gaan we de code in duiken:


Hieronder is de functie te zien waarmee ik de data uit de API fetch. Ik doe dit dmv async await. Omdat ik de naam van een land nodig heb, haal ik de innerText uit de h1 van de pagina. Deze stuur ik mee met de fetch. Wanneer de data binnengehaald is en omgezet is naar json wordt er een nieuwe functie aangeroepen.

<img width="1218" alt="Schermafbeelding 2022-04-02 om 14 26 38" src="https://user-images.githubusercontent.com/55760122/161383243-2738bcdf-7e62-4f44-8359-21a3a3389dee.png">

Hierna wordt er een nieuwe functie aangeroepen. In de opgehaalde data staat per dag de weersverwachting van dat land. In deze functie ga ik per dag de data tonen. Ik creëer dus per dag een container met een titel, afbeelding en 2 paragraafjes. Deze gecreëerde elementen append ik in een article en al deze articles append ik in een overkoepelende container.

`  
const setWeatherData = (data) => { <br>
    const container = document.getElementById('weather-data');

    data.days.forEach((day) => {
      console.log(day);
      const dayContainer = document.createElement('article');

      const date = document.createElement('h4');
      date.innerText = day.datetime;
      dayContainer.appendChild(date);

      const img = document.createElement('img');
      img.src = `/images/weather-icons/${day.icon}.png`;
      dayContainer.appendChild(img);

      const temp = document.createElement('p');
      temp.innerText = `Tempratuur: ${day.temp}`;
      dayContainer.appendChild(temp);

      const wind = document.createElement('p');
      wind.innerText = `Windsnelheid: ${day.windspeed} km/uur`;
      dayContainer.appendChild(wind);

      container.appendChild(dayContainer);
    });
  };
`

# Matching functie 
De website heeft ook een matching functie. Hier krijgt de gebruiker steeds een ander land te zien. De gebruiker kan dan kiezen of ze dit land leuk vinden en willen toevoegen aan hun favorieten lijst of dat ze niet geïnteresseerd zijn in het land en het willen afwijzen. Op deze pagina krijgen ze van elk land ook weer alle informatie te zien zoals bijvoorbeeld het weer en de wisselkoers. Zo kan de gebruiker een goed overwogen beslissing maken.

