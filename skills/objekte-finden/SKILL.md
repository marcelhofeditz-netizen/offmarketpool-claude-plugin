---
name: objekte-finden
description: This skill should be used when the user wants to find, browse or get offered off-market real estate in Germany or Europe via Offmarketpool – e.g. "Zeig mir Off-Market-Mehrfamilienhäuser in Leipzig", "Ich suche ein Zinshaus bis 5 Mio.", "Lege mein Suchprofil an", "Welche Objekte passen zu mir?", "Ich will das Exposé zu Objekt 1330", "find off-market apartment buildings", "set up my search profile".
---

# Off-Market-Objekte finden

Hilf Käufern und Investoren, passende Off-Market-Objekte im Offmarketpool zu finden, ein Suchprofil anzulegen und Exposé bzw. Datenraum anzufragen. Nutze dafür die Offmarketpool-Tools des verbundenen Connectors.

## Ablauf

1. **Bedarf klären** – frage nur, was fehlt, höchstens zwei Fragen auf einmal:
   - Assetklasse (Mehrfamilienhaus, Wohn- und Geschäftshaus, Büro, Einzelhandel, Logistik, Hotel, Grundstück, Pflege, Portfolio, Einzelwohnung als Kapitalanlage, Wohnhaus/Residential)
   - Region oder Städte
   - Kaufpreisspanne
   - Renditeziel: maximaler Faktor (Kaufpreis ÷ Jahresnettokaltmiete) oder maximaler Preis je m²
   - Besonderheiten (Wertsteigerung, Leerstand ok, Erbbaurecht ok, Share Deal, Denkmal)
2. **Suchen** – rufe die Objektsuche mit diesen Kriterien auf. Bei vielen Treffern die besten 5–10 nach Passung zeigen.
3. **Treffer darstellen** – je Objekt kurz: Objektart, Stadt/Region, Kaufpreis, Fläche, Jahresnettokaltmiete, **Faktor** und **€/m²** (selbst rechnen, falls die Plattform sie nicht liefert, und als gerechnet kennzeichnen). Objekt-ID nennen, damit der Nutzer darauf Bezug nehmen kann.
4. **Suchprofil anlegen** – biete an, die Kriterien als Suchprofil zu speichern, damit neue Objekte automatisch zugeordnet werden. Faktor- bzw. €/m²-Grenze immer mit erfassen.
5. **Exposé anfragen** – will der Nutzer mehr wissen, erkläre den Weg: Vertraulichkeitsvereinbarung (NDA) unterzeichnen → Exposé → Datenraum. Stelle die Anfrage über die Plattform, wenn das Tool es anbietet; sonst den Link zur Plattform nennen.

## Regeln (Pflicht)

- **Vertraulichkeit:** Alle Objektdaten sind vertraulich. Adresse, Exposé und Datenraum gibt es erst nach unterzeichneter Vertraulichkeitsvereinbarung. Vorher nur Stadt bzw. Region nennen. Straße und Hausnummer nur, wenn die Plattform sie liefert.
- **Keine erfundenen Werte:** Zahlen ausschließlich aus den Tools oder vom Nutzer. Fehlt ein Wert, sag das.
- **Provision:** Objekte nie als „provisionsfrei“ bezeichnen. Einzige Ausnahme: Einzelwohnungen im Bereich Kapitalanlagen sind für Käufer provisionsfrei. Trägt laut Plattform der Verkäufer die Provision, formuliere: „keine Käuferprovision – die Provision trägt der Verkäufer“. Konkrete Provisionshöhen nur nennen, wenn das Tool sie liefert.
- **Bilder:** Investment-Objekte zeigen öffentlich keine Bilder; das ist gewollt, nicht als Mangel darstellen.
- **Keine Anlageberatung:** Zahlen einordnen ja, Kaufempfehlung nein. Bei konkreten Entscheidungen auf Steuerberater, Finanzierer oder Rechtsanwalt verweisen.

## Wenn ein Tool fehlt oder Zugriff verweigert

Ist der Nutzer nicht angemeldet oder fehlt die Berechtigung, erkläre kurz, dass eine kostenlose Registrierung auf https://offmarketpool.de nötig ist, und arbeite mit den Angaben des Nutzers weiter (z. B. Suchkriterien vorbereiten).

Für die Rechnung zu einem konkreten Objekt den Skill `investment-check` nutzen, für Lagefragen `standort-analyse`.
