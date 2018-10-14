# **Functioneel ontwerp**

## Project Use Cases


![UC1](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Gegevens%20verwerken.png)
![UC2](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Grafieken%20maken.png)
![UC3](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model1__Offerte%20Aanmaken_1.png)
![UC4](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model2__Offerte%20delen_2.png)
![UC5](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model3__Inspectie%20inplannen_3.png)
![UC6](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model4__Beschikbaarheid%20inspecteurs%20bekijken_4.png)
![UC7](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model5__Inspecteur%20Inplannen_5.png)
![UC8](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model6__Vragenlijst%20opstellen_6.png)
![UC9](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Model7__Vragenlijst%20invullen_7.png)
![UC10](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Rapport%20delen%20met%20klant.png)
![UC11](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Vragen%20toevoegen.png)
![UC12](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/UC_Vragenlijst%20deels%20invoeren%20in%20systeem.png)

## PUC beschrijvingen
BUCnr: 2
PUCnr: 1
PUC naam:	Sales maakt offerte aan op basis van plan
Trigger: Klantwensen, plan
Pre-conditie: Eisen klant vallen binnen werkzaamheden FestiSpec
Geïnteresseerde stakeholders: Klant, Sales, Inspecteurs, Operations
Actors: Sales
Scenario:
1.1 de gebruiker voert details van het gemaakte plan in
1.2 de gebruiker voert de klantdetails in
1.3 het product creëert een inspectie
1.4 het product genereert een offerte
1.5 het product koppelt de offerte aan de inspectie
1.6 de gebruiker drukt op ‘opslaan’
1.7 het product slaat de inspectie op in het systeem

Resultaat: De offerte is opgemaakt en opgeslagen

BUCnr: 2
PUCnr: 2
PUC naam:	Sales deelt offerte met de klant
Trigger: Klantwensen, plan
Pre-conditie: Eisen klant vallen binnen werkzaamheden FestiSpec
Geïnteresseerde stakeholders: Klant, Sales, Inspecteurs, Operations
Actors: Sales
Scenario:
2.1 de gebruiker voert de klantnaam in
2.2 het product laat de inspectie zien
2.3 de gebruiker selecteert de offerte
2.4 de gebruiker drukt op “Versturen naar klant”
2.5 het product stuurt de offerte naar de klant

Resultaat: De offerte is verstuurd naar de klant

BUCnr: 3
PUCnr: 1
PUC naam:	Datum van inspectie inplannen
Trigger: Goedkeuring klant
Pre-conditie: Klant heeft de offerte ontvangen en bekeken
Geïnteresseerde stakeholders: Klant, Sales, Operationele afdeling, Inspecteurs
Actors: Operationele afdeling
Scenario: 
1.1 de gebruiker opent de inspectie
1.2 de gebruiker bekijkt wanneer de dag van inspectie in
1.3 de gebruiker voert de datum in in het systeem
1.4 het product slaat de datum op in het systeem

Resultaat: De datum van de inspectie is ingepland

BUCnr: 3
PUCnr: 2
PUC naam:	Kijken welke inspecteurs beschikbaar zijn
Trigger: Goedkeuring klant
Pre-conditie: Klant heeft de offerte ontvangen en bekeken
Geïnteresseerde stakeholders: Klant, Sales, Operationele afdeling, Inspecteurs
Actors: Operationele afdeling
Scenario: 
2.1 de gebruiker opent de geplande inspectie (2.1.6)
2.2 de gebruiker drukt op “beschikbaarheid inspecteurs”
2.3 het product laat inspecteurs zien die die dag beschikbaar zijn

Resultaat: De beschikbare inspecteurs worden getoond op het scherm

BUCnr: 3
PUCnr: 3
PUC naam:	Inspecteur(s) inplannen op datum van inspectie 
Trigger: Goedkeuring klant
Pre-conditie: Klant heeft de offerte ontvangen en bekeken
Geïnteresseerde stakeholders: Klant, Sales, Operationele afdeling, Inspecteurs
Actors: Operationele afdeling
Scenario: 
3.1 de gebruiker kijkt naar de inspecteurs die beschikbaar zijn (3.2.3)
3.2 de gebruiker vinkt de inspecteurs aan
3.3 de gebruiker drukt op “inplannen”
3.4 het product koppelt de inspecteurs aan de inspectie

Resultaat: De inspecteurs zijn ingepland

BUCnr: 4
PUCnr: 1
PUC naam:	Vragenlijst opstellen
Trigger: Goedkeuring klant
Pre-conditie: Klant heeft de offerte ontvangen en bekeken
Geïnteresseerde stakeholders: Klant, Sales, Operationele afdeling, Inspecteurs
Actors: Sales, Operationele afdeling
Scenario: 
1.1 de gebruiker opent de geplande inspectie (3.1.3)
1.2 de gebruiker voert de vragen in
1.3 de gebruiker drukt op vragenlijst opslaan

Resultaat: Vragenlijst is opgesteld

BUCnr: 4
PUCnr: 2
PUC naam:	Vragenlijst delen met inspecteur(s) en klant
Trigger: Goedkeuring klant
Pre-conditie: Klant heeft de offerte ontvangen en bekeken
Geïnteresseerde stakeholders: Klant, Sales, Operationele afdeling, Inspecteurs
Actors: Sales, Operationele afdeling
Scenario: 
2.1 de gebruiker opent de geplande inspectie (3.1.3)
2.2 de gebruiker drukt op vragenlijst delen met klant en inspecteurs
2.3 het product stuurt de vragenlijst naar de klant en de inspecteurs

Resultaat: Vragenlijst is gedeeld met de inspecteurs en klanten

BUCnr: 5
PUCnr: 1
PUC naam:	Vragenlijst invullen
Trigger: Inspecteur(s) arriveert/arriveren
Pre-conditie: Inspecteur(s) is/zijn aanwezig en vragenlijst is opgesteld
Geïnteresseerde stakeholders: Klant, Inspecteurs, Operational manager
Actors: Inspecteurs
Scenario: 
1.1 de gebruiker opent de geplande inspectie (3.1.3)
1.2 de gebruiker opent de gekoppelde vragenlijst (4.2.3)
1.3 de gebruiker drukt op een vraag
1.4 de gebruiker vult het antwoord in
1.5 het product slaat het antwoord op

Resultaat: De vragenlijst is ingevuld

BUCnr: 5
PUCnr: 2
PUC naam:	Gegevens verwerken
Trigger: Inspecteur(s) arriveert/arriveren
Pre-conditie: Inspecteur(s) is/zijn aanwezig en vragenlijst is opgesteld
Geïnteresseerde stakeholders: Klant, Inspecteurs, Operational manager
Actors: Inspecteurs, Operational manager
Scenario: 
2.1 de gebruiker opent de geplande inspectie (3.1.3)
2.2 de gebruiker opent de gekoppelde vragenlijst (4.2.3)
2.3 de gebruiker drukt op ‘gegevens verwerken’
2.4 het product verwerkt de gegevens

Resultaat: De gegevens zijn verwerkt

BUCnr: 6
PUCnr: 1
PUC naam:	Grafieken maken
Trigger: Vragenlijsten
Pre-conditie: Gegevens van vragenlijst zijn verzameld
Geïnteresseerde stakeholders: Klant, Inspecteurs, Operational manager
Actors: Operational manager
Scenario: 
1.1 de gebruiker opent de geplande inspectie (3.1.3)
1.2 de gebruiker drukt op “grafieken genereren”
1.3 het product genereert grafieken bij de verzamelde gegevens

Resultaat: De grafieken bij de inspectie zijn gegenereerd

BUCnr: 6
PUCnr: 2
PUC naam:	Rapport delen met klant
Trigger: Vragenlijsten
Pre-conditie: Gegevens van vragenlijst zijn verzameld
Geïnteresseerde stakeholders: Klant, Inspecteurs, Operational manager
Actors: Operational manager
Scenario: 
2.1 de gebruiker opent de geplande inspectie (3.1.3)
2.2 de gebruiker drukt op “rapport versturen”
2.3 het product verstuurt het rapport naar de klant

Resultaat: Het rapport is verstuurd naar de klant

BUCnr: 7
PUCnr: 1
PUC naam:	Vragen toevoegen 
Trigger: Klant vindt vragenlijst niet volledig dekkend
Pre-conditie: Het evenement is meerdaags
Geïnteresseerde stakeholders: Klant, Operationele afdeling, Inspecteurs
Actors: Klant, Inspecteurs
Scenario:
1.1 de gebruiker opent de vragenlijst 
1.2 de gebruiker voert een nieuwe vraag in
1.3 de gebruiker slaat de vraag op
1.4 het product voegt de vraag toe aan de vragenlijst
Resultaat: Nieuwe vraag is toegevoegd aan vragenlijst

BUCnr: 7
PUCnr: 2
PUC naam:	Vraag wijzigen	
Trigger: Klant vindt vragenlijst niet volledig dekkend
Pre-conditie: Het evenement is meerdaags
Geïnteresseerde stakeholders: Klant, Operationele afdeling, Inspecteurs
Actors: Klant, Inspecteurs
Scenario:
2.1 de gebruiker opent de vragenlijst 
2.2 de gebruiker wijzigt de desbetreffende vraag
2.3 de gebruiker slaat de verandering op
2.4 het product wijzigt de vraag in de lijst

Resultaat: vraag is gewijzigd in de lijst

BUCnr: 7
PUCnr: 3
PUC naam:	Vraag verwijderen	
Trigger: Klant vindt vragenlijst niet volledig dekkend
Pre-conditie: Het evenement is meerdaags
Geïnteresseerde stakeholders: Klant, Operationele afdeling, Inspecteurs
Actors: Klant, Inspecteurs
Scenario:
3.1 de gebruiker opent de vragenlijst 
3.2 de gebruiker verwijdert de desbetreffende vraag
3.3 de gebruiker slaat de verandering op
3.4 het product verwijdert de vraag in de lijst

Resultaat: vraag is verwijdert uit de lijst
BUCnr: 8
PUCnr: 8.1
PUC naam:	Vragenlijst deels invoeren in systeem	
Trigger: Vragenlijst is deels ingevuld
Pre-conditie: Medewerker FestiSpec is aanwezig op evenement
Geïnteresseerde stakeholders: Klant, Operationele afdeling, Inspecteurs, FestiSpec medewerker
Actors: Inspecteurs, FestiSpec medewerker
Scenario:h
8.1 de gebruiker vult vragenlijst deels in
8.2 de gebruiker slaat de ingevulde vragen op
8.3 het systeem geeft de veranderingen weer	
Resultaat: vragenlijst is deels doorgevoerd

## Requirements 
**Requirements**  
![reqs](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Requirements_FestiSpec.JPG)  
**Definities**  
![def](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Begrippen_Requirements_Festispec.JPG)

## Navigatie Modellen
![a](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/navigatie%20model1.jpg)
![b](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/navigatie%20model2.jpg)

## Wireframes
![1](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Scherm%201.JPG)
![2](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Scherm%202.JPG)
![3](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Scherm%203.JPG)
![4](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Scherm%204.JPG)

## Onderzoek

In dit onderzoek vergelijken wij soortgelijke ERP systemen met een reeks aan criteria, daarna wordt op basis daarvan een shortlist opgesteld. In deze shortlist komen de beste ERP systemen terug waaruit wij ons ERP systeem op gaan baseren.   
![1](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Longlist.JPG)
![2](https://github.com/martijnvanrenswoude/FAP/blob/Functioneel-Ontwerp/Shortlist.JPG)
Hierboven worden de beste 3 ERP systemen weergegeven. Uit het onderzoek blijkt dat deze ERP systemen het beste op het gebied van kwaliteit en functionaliteit scoren.  





