---
name: standort-analyse
description: This skill should be used when the user asks about a German real estate location or market – e.g. "Wie ist die Lage in Leipzig-Gohlis?", "Mietspiegel Dortmund", "Bodenrichtwert für diese Adresse", "Lohnt sich Kassel als Investmentstandort?", "Wie entwickeln sich die Mieten in Kiel?", "location analysis for an apartment building in Hanover".
---

# Standort- und Marktanalyse

Beurteile eine Lage oder einen Markt für Immobilieninvestments mit den Marktdaten des Offmarketpools (Standort, Region, Mietspiegel, Bodenrichtwerte, Zeitreihen, Baurecht), ergänzt um Websuche, wo die Tools nichts liefern.

## Ablauf

1. **Ort festlegen:** Adresse, Stadtteil oder Stadt. Bei einer Objekt-ID den Ort aus den Objektdaten nehmen (Adresse nur verwenden, wenn die Plattform sie dem Nutzer liefert).
2. **Daten abrufen** über die Research-Tools des Connectors, soweit vorhanden:
   - Makrolage: Einwohnerentwicklung, Kaufkraft, Arbeitsmarkt, Prognosen
   - Mikrolage: Infrastruktur, ÖPNV, Nahversorgung
   - Mieten: Mietspiegel bzw. Vergleichsmieten, Entwicklung über die Zeit
   - Bodenrichtwert
   - Bei Grundstücken: Planungsrecht (Bebauungsplan, § 34 BauGB)
3. **Einordnen:** Stärken, Risiken, Mietsteigerungspotenzial gegenüber der Ist-Miete, Vergleich mit ähnlichen Städten, wenn hilfreich.
4. **Kompakt ausgeben:** kurzes Fazit oben, dann die Zahlen mit Quelle und Stand. Auf Wunsch als Dokument zum Weitergeben.

## Regeln (Pflicht)

- Jede Zahl mit Quelle und Datum. Nichts schätzen, ohne es als Schätzung zu kennzeichnen.
- Baurechtliche Werte sind rechnerisch bzw. informativ – nie als genehmigungsfähig bezeichnen.
- Keine Anlageberatung: Lage beurteilen ja, Kaufempfehlung nein.
- Zu einem konkreten Objekt anschließend den Skill `investment-check` anbieten; passende Objekte in der Region über `objekte-finden`.
