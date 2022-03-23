# #8 - Send registration e-mails with Node-mailer
_You can use node-mailer to send e-mails to users. For example, when they are trying to log in._

Nodemailer is een module voor Node.js waardoor je voor je applicatie gemakkelijk emails kan versturen. Dit kan je doen voor bij bijvoorbeeld een contact formulier, maar ook andere functies als een account aan maken.

### Nodemailer is te installeren door middel van deze command.
`npm install nodemailer`

### Mail server
Voor nodemailer heb je een mail server nodig om mails te kunnen versturen. Je kunt hiervoor veel verschillende opties gebruiken. Je zou ook gmail kunnen gebruiken, alleen wordt dit niet geadiveseerd door nodemailer zelf. Je moet namelijk om gmail te gebruiken ook gebruik maken van OAuth2 authentication. Anders kan je niet als server een mail sturen.