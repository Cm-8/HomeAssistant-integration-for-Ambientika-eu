🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · **PT** · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika para Home Assistant

Integração oficial para o Home Assistant das unidades de ventilação descentralizada com recuperação de calor **Ambientika** (por exemplo SMART e OFFICE). Desenvolvido e mantido pela **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol do Sul, o fabricante da Ambientika.

## O que aparece no Home Assistant

- **Entidade de clima** por unidade: modo de funcionamento, velocidade do ventilador e limiar de humidade num só cartão, com temperatura e humidade
- **Seleções:** modo de funcionamento, velocidade do ventilador, limiar de humidade, sensor crepuscular
- **Sensores:** temperatura e humidade (também em média de 30 minutos), qualidade do ar, estado dos filtros
- **Botão:** reposição do filtro depois da troca dos filtros
- **NeuraCell-X®:** proteção contra o radão e controlo do ponto de orvalho; as fontes são entidades do Home Assistant escolhidas por si

**Unidades acopladas:** um Slave funciona com o Master da sua zona. Defina o modo de funcionamento no Master.

## Requisitos

- As unidades estão **configuradas na app Ambientika** e funcionam nela.

## Instalação

1. Abra o **HACS** e procure **Ambientika for Home Assistant** (Home Assistant 2026.11 e posteriores: **Definições → Marketplace**). Ou use este botão:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Instale-a e reinicie o Home Assistant.
3. Em **Definições → Dispositivos e serviços → Adicionar integração** procure **Ambientika** e inicie sessão com o endereço de e-mail e a palavra-passe da app Ambientika. Todas as unidades da conta são adicionadas automaticamente.

## Com ou sem cloud

A integração lê e controla as unidades através da cloud Ambientika, com a mesma conta da app Ambientika. O Home Assistant precisa para isso de uma ligação à Internet.

Para os utilizadores avançados que querem ser independentes dos nossos servidores existe a [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): no seu modo local as unidades comunicam diretamente com o seu servidor doméstico, totalmente sem cloud. No Home Assistant as unidades aparecem então por MQTT, com as mesmas entidades do add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mais

- Este é o guia resumido. Todas as definições, os valores e a resolução de problemas completa estão no [guia em inglês](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Planta com o fluxo de ar:** a [aplicação web Ambientika](https://app.ambientika.it), gratuita, mostra as unidades na sua própria planta e o ar a circular entre elas. O acesso faz-se com a mesma conta Ambientika.
- Suporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; é uma marca registada da S&uuml;dwind / Ambientika. Patente pendente.*
