🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · **NL** · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika voor Home Assistant

Officiële Home Assistant-integratie voor de decentrale ventilatie-units met warmteterugwinning van **Ambientika** (bijvoorbeeld SMART en OFFICE). Ontwikkeld en onderhouden door **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Zuid-Tirol, de fabrikant van Ambientika.

## Wat in Home Assistant verschijnt

- **Klimaatentiteit** per unit: bedrijfsmodus, ventilatorstand en vochtdrempel in één kaart, met temperatuur en luchtvochtigheid
- **Keuzelijsten:** bedrijfsmodus, ventilatorstand, vochtdrempel, schemersensor
- **Sensoren:** temperatuur en luchtvochtigheid (ook gemiddeld over 30 minuten), luchtkwaliteit, filterstatus
- **Knop:** filterreset na het vervangen van de filters
- **NeuraCell-X®:** radonbescherming en dauwpuntregeling; de bronnen zijn Home Assistant-entiteiten die u kiest

**Gekoppelde units:** een Slave werkt met de Master van zijn zone. Stel de bedrijfsmodus in op de Master.

## Voorwaarden

- De units zijn **ingesteld in de Ambientika-app** en werken daar.

## Installatie

1. Open **HACS** en zoek naar **Ambientika for Home Assistant** (Home Assistant 2026.11 en nieuwer: **Instellingen → Marketplace**). Of gebruik deze knop:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installeer de integratie en start Home Assistant opnieuw.
3. Zoek onder **Instellingen → Apparaten & diensten → Integratie toevoegen** naar **Ambientika** en meld u aan met het e-mailadres en wachtwoord van de Ambientika-app. Alle units van het account worden automatisch toegevoegd.

## Met of zonder cloud

De integratie leest en bestuurt de units via de Ambientika-cloud, met hetzelfde account als de Ambientika-app. Home Assistant heeft daarvoor een internetverbinding nodig.

Voor gevorderde gebruikers die onafhankelijk van onze servers willen zijn, is er de [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): in de lokale modus communiceren de units rechtstreeks met uw thuisserver, volledig zonder cloud. In Home Assistant verschijnen de units dan via MQTT, met dezelfde entiteiten als met de add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Meer

- Dit is de korte handleiding. Alle instellingen, waarden en de volledige probleemoplossing staan in de [Engelse handleiding](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Plattegrond met luchtstroom:** de gratis [Ambientika-webapp](https://app.ambientika.it) toont de units op uw eigen plattegrond en de lucht die ertussen stroomt. U meldt zich aan met hetzelfde Ambientika-account.
- Ondersteuning: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; is een geregistreerd handelsmerk van S&uuml;dwind / Ambientika. Patent aangevraagd.*
