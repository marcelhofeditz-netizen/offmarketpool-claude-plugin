# Offmarketpool für Claude

Off-Market-Immobilien finden, diskret anbieten und durchrechnen – direkt in Claude.
Offmarketpool ist die Off-Market-Plattform der Dr. Hofeditz Real Estate GmbH, Hamburg (https://offmarketpool.de).

## Was das Plugin kann

| Skill | Für wen | Was er macht |
|---|---|---|
| objekte-finden | Käufer, Investoren | Off-Market-Objekte suchen, Suchprofil anlegen, Exposé anfragen |
| objekt-anbieten | Eigentümer, Makler | Objekt diskret als Entwurf einstellen, Unterlagen hochladen |
| investment-check | alle | Faktor, Rendite, Finanzierung, Cashflow, Zinsdeckung, Break-even |
| standort-analyse | alle | Lage, Mietspiegel, Bodenrichtwert, Marktentwicklung |

## Installation

In Claude Code:

```
/plugin install offmarketpool --marketplace marcelhofeditz-netizen/offmarketpool-claude-plugin
```

In der Claude-App: Plugin-Datei aus den Releases hinzufügen bzw. nach Aufnahme ins Verzeichnis dort auf „Hinzufügen“ tippen.

## Verbindung

Das Plugin verbindet den Offmarketpool-Connector (`https://offmarketpool.de/api/mcp`, Anmeldung per OAuth).
Beim ersten Aufruf meldet man sich mit seinem Offmarketpool-Konto an. Registrierung kostenlos auf https://offmarketpool.de.

## Vertraulichkeit

Objektdaten sind vertraulich. Adresse, Exposé und Datenraum gibt es erst nach unterzeichneter Vertraulichkeitsvereinbarung (ohne Vertragsstrafe).

## Hinweis

Die Skills liefern Zahlen und Einordnung, keine Anlage-, Steuer- oder Rechtsberatung.

## Kontakt

Dr. Hofeditz Real Estate GmbH · Am Klein Flottbeker Bahnhof 55 · 22609 Hamburg · marcel@offmarketpool.com
