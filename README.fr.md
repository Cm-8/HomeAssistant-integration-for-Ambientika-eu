🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · **FR** · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika pour Home Assistant

Intégration officielle pour Home Assistant des unités de ventilation décentralisée avec récupération de chaleur **Ambientika** (par exemple SMART et OFFICE). Développé et maintenu par **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tyrol du Sud, le fabricant d'Ambientika.

## Ce qui apparaît dans Home Assistant

- **Entité climat** par unité : mode de fonctionnement, vitesse du ventilateur et seuil d'humidité dans une seule carte, avec la température et l'humidité
- **Sélections :** mode de fonctionnement, vitesse du ventilateur, seuil d'humidité, capteur crépusculaire
- **Capteurs :** température et humidité (aussi en moyenne sur 30 minutes), qualité de l'air, état des filtres
- **Bouton :** réinitialisation du filtre après le remplacement des filtres
- **NeuraCell-X® :** protection radon et gestion du point de rosée ; les sources sont des entités Home Assistant que vous choisissez

**Unités couplées :** un Slave fonctionne avec le Master de sa zone. Réglez le mode de fonctionnement sur le Master.

## Prérequis

- Les unités sont **configurées dans l'application Ambientika** et y fonctionnent.

## Installation

1. Ouvrez **HACS** et recherchez **Ambientika for Home Assistant** (Home Assistant 2026.11 et versions ultérieures : **Paramètres → Marketplace**). Ou utilisez ce bouton :

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Installez-la et redémarrez Home Assistant.
3. Dans **Paramètres → Appareils et services → Ajouter une intégration**, recherchez **Ambientika** et connectez-vous avec l'adresse e-mail et le mot de passe de l'application Ambientika. Toutes les unités du compte sont ajoutées automatiquement.

## Avec ou sans cloud

L'intégration lit et commande les unités via le cloud Ambientika, avec le même compte que l'application Ambientika. Home Assistant a besoin pour cela d'une connexion Internet.

Pour les utilisateurs avancés qui veulent être indépendants de nos serveurs, il y a l'[Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) : dans son mode local, les unités communiquent directement avec votre serveur domestique, entièrement sans cloud. Dans Home Assistant, les unités apparaissent alors via MQTT, avec les mêmes entités qu'avec le module complémentaire Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## En savoir plus

- Ceci est le guide abrégé. Tous les réglages, toutes les valeurs et le dépannage complet se trouvent dans le [guide en anglais](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Plan avec le flux d'air :** l'[application web Ambientika](https://app.ambientika.it), gratuite, montre les unités sur votre propre plan et l'air qui circule entre elles. On s'y connecte avec le même compte Ambientika.
- Assistance : info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; est une marque déposée de S&uuml;dwind / Ambientika. Brevet en instance.*
