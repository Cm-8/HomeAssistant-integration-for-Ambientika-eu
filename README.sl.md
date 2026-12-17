🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · **SL**

# Ambientika za Home Assistant

Uradna integracija za Home Assistant za decentralne prezračevalne naprave z rekuperacijo toplote **Ambientika** (na primer SMART in OFFICE). Razvija in vzdržuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Južna Tirolska, proizvajalec naprav Ambientika.

## Kaj se prikaže v Home Assistantu

- **Entiteta klime** za vsako napravo: način delovanja, stopnja ventilatorja in prag vlažnosti na eni kartici, s temperaturo in vlažnostjo zraka
- **Izbire:** način delovanja, stopnja ventilatorja, prag vlažnosti, senzor mraka
- **Senzorji:** temperatura in vlažnost zraka (tudi povprečje 30 minut), kakovost zraka, stanje filtrov
- **Gumb:** ponastavitev filtra po menjavi filtrov
- **NeuraCell-X®:** zaščita pred radonom in krmiljenje glede na rosišče; viri so entitete Home Assistanta, ki jih izberete

**Povezane naprave:** Slave deluje z napravo Master svojega območja. Način delovanja nastavite na napravi Master.

## Pogoji

- Naprave so **nastavljene v aplikaciji Ambientika** in tam delujejo.

## Namestitev

1. Odprite **HACS** in poiščite **Ambientika for Home Assistant** (Home Assistant 2026.11 in novejši: **Nastavitve → Marketplace**). Ali uporabite ta gumb:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Namestite integracijo in znova zaženite Home Assistant.
3. V **Nastavitve → Naprave in storitve → Dodaj integracijo** poiščite **Ambientika** in se prijavite z e-poštnim naslovom in geslom aplikacije Ambientika. Vse naprave računa se dodajo samodejno.

## Z oblakom ali brez njega

Integracija naprave bere in upravlja prek oblaka Ambientika, z istim računom kot aplikacija Ambientika. Home Assistant za to potrebuje internetno povezavo.

Za napredne uporabnike, ki želijo biti neodvisni od naših strežnikov, je na voljo [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): v lokalnem načinu naprave komunicirajo neposredno z vašim domačim strežnikom, povsem brez oblaka. V Home Assistantu se naprave nato prikažejo prek MQTT, z enakimi entitetami kot z dodatkom Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Več

- To so kratka navodila. Vse nastavitve, vrednosti in celotno odpravljanje težav so v [angleških navodilih](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Tloris s tokom zraka:** brezplačna [spletna aplikacija Ambientika](https://app.ambientika.it) prikazuje naprave na vašem tlorisu in zrak, ki se giblje med njimi. Prijavite se z istim računom Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrirana blagovna znamka podjetja S&uuml;dwind / Ambientika. V postopku patentiranja.*
