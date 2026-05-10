# Home Assistant DAO Zendure NOM Controller

Home Assistant package voor het toevoegen van **Nul Op Meter (NoM)** functionaliteit aan [DAO (Day Ahead Optimizer)](https://github.com/corneel27/day-ahead/) voor AC-gekoppelde batterijsystemen zoals **Zendure SolarFlow**, die geen ingebouwde zero-export logica hebben.

> **Status: Fase 4 STABIEL** — PID controller verwijderd, bang-bang only, dagelijkse health check actief

## Het probleem

DAO werkt perfect voor strategische batterij-optimalisatie (wanneer laden/ontladen op basis van dagprijzen). Maar zodra DAO de batterij in "balance mode" zet voor nul op de meter, stopt DAO met het schrijven van setpoints. 

AC-gekoppelde batterijen zoals Zendure hebben **geen eigen zero-export logica**. Resultaat: import en export lopen ongecontroleerd.

## De oplossing

Dit pakket voegt een **bang-bang NoM controller** toe die:
- Elke 6 seconden de P1 meter uitleest
- Bij te veel import (>80W): na 10s wachttijd accu ontladen
- Bij te veel export (>200W): na 10s wachttijd accu laden
- Hysterese-timers voorkomen flapping bij kortdurende pieken (Quooker, etc.)
- SoC-aware power limits (langzaam laden bijna vol, etc.)
- EV-guard: pauzeert tijdens EV laden

### Architectuur

```
DAO (per kwartier) → input_number.dao_set_power_feedin (helper 1)
                            ↓ (pass-through als balance=off)
Bang-bang controller → input_number.dao_zendure_target_power (helper 2)
                            ↓ (elke 6s tijdens balance=on)
Gielz/Zendure integratie → input_number.zendure_manual_power
                            ↓
Zendure batterij
```

**KC27 dubbele-helper pattern**: DAO schrijft nooit direct naar de batterij. Er zit altijd een actuator tussen die kan worden overruled door de NoM controller.

## Implementatie Status

| Feature | Status | Details |
|---------|--------|---------|
| **Bang-bang NoM controller** | ✅ Actief | 6s update, 10s hysterese, 80/200W thresholds |
| **EV-guard** | ✅ Actief | Pauzeert batterij tijdens EV laden |
| **SoC-aware power limits** | ✅ Actief | PimNH-tabel: 3000W→60W afhankelijk van SoC |
| **PV curtailment sync** | ✅ Actief | Sync met SolarEdge bij negatieve prijzen |
| **KC27 dubbele-helper pattern** | ✅ Actief | Pass-through + overrule mogelijkheid |
| **Watchdog automations** | ✅ Actief | Herstart DAO bij freeze |
| **Daily health check** | ✅ Actief | Dagelijks 20:00 — detecteert stuck setpoint, SoC laag, mode fout |
| **15-min scheduler** | ✅ Actief | xx00, xx15, xx30, xx45 optimalisatie |
| **Cycle cost** | ✅ Geconfigureerd | 0.015 €/kWh (realistisch voor LFP) |
| **PID controller** | ❌ Verwijderd | Vervangen door bang-bang — simpeler en stabieler |
| **16000W safety clamp** | ⏳ Gepland | Ter bescherming van hoofdzekering |
| **Manual override** | ⏳ Toekomst | Voor testen en speciale situaties |

**Fase 4 STABIEL**: Alle kernfunctionaliteiten zijn actief en getest. Legacy PID controller volledig verwijderd — bang-bang is de enige NoM-controller. Dagelijkse health check detecteert stille storingen automatisch.

## Benodigdheden

- [Home Assistant](https://www.home-assistant.io/) (met Supervisor voor add-ons)
- [DAO Day Ahead Optimizer](https://github.com/corneel27/day-ahead/) add-on
- [Gielz Zendure integratie](https://github.com/gielz/home-assistant-zendure) of vergelijkbare Zendure integratie
- P1 meter (bijv. HomeWizard P1, Tibber Pulse, etc.)
- AC-gekoppeld batterijsysteem (Zendure SolarFlow, of vergelijkbaar)

## Installatie

### Stap 1: Packages directory inschakelen

In je `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### Stap 2: Dit package kopiëren

Kopieer `package_dao_zendure.yaml` naar `/config/packages/dao_zendure.yaml`

### Stap 3: Entities aanpassen

Pas in `package_dao_zendure.yaml` de volgende entities aan naar je eigen situatie:

| Zoek naar | Vervang door | Waar te vinden |
|-----------|--------------|----------------|
| `sensor.ev_charger_opladermodus` | Jouw EV laadpaal sensor (of verwijder EV-guard) | Je EV integratie |
| `sensor.homewizard_p1_power` | Jouw P1 meter power sensor | P1 meter integratie |
| `input_number.zendure_manual_power` | Jouw batterij manual power input | Gielz/Zendure integratie |
| `input_select.zendure_operation_mode` | Jouw batterij operation mode | Gielz/Zendure integratie |

### Stap 4: DAO configuratie aanpassen

Gebruik `DAO_options_TEMPLATE.json` als basis:

1. Kopieer naar `/config/DAO_options.json`
2. Vervang alle placeholders `<...>` met je eigen waarden
3. Belangrijk: pas de **solar strings** aan met je eigen panelen gegevens (tilt, azimuth, kWp)
4. Zorg dat `entity pv switch` wijst naar `input_boolean.dao_pv_solaredge_active`

### Stap 5: Herstarten

- Herlaad YAML configuratie (Developer Tools → YAML)
- Herstart DAO add-on
- Draai "ML modellen trainen" in DAO dashboard

### Stap 6: Testen

1. Zet DAO op "Aan"
2. Check dat `input_number.dao_set_power_feedin` waardes krijgt van DAO
3. Zet `input_boolean.dao_balance_switch` aan (simuleert balance mode)
4. Controleer dat de NoM controller reageert op P1 veranderingen
5. Check `input_number.dao_zendure_target_power` en `input_number.zendure_manual_power`

## Tunen

De belangrijkste parameters zitten in de helpers:

| Helper | Default | Wat doet het |
|--------|---------|--------------|
| `dao_nom_import_threshold` | 80W | Drempel voor ontladen (hoger = later reageren) |
| `dao_nom_export_threshold` | 200W | Drempel voor laden (hoger = later reageren) |
| `dao_nom_bias` | 7W | Kleine offset richting export (0 = precies nul) |
| `dao_nom_timer_seconds` | 10s | Hysterese tijd (hoger = minder flapping) |

### Tips:

- **Oscillatie** (heen en weer schakelen): Verhoog `dao_nom_timer_seconds` naar 15-20s
- **Te traag**: Verlaag `dao_nom_import_threshold` naar 50W
- **Niet precies genoeg**: Verlaag `dao_nom_bias` naar 0-3W
- **Quooker-effect**: Verhoog beide thresholds (Quooker is ~2200W, even wachten is OK)

## PV Curtailment (optioneel)

Als je SolarEdge (of vergelijkbaar) hebt dat zichzelf uitschakelt bij negatieve prijzen:

1. Zorg dat je ENTSO-e integratie hebt ("Dynamische prijzen")
2. `sensor.dao_pv_curtailment_active` checkt automatisch of all-in prijs < 0 is
3. `input_boolean.dao_pv_solaredge_active` wordt automatisch gesynchroniseerd
4. DAO ziet boolean = off → rekent met pv_forecast = 0

## Ondersteuning

- [DAO GitHub](https://github.com/corneel27/day-ahead/) - Officiële DAO repository
- [DAO Tweakers topic](https://gathering.tweakers.net/forum/list_messages/1787130) - Nederlandse community
- [Zendure HA topic](https://gathering.tweakers.net/forum/list_messages/...) - Zendure integratie discussie

## Credits

- Origineel ontwikkeld april–mei 2026 met hulp van [Windsurf Cascade](https://windsurf.ai/) AI assistant
- Fase 4 cleanup (10-5-2026): PID verwijderd, health check toegevoegd, architectuur vereenvoudigd
- Geïnspireerd door KC27 dubbele-helper pattern en pimNH bang-bang implementatie (Tweakers DAO topic)
- Dank aan Gielz voor de Zendure integratie en gast777 voor de proxy

## License

MIT License - Vrij te gebruiken en aan te passen voor eigen gebruik.

---

**Disclaimer**: Dit is een community project. Test altijd goed voordat je het in productie zet. De auteurs zijn niet verantwoordelijk voor eventuele schade of kosten.
