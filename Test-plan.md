# Testplan

### Acceptatietest

Voor de acceptatietest hanteren we de volgende doelen: Is het systeem acceptabel, Is het beter dan het huidige systeem/product en kan de gebruiker er zo mee aan de “slag” gaan. Daarnaast horen er bij de acceptatietest verschillende Testsoorten die we kunnen hanteren. Deze soorten bevatten: een shadow test, een usability test, een performancetest, een volume test, een stresstest en een monkey test. Niet alle testen zijn nodig voor ons product. Daarom gaan wij alleen de volgende tests gebruiken:

**Shadow tests**: Alle normale handelingen worden hierbij doorlopen, van eerste tot en met laatste stap. De nadruk ligt op de koppelvlakken: leidt de eerste handeling tot een gewenst eindresultaat?


**Test 1: Sales maakt offerte aan op basis van plan** Resultaat: Er is een nieuwe offerte toegevoegd zonder fouten.
Stappenplan:
* Stap 1: Open Offerte Opstellen pagina in FAP.
* Stap 2: Voer klantnaam in: “Lowlands”.
* Stap 3: Voer eventnaam in: “Lowlands 2019”.
* Stap 4: Voer datum in: “11-10-2019”.
* Stap 5: Voer duur in uren in: “6”.
* Stap 6: Voer soort inspectie in: “controle”.
* Stap 7: Voer aantal inspecteurs in: “1”.
* Stap 8: Voer offertebedrag in: “300000”.
* Stap 9: Voer overige informatie in: “geen”.
* Stap 10: Voer e-mail klant in: “lowlands@cool.nl”.
* Stap 11: Voer telefoonnummer klant in: “0621482915”.
* Stap 12: Druk op offerte opslaan.
* Stap 13: Controleer of de offerte is toegevoegd aan “Offerte overzicht”.

**Test 2: Sales maakt offerte aan op basis van plan** Resultaat: Er komt een pop-up met een foutmelding
Stappenplan:
* Stap 1: Open Offerte Opstellen pagina in FAP.
* Stap 2: Voer klantnaam in: “Lowlands”.
* Stap 3: Voer eventnaam in: “Lowlands 2019”.
* Stap 4: Voer datum in: “11-10-2019”.
* Stap 5: Voer duur in uren in: “6”.
* Stap 6: Voer soort inspectie in: “controle”.
* Stap 7: Voer aantal inspecteurs in: “1”.
* Stap 8: Voer offertebedrag in: “300000”.
* Stap 9: Voer overige informatie in: “geen”.
* Stap 10: Voer e-mail klant in: “dit is een fout”.
* Stap 11: Voer telefoonnummer klant in: “0621482915”.
* Stap 12: Druk op offerte opslaan.
* Stap 13: Controleer of er een pop-up is gekomen met een foutmelding.

**Test 3: Sales deelt offerte met de klant**
Resultaat: De offerte is verstuurd naar de klant.
Stappenplan:
* Stap 1: Open de “offerte overzicht” pagina in FAP.
* Stap 2: Zoek op klantnaam: “Lowlands”.
* Stap 3: Druk op “Versturen naar klant”.
* Stap 4: Bevestig door op ”Ja” te klikken.
* Stap 5: Controleer in de “sales mail” of de offerte is verstuurd naar de klant.

**Test 4: Datum van inspectie inplannen**
Resultaat: De datum van de inspectie is ingepland
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Druk op “Nieuwe inspectie”.
* Stap 3: Vul klantnaam in: “Lowlands”.
* Stap 4: Vul datum van inspectie in: “11-10-2019”.
* Stap 5: Druk op opslaan.
* Stap 6: Controleer in het overzicht of de datum is aangepast.

**Test 5: Datum van inspectie inplannen**
Resultaat: De datum van de inspectie is ingepland
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Druk op “Nieuwe inspectie”.
* Stap 3: Vul klantnaam in: “Lowlands”.
* Stap 4: Vul datum van inspectie in: “zeven september”.
* Stap 5: Druk op opslaan.
* Stap 6: Controleer of je een pop-up krijgt met een foutmelding.

**Test 6: Kijken welke inspecteurs beschikbaar zijn**
Resultaat: Bekijk of er inspecteurs beschikbaar zijn.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Druk op beschikbaarheid inspecteurs.
* Stap 5: Controleer of beschikbare inspecteurs worden getoond.

**Test 7: Inspecteur(s) inplannen op inspectie**
Resultaat: De inspecteurs zijn ingepland
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Druk op beschikbaarheid inspecteurs.
* Stap 5: Vink inspecteur “Pieter Hendrik” aan.
* Stap 6: Vink inspecteur “Mark Bijlsma” aan.
* Stap 7: Druk op “inplannen”.
* Stap 8: Open de inspectie opnieuw en controleer of de inspecteurs zijn toegevoegd.

**Test 8: Vragenlijst opstellen**
Resultaat: De vragenlijst is opgesteld
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Druk op nieuwe vragenlijst.
* Stap 5: Voer vraag in: “Dit is een test vraag?”.
* Stap 6: Druk op opslaan.
* Stap 7: Open de inspectie opnieuw en controleer of de vraag is toegevoegd.

**Test 9: Vragenlijst delen met inspecteurs en klant**
Resultaat: De vragenlijst is gedeeld met de inspecteurs en klant.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Druk op “vragenlijst delen met klant en inspecteurs”.
* Stap 5: Controleer in de “Festi Spec Mail” of er een mail is verzonden naar de klant en alle inspecteurs

**Test 10: Vragenlijst invullen door inspecteur**
Resultaat: De vragenlijst is ingevuld en opgeslagen door de inspecteur.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Open de gekoppelde vragenlijst voor klantnaam “Lowlands”.
* Stap 3: Druk op de vraag “is het veilig hier?”.
* Stap 4: Vul bij antwoord in: “Ja”.
* Stap 5: Sla het antwoord op.
* Stap 6: Controleer of het antwoord is opgeslagen bij de gekoppelde vragenlijsten.

**Test 11: Gegevens verwerken**
Resultaat: De vragenlijst is verwerkt.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Open de gekoppelde vragenlijst voor klantnaam “Lowlands”.
* Stap 3: Druk op knop gegevens verwerken.
* Stap 4: Open de “inspecties” pagina in FAP.
* Stap 5: Controleer of het alle gegevens zijn verwerkt.

**Test 12: Grafieken maken**
Resultaat: De grafieken bij de inspectie zijn gegenereerd.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Open de Inspectie “Lowlands”.
* Stap 3: Druk op knop grafieken genereren.
* Stap 4: Controleer of er grafieken zijn gegenereerd.

**Test 13: Rapport delen met klant**
Resultaat: Het rapport is verstuurd naar de klant.
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Open de Inspectie “Lowlands”.
* Stap 3: Druk op knop “rapport versturen naar klant”.
* Stap 4: Controleer in “Festi Spec mail” of er een mail is verstuurd naar de klant.

**Test 14: Vragen toevoegen**
Resultaat: Nieuwe vraag is toegevoegd aan vragenlijst
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Open vragenlijst.
* Stap 5: Voer vraag in: “Dit is een nieuwe vraag?”.
* Stap 6: Druk op opslaan.
* Stap 7: Open de inspectie opnieuw en controleer of de vraag is toegevoegd.

**Test 15: Vragen Wijzigen**
Resultaat: Vraag is gewijzigd in de lijst
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Open vragenlijst.
* Stap 5: Druk op edit bij vraag: “Dit is een nieuwe vraag?”.
* Stap 5: Wijzig de vraag naar: “Dit is een nieuwe gewijzigde vraag?”.
* Stap 6: Druk op opslaan.
* Stap 7: Open de inspectie opnieuw en controleer of de vraag is gewijzigd.

**Test 16: Vragen verwijderen**
Resultaat: Vraag is verwijderd in de lijst
Stappenplan:
* Stap 1: Open de “inspecties” pagina in FAP.
* Stap 2: Zoek op inspectie: “Lowlands”.
* Stap 3: Open inspectie: “Lowlands”.
* Stap 4: Open vragenlijst.
* Stap 5: Druk op verwijder bij de vraag: “Dit is een nieuwe gewijzigde vraag?”.
* Stap 6: Druk op opslaan.
* Stap 7: Open de inspectie opnieuw en controleer of de vraag is verwijderd.

# Technische test

**Test 1: Offerte aanmaken**
* Stap 1: Maak een nieuwe juiste offerte aan in de applicatie
* Stap 2: Controleer of de ingegeven gegevens overeenkomen in de database

**Test 2: Offerte verwijderen**
* Stap 1: Selecteer een offerte
* Stap 2: Druk op “Verwijderen”
* Stap 3: Bevestig door op “Ja” te klikken
* Stap 4: Controleer in de database of de offerte is verwijderd.

**Test 3: Offerte aanpassen**
* Stap 1: Selecteer een offerte
* Stap 2: Maak wijzigingen aan in het document
* Stap 3: Klik op “Opslaan”
* Stap 4: Controleer in de database of de offerte juist is gewijzigd.

**Test 4: Dubbele gegevens**
* Stap 1: Stel een nieuwe vragenlijst op
* Stap 2: Vul in deze vragenlijst 2 dezelfde vragen in
* Stap 3: Klik op “Opslaan”
* Stap 4: Controleer of de 2 vragen zij opgeslagen in de database zonder foutmeldingen

**Test 5: Offline werken**
* Stap 1: Zorg dat het apparaat verbonden is met het internet
* Stap 2: Log in met account “test-admin” en het wachtwoord “testing”
* Stap 3: Nadat het inloggen in gelukt, verbreek de verbinding met het internet
* Stap 4: Controleer of de vragenlijst overzicht te openen is.
* Stap 5: Open een willekeurige vragenlijst
* Stap 6: Controleer of deze juist is geopend en alle vragen tonen.
 
**Test 6: Offlinewijzigingen aanbrengen**
* Stap 1: Zorg dat het apparaat verbonden is met het internet
* Stap 2: Log in met account “test-admin” en het wachtwoord “testing”
* Stap 3: Nadat het inloggen in gelukt, verbreek de verbinding met het internet
* Stap 4: Maak wijzigingen aan in een willekeurige vragenlijst
* Stap 5: Klik op “Opslaan”
* Stap 6: bevestig door op “Ja” te klikken
* Stap 7: Zorg dat het apparaat weer verbinding heeft met het internet.
* Stap 8: Controleer of de gemaakte wijzigingen juist zijn verwerkt in de database.

**Test 7: Inloggen met verkeerd wachtwoord**
* Stap 1: Maak een nieuwe gebruiker aan in de database met als gebruikersnaam “test1” en als wachtwoord “wachtwoord”
* Stap 2: Probeer vervolgens in te loggen met als gebruikersnaam “test1” en als wachtwoord “password”
* Stap 3: Controleer of de applicatie een foutmelding geeft.

**Test 8: Vragenlijst invullen**
* Stap 1: Maak een nieuwe vragenlijst aan met de naam “test”
* Stap 2: Vul 5 nieuwe in
* Stap 3: Beantwoord de vragen op een inspecteurs account
* Stap 4: Controleer of de ingevulde vragen goed in de database zijn verwerkt

