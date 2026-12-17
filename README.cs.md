🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · **CS** · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika pro Home Assistant

Oficiální integrace Home Assistant pro decentrální větrací jednotky s rekuperací tepla **Ambientika** (například SMART a OFFICE). Vyvíjí a spravuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Jižní Tyrolsko, výrobce Ambientika.

## Co se objeví v Home Assistant

- **Entita klimatu** pro každou jednotku: provozní režim, stupeň ventilátoru a práh vlhkosti na jedné kartě, s teplotou a vlhkostí
- **Výběry:** provozní režim, stupeň ventilátoru, práh vlhkosti, soumrakový senzor
- **Senzory:** teplota a vlhkost (také průměr za 30 minut), kvalita vzduchu, stav filtrů
- **Tlačítko:** reset filtru po výměně filtrů
- **NeuraCell-X®:** ochrana proti radonu a řízení podle rosného bodu; zdroji jsou entity Home Assistant, které si zvolíte

**Spřažené jednotky:** Slave běží s Masterem své zóny. Provozní režim nastavujte na Masteru.

## Předpoklady

- Jednotky jsou **nastavené v aplikaci Ambientika** a fungují v ní.

## Instalace

1. Otevřete **HACS** a vyhledejte **Ambientika for Home Assistant** (Home Assistant 2026.11 a novější: **Nastavení → Marketplace**). Nebo použijte toto tlačítko:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Nainstalujte integraci a restartujte Home Assistant.
3. V **Nastavení → Zařízení a služby → Přidat integraci** vyhledejte **Ambientika** a přihlaste se e-mailovou adresou a heslem aplikace Ambientika. Všechny jednotky účtu se přidají automaticky.

## S cloudem nebo bez něj

Integrace čte a ovládá jednotky přes cloud Ambientika, se stejným účtem jako aplikace Ambientika. Home Assistant k tomu potřebuje připojení k internetu.

Pro pokročilé uživatele, kteří chtějí být nezávislí na našich serverech, je tu [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): v lokálním režimu komunikují jednotky přímo s vaším domácím serverem, zcela bez cloudu. V Home Assistant se pak jednotky objeví přes MQTT, se stejnými entitami jako s doplňkem Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Další

- Toto je stručný návod. Všechna nastavení, hodnoty a úplné řešení potíží najdete v [anglickém návodu](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Půdorys s prouděním vzduchu:** bezplatná [webová aplikace Ambientika](https://app.ambientika.it) ukazuje jednotky na vašem vlastním půdorysu a vzduch, který mezi nimi proudí. Přihlašuje se stejným účtem Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrovaná ochranná známka společnosti S&uuml;dwind / Ambientika. Podána patentová přihláška.*
