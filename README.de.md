🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · **DE** · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika für Home Assistant

Offizielle Home-Assistant-Integration für die dezentralen Lüftungsgeräte mit Wärmerückgewinnung von **Ambientika** (zum Beispiel SMART und OFFICE). Entwickelt und gepflegt von der **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Südtirol, dem Hersteller von Ambientika.

## Was in Home Assistant erscheint

- **Klima-Entität** je Gerät: Betriebsart, Lüfterstufe und Feuchteschwelle in einer Karte, mit Temperatur und Luftfeuchtigkeit
- **Auswahlfelder:** Betriebsart, Lüfterstufe, Feuchteschwelle, Dämmerungssensor
- **Sensoren:** Temperatur und Luftfeuchtigkeit (auch gemittelt über 30 Minuten), Luftqualität, Filterstatus
- **Taste:** Filter-Reset nach dem Filterwechsel
- **NeuraCell-X®:** Radonschutz und Taupunktsteuerung; die Quellen sind Home-Assistant-Entitäten, die Sie auswählen

**Gekoppelte Geräte:** Ein Slave läuft mit dem Master seiner Zone. Stellen Sie die Betriebsart am Master ein.

## Voraussetzungen

- Die Geräte sind **in der Ambientika App eingerichtet** und laufen dort.

## Installation

1. **HACS** öffnen und nach **Ambientika for Home Assistant** suchen (Home Assistant 2026.11 und neuer: **Einstellungen → Marketplace**). Oder diese Schaltfläche verwenden:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installieren und Home Assistant neu starten.
3. Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** nach **Ambientika** suchen und mit E-Mail-Adresse und Passwort der Ambientika App anmelden. Alle Geräte des Kontos werden automatisch hinzugefügt.

## Mit oder ohne Cloud

Die Integration liest und steuert die Geräte über die Ambientika Cloud, mit demselben Konto wie die Ambientika App. Home Assistant braucht dafür eine Internetverbindung.

Für Power-User, die unabhängig von unseren Servern sein wollen, gibt es die [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): In ihrem lokalen Modus sprechen die Geräte direkt mit Ihrem Heimserver, komplett ohne Cloud. In Home Assistant erscheinen die Geräte dann über MQTT, mit denselben Entitäten wie mit dem Add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mehr

- Dies ist die Kurzanleitung. Alle Einstellungen, Werte und die vollständige Fehlersuche stehen in der [englischen Anleitung](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Grundriss mit Luftströmung:** Die kostenlose [Ambientika Web-App](https://app.ambientika.it) zeigt die Geräte im eigenen Grundriss und die Luft, die zwischen ihnen strömt. Angemeldet wird mit demselben Ambientika-Konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; ist eine eingetragene Marke von S&uuml;dwind / Ambientika. Zum Patent angemeldet.*
