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

# Weather Api

# Matching functie 
De website heeft ook een matching functie. Hier krijgt de gebruiker steeds een ander land te zien. De gebruiker kan dan kiezen of ze dit land leuk vinden en willen toevoegen aan hun favorieten lijst of dat ze niet geïnteresseerd zijn in het land en het willen afwijzen. Op deze pagina krijgen ze van elk land ook weer alle informatie te zien zoals bijvoorbeeld het weer en de wisselkoers. Zo kan de gebruiker een goed overwogen beslissing maken.

