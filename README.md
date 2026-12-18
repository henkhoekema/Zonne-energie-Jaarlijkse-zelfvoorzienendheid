[Nederlands](README.md)

![Version](https://img.shields.io/badge/Version-1.0.0-red)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026%2B-blue.svg)](https://www.home-assistant.io/)

# ☀️ Zonne-energie – Jaarlijkse zelfvoorzienendheid

<p align="center">
  <img src="Zelfvoorzienend.png" width="500">
</p>

## Inleiding

Hiermee kun je bijhouden hoeveel dagen per jaar je zonne-installatie meer energie opwekt dan je opneemt van het elektriciteitsnet of verbruikt in je huishouden.
Wderom met de HomeWizard P1-meter. Het project gebruikt twee afzonderlijke meetmethoden. Hierdoor krijg je een beter beeld van de prestaties van je zonnepanelen en de verhouding tussen energieproductie en energieverbruik.

**De twee meetmethoden:**

1. **Zelfvoorzienend ten opzichte van het elektriciteitsnet:** het aantal dagen waarop de teruggeleverde energie groter is dan de afgenomen energie.
2. **Zelfvoorzienend ten opzichte van het huishoudelijk verbruik:** het aantal dagen waarop de zonne-energieproductie groter is dan het totale huishoudelijke energieverbruik.

Beide tellers worden jaarlijks bijgehouden en op 1 januari automatisch gereset.

## Hoe werkt het?

Home Assistant controleert iedere dag om 23:55 uur de geregistreerde energiegegevens.
Wanneer aan de betreffende voorwaarde wordt voldaan, wordt de bijbehorende jaarlijkse teller met één verhoogd.
De resultaten worden weergegeven op een Mushroom-dashboard. Naast het aantal dagen wordt ook het percentage van het verstreken kalenderjaar getoond.

### Meetmethode 1 – Elektriciteitsnet

De HomeWizard P1-meter registreert hoeveel elektriciteit er dagelijks wordt afgenomen en teruggeleverd.
Hiervoor worden de dagwaarden van beide tarieven bij elkaar opgeteld.

- Import = totale afname van het elektriciteitsnet.
- Export = totale teruglevering aan het elektriciteitsnet.

De berekening:

**Netto teruglevering = dagelijkse export − dagelijkse import**

De uitkomst van deze berekening kan positief, negatief of nul zijn.

**Hoe moet je de uitkomst interpreteren?**

- **Een positieve waarde (+):** je hebt meer elektriciteit aan het openbare elektriciteitsnet teruggeleverd dan je ervan hebt afgenomen.
- **Een negatieve waarde (−):** je hebt meer elektriciteit van het openbare elektriciteitsnet afgenomen dan je hebt teruggeleverd.
- **Een waarde van 0 kWh:** de hoeveelheid afgenomen en teruggeleverde elektriciteit is gelijk.

Alleen wanneer de uitkomst groter is dan 0 kWh, wordt de jaarlijkse teller verhoogd. Dit betekent dat je die dag meer elektriciteit hebt teruggeleverd dan afgenomen.

### Meetmethode 2 – Huishoudelijk energieverbruik

Bij deze methode wordt de dagelijkse zonne-energieproductie vergeleken met het totale huishoudelijke energieverbruik.

De gebruikte sensoren:

- `sensor.solax_yield_today`

Dit is mijn totaal sensor van de zonnepanelen
- `sensor.energie_verbruik_vandaag`

En dit is de berekening die komt uit de template

Wanneer de zonne-energieproductie groter is dan het huishoudelijke energieverbruik, wordt de tweede jaarlijkse teller verhoogd.
Dit is een vergelijking van dagtotalen. Het betekent niet automatisch dat alle opgewekte energie ook rechtstreeks in huis is verbruikt.

## Benodigde onderdelen

### Bestaande helpers

De volgende twee counters worden gebruikt:

| Helper | Functie |
|---|---|
| `counter.zelfvoorzienend_huidig_jaar` | Aantal dagen met netto teruglevering |
| `counter.zelfvoorzienend_verbruik_huidig_jaar` | Aantal dagen waarop productie groter is dan verbruik |

Deze helpers worden jaarlijks automatisch gereset.

## Utility Meters – Dagelijkse energiemeting

De P1-meter registreert cumulatieve energiestanden. Met Utility Meters worden deze omgezet naar dagelijkse meetwaarden.

Er worden vier dagelijkse Utility Meters aangemaakt:

```yaml
utility_meter:
  Dagelijkse import dal
    source: sensor.p1_meter_5c2faf065e82_total_power_import_t1
    cycle: daily

  Dagelijkse import normaal
    source: sensor.p1_meter_5c2faf065e82_total_power_import_t2
    cycle: daily

  Dagelijkse export dal
    source: sensor.p1_meter_5c2faf065e82_total_power_export_t1
    cycle: daily

  Dagelijkse export normaal
    source: sensor.p1_meter_5c2faf065e82_total_power_export_t2
    cycle: daily
```

## Templates – Energiegegevens combineren

Met templates worden de vier dagelijkse energiemetingen gecombineerd.

Er worden drie aanvullende sensoren gebruikt:

- `sensor.dagelijkse_netafname_totaal`
- `sensor.dagelijkse_teruglevering_totaal`
- `sensor.dagelijkse_netto_teruglevering`

De laatste sensor bepaalt het verschil tussen de dagelijkse teruglevering en de dagelijkse netafname.

Daarnaast worden twee percentages berekend:

- `sensor.zelfvoorzienend_percentage_net`
- `sensor.zelfvoorzienend_percentage_verbruik`

De percentages worden berekend aan de hand van het aantal geregistreerde dagen en het aantal verstreken dagen van het kalenderjaar.

Percentage = (aantal zelfvoorzienende dagen / aantal verstreken kalenderdagen) × 100

Hierdoor ontstaat een voortschrijdend percentage dat gedurende het jaar wordt bijgewerkt.

## Automatiseringen

Er zijn vier automatiseringen.

| Automatisering | Uitvoering |
|---|---|
| Zelfvoorzienend ten opzichte van het net | Dagelijks om 23:55 |
| Reset teller zelfvoorzienend net | 1 januari om 00:00 |
| Zelfvoorzienend ten opzichte van verbruik | Dagelijks om 23:55 |
| Reset teller zelfvoorzienend verbruik | 1 januari om 00:00 |

De dagelijkse controles vinden plaats <strong><ins>voordat</ins></strong> de Utility Meters om middernacht worden gereset.
Wanneer een voorwaarde niet wordt gehaald, blijft de teller ongewijzigd.

## Dashboard

De weergave bestaat uit twee onderdelen.

**Bovenste gedeelte – Zelfvoorzienend ten opzichte van het net**

Toont:
- Het aantal dagen met netto teruglevering.
- Het percentage van het verstreken jaar.
- De dagelijkse netto teruglevering in kWh.

**Onderste gedeelte – Zelfvoorzienend ten opzichte van het verbruik**

Toont:
- Het aantal dagen waarop de zonneproductie groter was dan het huishoudelijke verbruik.
- Het percentage van het verstreken jaar.
- De dagelijkse zonne-energieproductie in kWh.

Beide onderdelen tonen vanaf welk kalenderjaar de telling loopt.

## Jaarlijkse reset

Op 1 januari worden beide jaarlijkse tellers automatisch teruggezet naar nul.
De percentages beginnen daardoor opnieuw vanaf het begin van het nieuwe kalenderjaar.
De dagelijkse Utility Meters blijven hun eigen dagelijkse reset uitvoeren.

## Waar je op moet letten:

- De dagelijkse energiemetingen beginnen vanaf het moment waarop de Utility Meters worden aangemaakt.
- De eerste meetdag kan daardoor een onvolledige dag zijn.
- De P1-meter moet correct functioneren en de cumulatieve energiestanden beschikbaar stellen.
- De zonneproductie en het huishoudelijke verbruik moeten beide in kWh worden weergegeven.
- De sensor voor het huishoudelijke verbruik moet daadwerkelijk het volledige dagverbruik registreren.
- De percentages geven het aandeel dagen weer waarop aan de betreffende voorwaarde is voldaan. Het zijn geen percentages van de totale energiebehoefte die door zonnepanelen wordt gedekt.


### Voorbeeld: hoe moet je de percentages interpreteren?

Stel dat we op 1 juli de tussenstand bekijken. Er zijn dan 182 dagen verstreken.

Je Home Assistant-tellers geven het volgende aan:

| Onderdeel | Dagen | Percentage |
|---|---:|---:|
| Meer teruggeleverd dan afgenomen | 75 | 41,2% |
| Meer opgewekt dan huishoudelijk verbruik | 90 | 49,5% |

**Wat betekent dit?**

- In 41,2% van de verstreken dagen heb je meer elektriciteit teruggeleverd aan het net dan je ervan hebt afgenomen.
- In 49,5% van de verstreken dagen hebben je zonnepanelen meer energie opgewekt dan je huishouden die dag heeft verbruikt.

Deze percentages zeggen niets over hoeveel procent van je totale elektriciteitsverbruik door zonnepanelen wordt gedekt.

### Voorbeeld van het verschil

Stel dat je op een bepaalde dag 10 kWh verbruikt en 8 kWh opwekt. Dan is je zonneproductie gelijk aan 80% van je dagelijkse verbruik.
Toch telt deze dag niet mee in de tweede teller, omdat je minder hebt opgewekt dan je hebt verbruikt.
Andersom kan een dag met 12 kWh productie en 10 kWh verbruik wel meetellen als een zelfvoorzienende dag. Dat betekent echter niet dat je op die dag daadwerkelijk 100% onafhankelijk was van het elektriciteitsnet.
**Anders gezegd:** de percentages geven aan op hoeveel dagen je aan een bepaalde voorwaarde voldoet. Ze meten niet hoeveel energie je daadwerkelijk zelfvoorzienend hebt opgewekt of verbruikt.

## Entity-ID's aanpassen

De entity-ID's in dit project zijn voorbeelden uit mijn eigen Home Assistant-installatie.
Vervang deze door de overeenkomstige entity-ID's uit jouw eigen installatie.

Controleer daarbij alle YAML-bestanden, waaronder:

- Templates.
- Automatiseringen.
- Helpers.
- Dashboard.
- Notificatieservices.

Meer informatie over het aanpassen van entity-ID's vind je in mijn aparte handleiding:

[Entities – Entity-ID's aanpassen](https://github.com/henkhoekema/Entities).

## Licentie en gebruiksvoorwaarden

Deze automatisering mag vrij worden gebruikt en aangepast voor eigen gebruik.

Bij het publiceren, verspreiden of delen van deze automatisering, of van geheel of gedeeltelijk daarop gebaseerde aangepaste versies, is bronvermelding verplicht. Daarbij moet de oorspronkelijke auteur worden vermeld en moet, waar redelijkerwijs mogelijk, een verwijzing naar de oorspronkelijke repository worden opgenomen.

Het is niet toegestaan deze automatisering of afgeleide versies als volledig eigen oorspronkelijk werk te presenteren zonder de oorspronkelijke auteur te erkennen.

Deze automatisering wordt aangeboden zonder enige garantie. Gebruik en aanpassing geschieden op eigen risico.





