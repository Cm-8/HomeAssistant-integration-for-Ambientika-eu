🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · **IT** · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika per Home Assistant

Integrazione ufficiale per Home Assistant delle unità di ventilazione decentralizzata con recupero di calore **Ambientika** (ad esempio SMART e OFFICE). Sviluppato e mantenuto da **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Alto Adige, il produttore di Ambientika.

## Cosa compare in Home Assistant

- **Entità clima** per ogni unità: modalità di funzionamento, velocità del ventilatore e soglia di umidità in un'unica scheda, con temperatura e umidità
- **Selezioni:** modalità di funzionamento, velocità del ventilatore, soglia di umidità, sensore crepuscolare
- **Sensori:** temperatura e umidità (anche come media su 30 minuti), qualità dell'aria, stato dei filtri
- **Pulsante:** reset filtro dopo la sostituzione dei filtri
- **NeuraCell-X®:** protezione dal radon e controllo del punto di rugiada; le sorgenti sono entità di Home Assistant scelte da voi

**Unità accoppiate:** uno Slave funziona con il Master della sua zona. Impostate la modalità di funzionamento sul Master.

## Requisiti

- Le unità sono **configurate nell'app Ambientika** e lì funzionano.

## Installazione

1. Aprite **HACS** e cercate **Ambientika for Home Assistant** (Home Assistant 2026.11 e successivi: **Impostazioni → Marketplace**). Oppure usate questo pulsante:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installate e riavviate Home Assistant.
3. In **Impostazioni → Dispositivi e servizi → Aggiungi integrazione** cercate **Ambientika** e accedete con indirizzo e-mail e password dell'app Ambientika. Tutte le unità dell'account vengono aggiunte automaticamente.

## Con o senza cloud

L'integrazione legge e comanda le unità tramite il cloud Ambientika, con lo stesso account dell'app Ambientika. Home Assistant ha bisogno per questo di una connessione a Internet.

Per gli utenti esperti che vogliono essere indipendenti dai nostri server c'è la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): nella sua modalità locale le unità comunicano direttamente con il vostro server di casa, completamente senza cloud. In Home Assistant le unità compaiono allora tramite MQTT, con le stesse entità del componente aggiuntivo Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Altro

- Questa è la guida breve. Tutte le impostazioni, i valori e la risoluzione dei problemi completa si trovano nella [guida in inglese](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Planimetria con il flusso d'aria:** la [web app Ambientika](https://app.ambientika.it), gratuita, mostra le unità sulla vostra planimetria e l'aria che si muove tra di esse. Si accede con lo stesso account Ambientika.
- Assistenza: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; è un marchio registrato di S&uuml;dwind / Ambientika. In attesa di brevetto.*
