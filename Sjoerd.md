## Weather API
Wanneer we het hebben over vakantie informatie is het natuurlijk erg praktisch om de actuele weerinformatie te zien. Hier hebben we een externe API voor gevonden.

Om de data van deze API te fetchen heb je twee dingen nodig: de naam van een land (engels) en een API key. Door gratis te registreren krijg je een API key die je mee kan sturen in de headers. Dan heb je nog de naam van het land nodig. In de applicatie van Michael zat al een API met 250+ landen, hierin staat veel informatie waaronder de engelse naam van het land. 

API:
https://www.visualcrossing.com/weather-data

Nu we all benodigdheden hebben om de API te gebruiken gaan we de code in duiken:


Hieronder is de functie te zien waarmee ik de data uit de API fetch. Ik doe dit dmv async await. Omdat ik de naam van een land nodig heb, haal ik de innerText uit de h1 van de pagina. Deze stuur ik mee met de fetch. Wanneer de data binnengehaald is en omgezet is naar json wordt er een nieuwe functie aangeroepen.

`
  const fetchWeather = async () => {
    const countryName = document.getElementById('country-name').innerText
    const url = `https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/timeline/${countryName}?unitGroup=metric&key=T34UCHC8WQQH83SAKKUC7CLRC&contentType=json`;

    const response = await fetch(url);
    const data = await response.json();

    setWeatherData(data)
  }
`

Hierna wordt er een nieuwe functie aangeroepen. In de opgehaalde data staat per dag de weersverwachting van dat land. In deze functie ga ik per dag de data tonen. Ik creëer dus per dag een container met een titel, afbeelding en 2 paragraafjes. Deze gecreëerde elementen append ik in een article en al deze articles append ik in een overkoepelende container.

`
  const setWeatherData = (data) => {
    const container = document.getElementById('weather-data');

    data.days.forEach((day) => {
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



## Back-end topic - Headless CMS
<img width="900" alt="Schermafbeelding 2022-03-31 om 16 25 20" src="https://user-images.githubusercontent.com/55760122/161079911-3d8d0562-84e1-49f7-9edd-d6014c923168.png">

### Wat is een headless CMS?
Een headless CMS is een Content Management System (CMS). Dit betekend dat de inhoud van de website dynamisch is, en aangepast kan worden in een dashboard. Normaal werkt dit met gekoppelde velden, waneer de gebruiker bij het “title” veld iets invoert komt dat als titel in de website te staan. 

Bij een headless CMS gaat dit iets anders. Je hebt in feite een aparte applicatie die volledig losstaat van de front-end. Doormiddel van een API kan deze data opgehaald worden. Deze API data kan vervolgens op de pagina getoond worden op de juiste plekken.

Er zit een groot verschil tussen een headless CMS en een gewone CMS zoals bijvoorbeeld Wordpress. Bij Wordpress werk je met een thema. Hier staan alle velden voorafgaand al gekoppeld aan de juiste velden. Hier heb je geen tot weinig speling in. Ook kan je in de vormgeving maar bepaalde elementen veranderen. 

Hieronder een lijst met een aantal voordelen van een headless CMS:

- Kan geïntegreerd worden voor maar 1 veld (niet je hele website)
- Jouw gehele project kan in jouw lievelingsdier codetaal worden geschreven
- Met een headless CMS heb je de vrijheid om te spelen met de inhoud en vormgeving (zonder sjablonen en thema's)

Ze geven u de mogelijkheid om meer te spelen met hoe uw inhoud wordt weergegeven; zonder sjablonen en thema's kunnen ontwikkelaars en ontwerpers unieke gebruikerservaringen genereren en gemakkelijk inhoud in- en uitschakelen


### Waarom zal ik een headless CMS integreren?
Er zijn veel verschillende soorten reden om naar een headless CMS te grijpen. Hieronder staan de twee voornaamste redenen om een headless CMS te gebruiken.

**Dynamische content**
Wanneer je een blog website maakt wil je niet voor elke blogpost een nieuwe pagina maken en elke keer de code induiken wanneer er een nieuwe blogpost is. Met een headless CMS kan je dynamische pagina’s maken waarbij standaard de titel, afbeelding en de blogtekst wordt ingeladen. Je hebt hiervoor maar één view nodig. 

**Klantvriendelijk**
We gaan door met het bovenstaande voorbeeld van de blog website. Wanneer jij deze website voor een klant zonder CMS maakt, moet jij voor elke blogpost opnieuw de code in en aanpassingen doen. Dit is voor beide partijen natuurlijk niet ideaal. Met een (headless) CMS kan de klant zelf inloggen op het dashboard en een nieuwe post aanmaken. Wanneer de user op opslaan klikt, zit hij gelijk in de website.

### Onderzoek verschillende CMS

**Netlify**
- Static site generators
- Snel
- Beveiligd
- Goedkoop

**Sanity**
- Realtime
- Handige previews 
- Data via API
- Gratis

**Strapi**
- Self-hosted 
- 100% javascript
- Makkelijke en overzichtelijke interface
- Gratis
- Data via API
- Goede documentatie


### Integratie
<img width="900" alt="Schermafbeelding 2022-03-31 om 16 25 27" src="https://user-images.githubusercontent.com/55760122/161079971-735f9bd9-d006-4c73-a73b-82dc20194f43.png">

Ik heb uiteindelijk gekozen voor Strapi. Voornamelijk door de duidelijke documentatie en redelijk snel groeiende community. 

Allereerst heb ik Strapi geïnstalleerd in een aparte “backend” directory. Dit wordt een aparte omgeving waar de backend zal leven. 

Hierna ben ik begonnen met de content bouwen binnen het nieuwe CMS, deze is te bereiken via: localhost:1337/admin

Wanneer alle data klaarstaat is het tijd om de permissies goed te zetten. Hier heb ik redelijk lang mee gekloot aangezien ik niet makkelijk kon vinden waarom ik steeds “acces forbidden” kreeg toen ik data probeerde op te halen. Je moet binnen jouw CMS aangeven wie, welke data mag zien, toevoegen, verwijderen en updaten.

Dan is het uiteindelijk tijd om de data te fetchen. Dit klinkt niet zo moeilijk maar ook hier heb ik een hele tijd vastgelopen. In de oudere versies van Strapi kon je een request sturen naar: localhost:1337. Hierin vond je een object met alle data. Nu werkt het net even anders. De nieuwe route is localhost:1337/api/<jouw_data>.

Uiteindelijk liep ik weer tegen een probleem aan… De afbeeldingen werden niet meegestuurd vanuit de API. Na uren kloten en op internet zoeken zag ik uiteindelijk ergens staat dat Strapi de afbeeldingen voor performance redenen niet gelijk meestuurt. Wanneer je ze nodig hebt kan je deze ophalen door een “populate” mee te sturen in de url. De url zag er nu bijvoorbeeld zo uit: “http://localhost:1337/api/intro?populate=header,practicalImage”