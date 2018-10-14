# Technisch ontwerp

### Inhoud
1.  Startup handleiding  
2.  Deployment handleiding  
3.  Software architechtuur  
4.  Coding guidelines  
5.  Versie beheer  
6.  Datebase ontwerp  
7.  Gebruikte software patronen  
8.  Onderzoek frameworks  
9.  Gekozen frameworks  
10. Test plan  

### Startup handleiding  
Een nieuwe ontwikkelaar hoeft niet bijzonder veel stappen te ondernemen om mee te kunnen ontwikkelen aan het project. We werken in de taal c#, waarbij wij gebruik maken van de ontwikkelomgeving Visual Studio. Mocht een ontwikkelaar echter de voorkeur geven aan een andere omgeving kan dit natuurlijk ook. Om tegelijk aan het project te kunnen werken wordt er gebruik gemaakt van codeshare platform GitHub; het linkadres naar onze Git is https://github.com/martijnvanrenswoude/FAP. Als de ontwikkelaar vanuit GitHub het project “clonet” (d.w.z. overnemen in zijn eigen ontwikkelomgeving) kan hij/zij in principe beginnen met coderen. In dit project zitten alle packages en de solution et cetera opgenomen. Ook zal de nieuwe werknemer toegang moeten krijgen tot de database, hiervoor dient een databaseconnectie en configuratie te worden ingesteld. Zodra de database op een server draait zal het serveradres en het wachtwoord van de database in dit bestand worden toegevoegd. Het enige wat een nieuwe ontwikkelaar dan zou hoeven doen is in hij/haar ontwikkelomgeving, met connectie gegevens van de database, de server toevoegen binnen het lokale project(hoe dit moet hangt van de ontwikkelomgeving af).

###  Deployment handleiding  
Het installeren van het product is niet heel ingewikkeld. Er wordt een runnable versie van de applicatie aangeleverd voor installatie op desktops, de webversie vereist geen installatie. Het aanmaken van accounts etc gebeurt in de applicatie zelf, waarbij wij van te voren al een aantal accounts zullen aanmelden in overleg met de klant zodat het verdelen van gebruikersrechten et cetera soepel verloopt. De applicatie dient gekoppeld te worden aan een database, bij levering zal de database op een server draaien de applicatie zal het juiste serveradres en wachtwoord nodig hebben dit zal binnen de applicatie in een formulier ingevoegd kunnen worden bij de opties van het programma.


### Software architechtuur  
De globale onderdelen van FAP
![Software architechtuur  ](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/softwarediagram.jpg)

### Coding guidelines  
Voor de geschreven code wordt er binnen de groep een aantal richtlijnen aangehouden. Hierdoor creëer je consequente en leesbare code.
**Inspringen**  
Voor het inspringen gebruiken we de standaard opmaak van C#. Dit houdt in dat er bijvoorbeeld na een IF statement een tab wordt gebruikt.  
![vb1](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/CodeVB1.JPG)

**Commentaar**  
Het toevoegen commentaar wordt bij elke methode en IF statement neergezet. Het commentaar dient boven de desbetreffende functie neergezet, dus niet op dezelfde regel ernaast.  
![vb2](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/CodeVB2.JPG)

**Hoofdletter gebruik**  
Een van de guidelines die we gaan hanteren is het gebruik van hoofdletters. Hiervoor gebruiken we twee verschillende principes, namelijk PascalCasing en camelCasing. PascalCasing houdt in dat de naam en elk los woord dat daarna volgt begint met een hoofdletter. PascalCasing passen we toe op de volgende onderdelen:
* Classes
* Namespaces
* Methods
* Constructors
* Properties  
![vb 3](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/CodeVB3.JPG)

camelCasing is bijna hetzelfde als PascalCasing. Het enige verschil is dat de eerste letter van de naam begint met een kleine letter en elk los woord dat daarna volgt wel met een hoofdletter begint. camelCasing passen we toe op de volgende onderdelen:
* Fields
* Lokale variabelen
* Method parameters  
![vb4](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/CodeVB4.JPG)

### Versie beheer  
Voor het versie beheer gaan wij gebruik maken van github. Iedereen krijgt een eigen branch met zijn eigen naam erin. Verder hebben we nog een master branch waar alles op gezet wordt. We noteren een github/versie beheerder. Het is de taak aan de beheerder om de conflicts op te lossen en te zorgen dat de master goed up-to-date is.  

### Datebase ontwerp  






