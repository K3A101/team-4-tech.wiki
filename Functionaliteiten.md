# Registratie functie
Bezoekers van de website kunnen een account registreren. Hiervoor hebben wij een registratie pagina toegevoegd. De bezoeker kiest vult hier zijn/haar voornaam, achternaam en emailadres in en kiest daarnaast een gebruikersnaam en een wachtwoord. Deze informatie wordt opgeslagen in de database zodat er later ingelogd kan worden op dit account.

![registratie-pagina](https://user-images.githubusercontent.com/26922676/161383099-c463e4d2-2b17-4f7f-8ac6-d36049db4cee.png)

De registratie pagina is opgebouwd uit een simpel formulier waarin de bezoeker zijn/haar gegevens kan invoeren. Door gebruik te maken van `app.post` wordt het ingevulde formulier opgeslagen in de database als "user". 

![user-in-database](https://user-images.githubusercontent.com/26922676/161383367-1f1b66fb-f4e5-4f65-9cda-8815b04174ae.png)

De database die we gebruiken bij dit project is MongoDB, daarnaast gebruiken we ook Mongoose zodat we een schema van de user hebben. Hier maken we dus een losse user.js bestand aan waarin we aangeven uit welke properties een user als het ware bestaat. We geven dus bijvoorbeeld aan dat er een voornaam is en dat deze van het type String moet zijn. Daarnaast kunnen we per property aangeven of deze unique moet zijn, bijvoorbeeld omdat we niet willen dat er twee accounts zijn met dezelfde gebruikersnaam. We kunnen ook aangeven of een property required is. 

Bij het opslaan van de user in de database wordt het wachtwoord van de gebruiker gehashed door middel van bcryptjs. Dit houdt in dat het wachtwoord door een algoritme wordt omgezet in een lange ingewikkelde code waardoor het vrijwel onmogelijk is het originele wachtwoord te achterhalen. Dit is om te voorkomen dat de wachtwoorden van accounts makkelijk gehacked kunnen worden. 

# Landen 

# Currency Api

# Weather Api

# Matching functie 


