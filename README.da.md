🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · **DA** · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika til Home Assistant

Officiel Home Assistant-integration til **Ambientikas** decentrale ventilationsenheder med varmegenvinding (for eksempel SMART og OFFICE). Udviklet og vedligeholdt af **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrol, producenten af Ambientika.

## Det vises i Home Assistant

- **Klimaentitet** pr. enhed: driftstilstand, ventilatortrin og fugttærskel i ét kort, med temperatur og luftfugtighed
- **Valgfelter:** driftstilstand, ventilatortrin, fugttærskel, skumringssensor
- **Sensorer:** temperatur og luftfugtighed (også som gennemsnit over 30 minutter), luftkvalitet, filterstatus
- **Knap:** filternulstilling efter filterskift
- **NeuraCell-X®:** radonbeskyttelse og dugpunktsstyring; kilderne er Home Assistant-entiteter, som du vælger

**Koblede enheder:** en Slave kører sammen med zonens Master. Indstil driftstilstanden på Masteren.

## Forudsætninger

- Enhederne er **sat op i Ambientika-appen** og virker der.

## Installation

1. Åbn **HACS**, og søg efter **Ambientika for Home Assistant** (Home Assistant 2026.11 og nyere: **Indstillinger → Marketplace**). Eller brug denne knap:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installer integrationen, og genstart Home Assistant.
3. Søg efter **Ambientika** under **Indstillinger → Enheder og tjenester → Tilføj integration**, og log ind med e-mailadresse og adgangskode til Ambientika-appen. Alle kontoens enheder tilføjes automatisk.

## Med eller uden cloud

Integrationen læser og styrer enhederne via Ambientika-clouden, med samme konto som Ambientika-appen. Home Assistant skal have en internetforbindelse til det.

Til avancerede brugere, der vil være uafhængige af vores servere, findes [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): i lokal tilstand kommunikerer enhederne direkte med din hjemmeserver, helt uden cloud. I Home Assistant vises enhederne så via MQTT, med de samme entiteter som med tilføjelsen Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mere

- Dette er den korte vejledning. Alle indstillinger, værdier og den fulde fejlfinding står i den [engelske vejledning](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Plantegning med luftstrøm:** den gratis [Ambientika-webapp](https://app.ambientika.it) viser enhederne på din egen plantegning og luften, der bevæger sig mellem dem. Du logger ind med den samme Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; er et registreret varemærke tilhørende S&uuml;dwind / Ambientika. Patentanmeldt.*
