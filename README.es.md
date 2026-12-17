🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · **ES** · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika para Home Assistant

Integración oficial para Home Assistant de los equipos de ventilación descentralizada con recuperación de calor **Ambientika** (por ejemplo SMART y OFFICE). Desarrollado y mantenido por **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol del Sur, el fabricante de Ambientika.

## Qué aparece en Home Assistant

- **Entidad de clima** por equipo: modo de funcionamiento, velocidad del ventilador y umbral de humedad en una sola tarjeta, con temperatura y humedad
- **Selecciones:** modo de funcionamiento, velocidad del ventilador, umbral de humedad, sensor crepuscular
- **Sensores:** temperatura y humedad (también como media de 30 minutos), calidad del aire, estado de los filtros
- **Botón:** reinicio del filtro después de cambiar los filtros
- **NeuraCell-X®:** protección contra el radón y control del punto de rocío; las fuentes son entidades de Home Assistant que usted elige

**Equipos acoplados:** un Slave funciona con el Master de su zona. Ajuste el modo de funcionamiento en el Master.

## Requisitos

- Los equipos están **configurados en la app Ambientika** y funcionan allí.

## Instalación

1. Abra **HACS** y busque **Ambientika for Home Assistant** (Home Assistant 2026.11 y posteriores: **Ajustes → Marketplace**). O use este botón:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Instálela y reinicie Home Assistant.
3. En **Ajustes → Dispositivos y servicios → Añadir integración** busque **Ambientika** e inicie sesión con el correo electrónico y la contraseña de la app Ambientika. Todos los equipos de la cuenta se añaden automáticamente.

## Con o sin nube

La integración lee y controla los equipos a través de la nube de Ambientika, con la misma cuenta que la app Ambientika. Home Assistant necesita para ello una conexión a Internet.

Para los usuarios avanzados que quieren ser independientes de nuestros servidores existe la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): en su modo local los equipos se comunican directamente con su servidor doméstico, completamente sin la nube. En Home Assistant los equipos aparecen entonces por MQTT, con las mismas entidades que con el complemento Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Más

- Esta es la guía breve. Todos los ajustes, los valores y la solución de problemas completa están en la [guía en inglés](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Plano con el flujo de aire:** la [aplicación web Ambientika](https://app.ambientika.it), gratuita, muestra los equipos en su propio plano y el aire que se mueve entre ellos. Se accede con la misma cuenta de Ambientika.
- Soporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; es una marca registrada de S&uuml;dwind / Ambientika. Patente en trámite.*
