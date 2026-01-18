# Anwesenheits-/Abwesenheitsverwaltung

- [Anwesenheits-/Abwesenheitsverwaltung](#anwesenheits-abwesenheitsverwaltung)
  - [Anwesenheit (oder Abwesenheit) konfigurieren](#anwesenheit-oder-abwesenheit-konfigurieren)
  - [Allgemeine Abwesenheitstemperatur](#allgemeine-abwesenheitstemperatur)
  - [Temperaturpriorität](#temperaturpriorität)

## Anwesenheit (oder Abwesenheit) konfigurieren

Wenn diese Funktion ausgewählt ist, können Sie die voreingestellten Temperaturen des Thermostats dynamisch anpassen, wenn eine Anwesenheit (oder Abwesenheit) festgestellt wird. Dazu müssen Sie die Temperatur konfigurieren, die für jede Voreinstellung verwendet werden soll, wenn die Anwesenheit aufgehoben ist. Wenn der Anwesenheitssensor abschaltet, werden diese Temperaturen angewendet. Wenn er sich wieder einschaltet, wird die für die Voreinstellung konfigurierte "normale" Temperatur verwendet. Siehe [Anwesenheitsverwaltung](feature-presets.md).

Um die Präsenz zu konfigurieren, füllen Sie dieses Formular aus:

![image](images/config-presence.png)

Dazu müssen Sie lediglich einen **Anwesenheitssensor** konfigurieren, dessen Zustand `ein` oder `zu Hause` sein muss, wenn jemand anwesend ist, oder andernfalls `aus` oder `nicht zu Hause`.

Die Temperaturen werden in den Entities des Gerätes konfiguriert, das Ihrem _VTherm_ entspricht (Einstellungen/Integration/Versatile Thermostat/das VTherm).

## Allgemeine Abwesenheitstemperatur

Zusätzlich zu voreinstellungsspezifischen Abwesenheitstemperaturen (eco_away, comfort_away usw.) können Sie eine **allgemeine Abwesenheitstemperatur** (`away_temp`) konfigurieren, die als Fallback dient, wenn Abwesenheit erkannt wird, aber keine Voreinstellung aktiv ist (manueller Modus).

Dies ist besonders nützlich, wenn:
- Sie eine konsistente Temperatur während der Abwesenheit wünschen, unabhängig davon, welche Voreinstellung aktiv war
- Sie die manuelle Temperaturregelung verwenden, aber bei Abwesenheit trotzdem Energie sparen möchten
- Sie eine einfache "Abwesenheits"-Temperatur ohne Verwaltung mehrerer Voreinstellungs-Abwesenheitstemperaturen wünschen

**Konfiguration:**
- Der `away_temp`-Parameter kann während des Schritts zur Anwesenheitskonfiguration eingestellt werden
- Er ist optional - wenn er nicht konfiguriert ist, behält der Thermostat die aktuelle Temperatur bei Abwesenheit im manuellen Modus bei
- Der Wert kann nach der Einrichtung über eine Number-Entity angepasst werden: `number.<vtherm_name>_away_temp`

**Zentrale Konfiguration:**
- Bei Verwendung der zentralen Anwesenheitskonfiguration wird die `away_temp` zentral konfiguriert und von allen Thermostaten geerbt
- Einzelne Thermostate, die die zentrale Konfiguration verwenden, haben keine eigene `away_temp`-Number-Entity

## Temperaturpriorität

Wenn Abwesenheit erkannt wird, wendet der Thermostat Temperaturen in der folgenden Prioritätsreihenfolge an:

1. **Voreinstellungsspezifische Abwesenheitstemperatur** (höchste Priorität): Wenn eine Voreinstellung aktiv ist (eco, comfort, boost), wird die entsprechende Voreinstellungs-Abwesenheitstemperatur verwendet (z.B. `eco_away_temp`, `comfort_away_temp`)
2. **Allgemeine Abwesenheitstemperatur**: Wenn keine Voreinstellung aktiv ist (manueller Modus) und `away_temp` konfiguriert ist, wird diese Temperatur verwendet
3. **Aktuelle Temperatur** (niedrigste Priorität): Wenn keine Voreinstellung aktiv ist und `away_temp` nicht konfiguriert ist, wird die aktuelle Zieltemperatur beibehalten

**Beispiele:**
- Thermostat im ECO-Preset + Abwesenheit erkannt → verwendet `eco_away_temp` (16°C)
- Thermostat im manuellen Modus (22°C) + Abwesenheit erkannt + `away_temp` konfiguriert (15°C) → verwendet `away_temp` (15°C)
- Thermostat im manuellen Modus (22°C) + Abwesenheit erkannt + `away_temp` nicht konfiguriert → behält aktuelle Temperatur bei (22°C)

Dieses Prioritätssystem stellt sicher, dass voreinstellungsspezifische Temperaturen immer Vorrang haben, während die allgemeine Abwesenheitstemperatur einen sinnvollen Standard für den manuellen Modus bietet.

ACHTUNG: Personengruppen funktionieren nicht als Anwesenheitssensor. Sie werden nicht als Anwesenheitssensor erkannt. Sie müssen eine Vorlage verwenden, wie sie hier beschrieben ist [Verwendung einer Personengruppe als Anwesenheitssensor](troubleshooting.md#using-a-people-group-as-a-presence-sensor).

> ![Tip](images/tips.png) _*Hinweise*_
>
> 1. Die Temperaturänderung erfolgt sofort und wird auf dem Bedienfeld angezeigt. Die Berechnung berücksichtigt die neue Solltemperatur bei der nächsten Zyklusberechnung.
> 2. Sie können den direkten Person.xxxx-Sensor oder eine Home Assistant-Sensorgruppe verwenden. Der Anwesenheitssensor behandelt die Zustände `ein` oder `zu hause` als anwesend und `aus` oder `nicht zuhause` als abwesend.
> 3. Um Ihr Haus vorzuheizen, wenn alle abwesend sind, können Sie Ihrer Personengruppe eine `input_boolean` Entity hinzufügen. Wenn Sie diese `input_boolean` auf `Ein` setzen, wird der Anwesenheitssensor auf `Ein` gesetzt und die Voreinstellungen mit Anwesenheit werden verwendet. Sie können diesen `input_boolean` auch über eine Automation auf `Ein` setzen, z.B. wenn Sie eine Zone verlassen, um Ihr Haus vorzuheizen.
