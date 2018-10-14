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
![EER](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/EER%20Festispec.png)

**Tabellen per PUC**  
2.1 Offerte, Plan, Medewerker  
2.2 Offerte, Klant  
3.1 Plan, Evenement  
3.2 Plan, Plan_inspecteur Inspecteur, Inspecteurrooster  
3.3 Inspecteur, Inspecteurrooster, plan_inspecteur  
4.1 Standaardvraag, Standaardvragen, Vragen, Vagenlijst  
5.1 Vragenlijst, Vragen, Standaardvragen  
5.2 Vragen, Standaardvragen, Evenement, Plan  
6.1 Vragen, Standaardvragen, Evenement, Plan  
6.2 Klant, Plan  
7.1 Vragen, Standaardvraag, Standaardvragen  
7.2 Vragen, Standaardvraag, Standaardvragen  	
7.3 Vragen, Standaardvraag, Standaardvragen  
8.1 Plan, Evenement, Vragenlijst, Vragen, Standaardvragen  

## Gebruikte software patronen  
In de ontwerpfase is het besluit genomen om met een aantal vaste ontwerppatronen (softwarepatronen) te werken. Er is gekozen voor drie patronen, deze worden in dit hoofdstuk verder toegelicht.   
**Factory method**  
Om eigenschappen en methoden uniform te houden werken wij volgens het Factory Method principe. Dit houdt in dat, bij het creëren van een object, interfaces worden opgesteld. De subklassen kiezen vervolgens zelf welke klasse ze instantiëren. De applicatie werkt hierdoor volgens een gestandaardiseerd model, met functionaliteit-specifieke instantiëring. Een inspectieformulier heeft bijvoorbeeld een aantal vragen, waarbij de eigenschappen van vragen in de vraag zelf kunnen worden gedefinieerd. Denk hierbij aan bijvoorbeeld de verschillende vraagtypen (multiple choice, open vragen etc.)  
**Object pool**    
De applicatie werkt onder andere met inspectieformulieren die voor elk gebruik kunnen worden aangepast. Met dit in het achterhoofd rees bij ons de vraag wat er met al die vragen gebeurt nadat zij zijn beantwoord, aangezien onze applicatie aan een database hangt. We hebben daarom besloten om met een object pool te gaan werken in onze applicatie. De implementatie hiervan is erg goed in te passen naast het Factory Method principe. Een object pool is in principe precies wat de naam doet vermoeden. Een klasse maakt verschillende instanties (objecten) met behulp van de Factory Method, waarna de Object Pool er voor zorgt dat deze gemonitord worden. De objecten zijn door het monitoren herbruikbaar, het is immers inzichtelijk of ze nog in gebruik zijn. Hierdoor hoeft er in het proces niet te worden gewacht tot een bepaald object geïnstantieerd en vrijgegeven is en verloopt de applicatie soepeler.   
**Singleton**  
Bij het werken met een Object Pool is het belangrijk om goed af te wegen hoe je met instanties van klassen omgaat. Omdat het correct instantieren van klassen sowieso een belangrijk punt is voor ons hebben wij ervoor gekozen om volgens het Singleton principe te werken. Dit houdt in dat er van elke klasse maar één instantie is, met daarbij een globaal toegangspunt naar deze instantie. Ook wordt er gebruik gemaakt van een Just-In-Time initialisatie, oftewel pas initialiseren bij het eerste gebruik. Dit zorgt ervoor dat er niet onnodig geheugen (en processorcapaciteit bij het initialiseren) in wordt genomen door een instantie die nog helemaal niet wordt gebruikt.  
 
##  Onderzoek frameworks  
In dit onderzoek worden de gekozen frameworks voor FAP (FestiSpec Administrative Program) vastgesteld. Het gebruik maken van frameworks kan ons veel tijd schelen aangezien ons team dan geen extra code hoeft te produceren.    
![Tabel](https://github.com/martijnvanrenswoude/FAP/blob/Technisch-Ontwerp/Onderzoek%20tabel.JPG)  

_Legenda  _
_Voor elk onderdeel kan er tussen de 1 en 5 gescoord worden. Hoger is beter._
_Wanneer een test lager dan 10 scored, wordt het framework niet gekozen._  

**Gekozen frameworks**  
**Mvvm Light**  
Mvvm Light is een handig framework voor de desktop applicatie van FAP. Het zorgt ervoor dat we makkelijker kunnen navigeren tussen ViewModels. Het framework is lightweight en eist niet veel performance.  
**JSON.net**  
Het kan handig zijn om lokaal data te cachen. Bijvoorbeeld wanneer de gebruiker offline is kunnen we tijdelijk de toegevoegde/gewijzigde data in een json file opslaan. Later wanneer de gebruiker weer een internet connectie heeft kunnen we de database syncen met de data die opgeslagen staat in de json file.  
**Entity Framework**  
Wij gebruiken Entity framework zodat we onze models automatisch in de database kunnen verwerken, en database gegevens kunnen omzetten naar models. Dit bespaard ons veel tijd omdat wij dan zelf geen queries per model hoeven te schrijven.  
**Nunit**  
NUnit is een testframework wat extra functionaliteit toevoegt naast de standaard test functionaliteit van Visual Studio. Testen is van belang om in een vroeg stadium fouten in de code te vermijden.  
**Gmap.NET.Windows**  
Gmap is een crossplatform oplossing die een google maps form control toevoegt. Hiermee kunnen we de locaties weergeven van geregistreerde festivals.  


