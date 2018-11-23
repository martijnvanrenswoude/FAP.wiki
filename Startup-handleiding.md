# Startup handleiding

Het is mogelijk dat er een nieuwe ontwikkelaar toetreedt tot ons team. Om de toetreding zo soepel mogelijk te laten verlopen is er onderstaand een startup handleiding uiteengezet. We gaan hierbij uit van een toetreder die kennis heeft van programmeren en zullen dan ook geen verdere uitleg geven over programmeren an sich.

_De omgeving_

In dit project werkt Epic Enterprise in de .NET taal C#. We gebruiken hiervoor Visual Studio Enterprise 2017 en raden een nieuwe ontwikkelaar aan dit ook te doen. Onderstaand volgt een korte uitleg waarin we het downloaden en installeren van Visual Studio Enterprise 2017 toelichten.
1)	Visual Studio Enterprise kun je downloaden via de volgende link: [https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/) 
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%201.png)
2)	Kies voor de omlijnde versie: je downloadt hiermee een trial van Visual Studio Enterprise.
3)	Je komt terecht in de Visual Studio Installer, hier moet je aangeven welke pakketten je precies wil installeren. Kies in het tabblad ‘workloads’ voor de pakketten “.NET desktop development”, “Universal Windows Platform development”, “ASP.Net and web development” en, onderaan, “.NET Core Cross Platform development”.
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%202.png)
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%203.png)
4)	Check hierna of in het tabblad individual components alle .NET Frameworks zoals onderstaand weergegeven staan aangevinkt.
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%204.png)
5)	Als je alles hebt geselecteerd kun je rechtsonder op install beginnen waarna de installatie begint. Is alles eenmaal gedownload verstrekt een van de Epic Enterprise teamleden je met een product key om de volledige versie tot je beschikking te krijgen
6)	Deze key kun je invullen in het eerste scherm waar je in terecht komt na de installatie:
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%205.png)
7)	Je hebt nu een werkende versie van Visual Studio Enterprise 2017.
Binnen dit project wordt door meerdere ontwikkelaars aan één applicatie gewerkt. Dit doen we vanaf verschillende devices en via het code-sharing platform GitHub. Maak hiervoor een account aan op https://github.com/ en download de GitHub desktopapplicatie van https://desktop.github.com/. Log zowel online als in de desktopapplicatie in met je GitHub account en geef je accountnaam door aan Martijn van Renswoude. Hij zorgt ervoor dat je een uitnodiging krijgt voor onze repository (‘onze’ GitHub). Als je de link in de uitnodiging volgt kom je onze onlinepagina terecht vanwaar je via onderstaande knop je desktop GitHub kunt koppelen aan onze repository:
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%206.png)
Als je bovenstaande stappen hebt gevolgd kun je qua code aan de slag. Je kunt het project vinden in je lokale GitHub repository (waarschijnlijk op je C-schijf) en het project vanuit Visual Studio openen. Let op: open het .SLN-bestand, dat is het bestand waar je de code in kunt schrijven. 
![](https://github.com/martijnvanrenswoude/FAP/blob/master/handleiding%207.png)

_Database_

Ook zal de nieuwe werknemer toegang moeten krijgen tot de database, hiervoor dient een databaseconnectie en configuratie te worden ingesteld. Zodra de database op een server draait zal het serveradres en het wachtwoord van de database in dit bestand worden toegevoegd. Het enige wat een nieuwe ontwikkelaar dan moet doen is Visual Studio, de server toevoegen binnen het lokale project (met connectie gegevens van de database).

