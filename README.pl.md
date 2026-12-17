🌐 [EN](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.nl.md) · **PL** · [PT](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.sl.md)

# Ambientika dla Home Assistant

Oficjalna integracja Home Assistant dla zdecentralizowanych urządzeń wentylacyjnych z odzyskiem ciepła **Ambientika** (na przykład SMART i OFFICE). Opracowane i utrzymywane przez **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Południowy Tyrol, producenta Ambientika.

## Co pojawia się w Home Assistant

- **Encja klimatu** dla każdego urządzenia: tryb pracy, bieg wentylatora i próg wilgotności na jednej karcie, z temperaturą i wilgotnością
- **Pola wyboru:** tryb pracy, bieg wentylatora, próg wilgotności, czujnik zmierzchu
- **Czujniki:** temperatura i wilgotność (także uśrednione z 30 minut), jakość powietrza, stan filtrów
- **Przycisk:** reset filtra po wymianie filtrów
- **NeuraCell-X®:** ochrona przed radonem i sterowanie punktem rosy; źródłami są wybrane przez Ciebie encje Home Assistant

**Urządzenia sprzężone:** Slave pracuje z Masterem swojej strefy. Tryb pracy ustawia się na Masterze.

## Wymagania

- Urządzenia są **skonfigurowane w aplikacji Ambientika** i tam działają.

## Instalacja

1. Otwórz **HACS** i wyszukaj **Ambientika for Home Assistant** (Home Assistant 2026.11 i nowsze: **Ustawienia → Marketplace**). Albo użyj tego przycisku:

   [![HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ambientika-eu&repository=HomeAssistant-integration-for-Ambientika&category=integration)

2. Zainstaluj integrację i uruchom ponownie Home Assistant.
3. W **Ustawienia → Urządzenia i usługi → Dodaj integrację** wyszukaj **Ambientika** i zaloguj się adresem e-mail i hasłem aplikacji Ambientika. Wszystkie urządzenia konta zostaną dodane automatycznie.

## Z chmurą lub bez

Integracja odczytuje urządzenia i steruje nimi przez chmurę Ambientika, z tym samym kontem co aplikacja Ambientika. Home Assistant potrzebuje do tego połączenia z internetem.

Dla zaawansowanych użytkowników, którzy chcą być niezależni od naszych serwerów, jest [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): w trybie lokalnym urządzenia komunikują się bezpośrednio z Twoim serwerem domowym, całkowicie bez chmury. W Home Assistant urządzenia pojawiają się wtedy przez MQTT, z tymi samymi encjami co z dodatkiem Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Więcej

- To jest skrócona instrukcja. Wszystkie ustawienia, wartości i pełne rozwiązywanie problemów znajdują się w [instrukcji po angielsku](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika/blob/main/README.md).
- **Rzut mieszkania z przepływem powietrza:** bezpłatna [aplikacja internetowa Ambientika](https://app.ambientika.it) pokazuje urządzenia na Twoim własnym rzucie i powietrze przepływające między nimi. Logowanie odbywa się tym samym kontem Ambientika.
- Wsparcie: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; jest zastrzeżonym znakiem towarowym S&uuml;dwind / Ambientika. Zgłoszono do opatentowania.*
