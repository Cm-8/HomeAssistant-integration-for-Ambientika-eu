🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · **SV** · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika för Home Assistant

Officiell Home Assistant-integration för **Ambientikas** decentrala ventilationsaggregat med värmeåtervinning (till exempel SMART och OFFICE). Utvecklad och underhållen av **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrolen, tillverkaren av Ambientika.

## Det här visas i Home Assistant

- **Klimatentitet** per aggregat: driftläge, fläktsteg och fukttröskel i ett kort, med temperatur och luftfuktighet
- **Val:** driftläge, fläktsteg, fukttröskel, skymningssensor
- **Sensorer:** temperatur och luftfuktighet (även som medelvärde över 30 minuter), luftkvalitet, filterstatus
- **Knapp:** filteråterställning efter filterbyte
- **NeuraCell-X®:** radonskydd och daggpunktsstyrning; källorna är Home Assistant-entiteter som du väljer

**Kopplade aggregat:** en Slave arbetar tillsammans med zonens Master. Ställ in driftläget på Mastern.

## Förutsättningar

- Aggregaten är **konfigurerade i Ambientika-appen** och fungerar där.

## Installation

1. Öppna **HACS** och sök efter **Ambientika for Home Assistant** (Home Assistant 2026.11 och senare: **Inställningar → Marketplace**). Eller använd den här knappen:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installera integrationen och starta om Home Assistant.
3. Sök efter **Ambientika** under **Inställningar → Enheter och tjänster → Lägg till integration** och logga in med e-postadress och lösenord för Ambientika-appen. Alla aggregat i kontot läggs till automatiskt.

## Med eller utan moln

Integrationen läser och styr aggregaten via Ambientikas moln, med samma konto som Ambientika-appen. Home Assistant behöver en internetanslutning för det.

För avancerade användare som vill vara oberoende av våra servrar finns [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): i lokalt läge kommunicerar aggregaten direkt med din hemserver, helt utan moln. I Home Assistant visas aggregaten då via MQTT, med samma entiteter som med tillägget Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mer

- Det här är den korta guiden. Alla inställningar, värden och den fullständiga felsökningen finns i den [engelska guiden](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Planritning med luftflöde:** den kostnadsfria [Ambientika-webbappen](https://app.ambientika.it) visar aggregaten på din egen planritning och luften som rör sig mellan dem. Du loggar in med samma Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; är ett registrerat varumärke som tillhör S&uuml;dwind / Ambientika. Patentsökt.*
