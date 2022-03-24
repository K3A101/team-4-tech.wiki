# #8 - Send registration e-mails with Node-mailer
_You can use node-mailer to send e-mails to users. For example, when they are trying to log in._

Nodemailer is een module voor Node.js waardoor je voor je applicatie gemakkelijk emails kan versturen. Dit kan je doen voor bij bijvoorbeeld een contact formulier, maar ook andere functies als een account aan maken.

### Nodemailer is te installeren door middel van deze command.
`npm install nodemailer`

### Mail server
Voor nodemailer heb je een mail server nodig om mails te kunnen versturen. Je kunt hiervoor veel verschillende opties gebruiken. Je zou ook gmail kunnen gebruiken, alleen wordt dit niet geadiveseerd door nodemailer zelf. Je moet namelijk om gmail te gebruiken ook gebruik maken van OAuth2 authentication. Anders kan je niet als server een mail sturen.

### SendGrid

Ik wou gebruik maken van SendGrid, nadat een student in de klas had verteld dat deze makkelijk werkt. Ik heb een account aangemaakt en moest veel gegevens invullen zoals voor welke bedrijf je dit gaat gebruiken. Toen ben ik even gaan kijken naar Ethereal dit word geadviseerd door Nodemailer zelf.

### Ethereal

Ethereal deze mailserver word aangeraden door nodemailer zelf.