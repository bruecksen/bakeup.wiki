# Bakeup MVP


## SOLAWI/ABO  Modell
Menschen wollen Brot, gehen auf eine Internetseite und auf der Internetseite melden sie sich an. Dort wird der nächste, die nächsten Backtage angezeigt mit unterschiedlichen Broten und Anzahl und Eigenschaften angezeigt. user können sich für den Backtag anmelden (bekommen dann Brot). 
Menschen können ein Abo model kaufen, Auswahl Anzahl Brote pro Woche kostet Richtwert. Menschen wählen einfach aus wieviel Brot sie pro Woche haben wollen und was sie dafür bezahlen können. Geld wird dann pro Monat abgebucht.



## Backshop
- Useraccounts (Depot)
- Produkte
- Kategorien
- Metaprodukt (spezial brot, gemüse der solawi)
- Backtage / Bestellziel
- Bestellung sagt ob ich an dem Tag Backwaren haben möchte
- (Bezahl Abo Modell, unabhängig von der Ware, für ein Jahr?)
- Bestellstatus

## Backstube
- Produkte
- Rezepte
- Abläufe
- Warenbedarf
- Waren
- (Lager)
- (Lieferant)
- Backplan/Produktionsplan
- Istbestand/Sollbestand (was passiert mit der differenz?)
- Lieferschein (depot, filiale, personengebunden)



## Graubrot

Vorteig
Zutaten: Roggenmehl 1150, Wasser, Sauerteig 
Anweisungen: Mischen, Kneten, 
Dauer: 15 Minuten
Produkt: Vorteig 

Teigruhe
Anweisungen: Abfüllen
Zutaten: Vorteig, Teigwanne
Dauer: 1 Stunde
Produkt: Vorteig (gereift)

Hauptteig
Zutaten: Vorteig (gereift), Roggenmehl 1150, Weizenmehl 1050, Wasser, Salz, Rübensirup
Anweisungen: Kneten
Dauer: 15 Minuten
Produkt: Graubrotteig

Teigruhe
Anweisungen: Abfüllen
Zutaten: Graubrotteig, Teigwanne
Dauer: 2 Stunde
Produkt: Graubrotteig (gereift)

Aufarbeiten
Answeisungen: Teilen, formen und ins körbchen
Zutaten: Graubrotteig (gereift), Gärkörbchen
Produkt: Graubrote (roh)

Stückgare
Anweisungen: Stehen bei 25°C
Zutaten: Graubrot (roh)
Produkt: Graubrot (gereift)

Backen
Anweisungen: bei 250°C fallend auf 220°C für 60 Minuten
Zutaten: Graubrot (gereift)
Produkt: Graubrot
 


## Produktionsplanung:
- Backtag festlegen
- Produktionstag anlegen
- Anzeige aller Produkte inklusive Zwischenprodukte (composable)
- Bestellungen aufteilen in Batches
- Aggregieren aller Zwischenprodukte
- Portonieren aller Zwischenprodukte
- Terminieren aller Zwischenprodukte
- Produktionsplan (pdf)


## Bestellung:
Bäcker fügt bestellbare Produkte und die dazugehörigen Backtage mit einer maximalen Bestellmenge hinzu.
Kunde geht auf die Webseite und meldet sich an. Der Kunde wählt ein Brot-Abo (turnus: wöchentlich, zwei wöchentlich, monatlich) aus. Kunde bekommt Backtage der nächsten Wochen angezeigt und wählt passende Backtage aus und kann Bestellung anpassen. X Tage vor dem Backtag kann die Bestellung nicht mehr verändert werden, alle Bestellungen stehen fest.

## Kunde Onboarding:
Kundendaten aufnehmen (Name, Anschrift, Email, Telefon), (Kundendepot/Verkaufsstelle)

## Rezept erstellen:
Bäcker will Weizenbrötchen backen:
1. Legt weizenbrötchen als produkt an
2. legt Hauptteig Weizenbrötchenteig an
3. wählt Weizenvorteig aus Vorteig liste aus oder erstellt einen neuen Vorteig
4. wählt weitere Zutaten für den Hauptteig aus oder erstellt diese
5. Kann verhältnisse durch einfache anpassung der TA oder prozente der Mehle und Hefen/Sauerteigen einstellen

