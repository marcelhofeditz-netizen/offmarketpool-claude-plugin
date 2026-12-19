---
name: investment-check
description: This skill should be used when the user wants to evaluate a German real estate investment – e.g. "Rechne mir das Objekt durch", "Lohnt sich das Zinshaus?", "Welcher Faktor ist ok?", "Cashflow bei 70 % Finanzierung", "Ist der Preis fair?", "Investment-Check für Objekt 887", "calculate yield and cash flow for this property".
---

# Investment-Check

Rechne eine Immobilie als Kapitalanlage nachvollziehbar durch: Kennzahlen, Finanzierung, Cashflow, Einordnung. Werte kommen aus dem Offmarketpool (Objektdaten, Marktdaten) oder vom Nutzer.

## Ablauf

1. **Daten holen:** Bei einer Objekt-ID die Objektdaten über den Connector abrufen. Sonst beim Nutzer erfragen: Kaufpreis, Jahresnettokaltmiete (Ist), Fläche, Bundesland, Baujahr/Zustand. Bewirtschaftungskosten pauschal ansetzen, wenn unbekannt, und das kennzeichnen.
2. **Marktdaten ergänzen**, wenn die Tools sie bieten: aktuelle Bauzinsen, Mietspiegel bzw. Vergleichsmieten, Bodenrichtwert. Quelle und Stand nennen.
3. **Rechnen** – mit Code, nicht im Kopf. Formeln und Annahmen in `references/kennzahlen.md`.
4. **Ergebnis zeigen** – kompakt:
   - Faktor (Ist und ggf. Soll), Bruttorendite, €/m² Kaufpreis, Ist-Miete €/m² vs. Marktmiete
   - Gesamtinvestition inkl. Kaufnebenkosten
   - Finanzierung: Darlehen, Rate, Zinsdeckung (Brutto-Jahresnettokaltmiete ÷ Zinslast), DSCR, positiver/negativer Leverage
   - Cashflow vor Steuern pro Jahr und Monat
   - Break-even-Faktor (= 1 ÷ Zinssatz) im Vergleich zum Kaufpreisfaktor
5. **Einordnen:** Was spricht dafür, was dagegen, welche Annahmen sind am empfindlichsten (meist Zins und Miete). Optional eine kleine Sensitivität (Zins ±1 %, Miete ±10 %).
6. Auf Wunsch eine Excel-Datei mit den Annahmen als Eingabezellen erstellen.

## Regeln (Pflicht)

- Jede Zahl ist entweder Plattform-/Marktdaten (mit Quelle), Angabe des Nutzers oder als Annahme gekennzeichnet. Nichts erfinden.
- Faktor immer auf Basis der **Nettokaltmiete**.
- Maklerprovision gehört in die Kaufnebenkosten. Ihre Höhe aus den Objektdaten übernehmen; fehlt sie, als Annahme ausweisen. Nie „provisionsfrei“ unterstellen.
- Grunderwerbsteuer je Bundesland aus `references/kennzahlen.md`; bei Unsicherheit aktuellen Satz nachschlagen.
- **Keine Steuer-, Rechts- oder Anlageberatung.** Am Ende kurz darauf hinweisen, dass Finanzierung und Steuern im Einzelfall mit Fachleuten geklärt werden sollten. Keine Kaufempfehlung aussprechen.
