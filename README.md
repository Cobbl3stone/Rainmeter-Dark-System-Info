# Rainmeter-Dark-System-Info

This project is a modified version of "Dark" System Info by NiketanG.  
All credits to NiketanG: https://visualskins.com/skin/dark

---

## 🇬🇧 English

### Changes from the original

#### Data Sources

| Metric    | Original                       | Modified                                              |
|-----------|--------------------------------|-------------------------------------------------------|
| CPU Usage | Plugin RunCommand + PowerShell | `Measure=CPU` (Rainmeter native)                      |
| CPU Temp  | Not included                   | Plugin CoreTemp (`CoreTempType=MaxTemperature`)       |
| GPU Usage | Plugin RunCommand + PowerShell | Plugin MSIAfterburner (`DataSource=GPU usage`)        |
| GPU Temp  | Not included                   | Plugin MSIAfterburner (`DataSource=GPU temperature`)  |
| RAM Usage | No changes                     | No changes                                            |

#### Element Order

| Original        | Modified        |
|-----------------|-----------------|
| CPU → RAM → GPU | CPU → GPU → RAM |

#### Size

- Scaled **10% larger** while maintaining proportions
- Background: 425×150 → **468×165**
- Circles: 100×100 → **110×110**
- Spacing between circles: 125 → **138**

#### Text Layout Inside Circles

| Original              | Modified                          |
|-----------------------|-----------------------------------|
| Percentage → Name     | Name → Percentage → Temperature   |

- Text centered horizontally and vertically inside each circle
- RAM only shows Name and Percentage (no temperature)

#### Fonts

| Element     | Original       | Modified                           |
|-------------|----------------|------------------------------------|
| Percentage  | 18pt           | 20pt                               |
| Temperature | Did not exist  | 9pt (Segoe UI Light, opacity 150)  |
| Name        | 12pt           | 11pt                               |

#### Functionality

- **Update rate**: every 1 second (`Update=1000`)
- **Manual refresh**: middle mouse button click
- **High usage indicator**: circle turns red when CPU/GPU > 85% or RAM > 80%

#### Requirements

- **MSI Afterburner** running in the background (for GPU)
- **CoreTemp** running in the background (for CPU temperature)
- MSIAfterburner.dll plugin in `C:\Program Files\Rainmeter\Plugins\`

#### Notes

- CPU usage may vary ~2-3% compared to other tools (normal behavior)
- MSI Afterburner must have "Show in On-Screen Display" enabled for GPU metrics

---

## 🇪🇸 Español

### Cambios respecto al original

#### Fuentes de datos

| Métrica   | Original                       | Modificado                                            |
|-----------|--------------------------------|-------------------------------------------------------|
| CPU Usage | Plugin RunCommand + PowerShell | `Measure=CPU` (nativo de Rainmeter)                   |
| CPU Temp  | No incluida                    | Plugin CoreTemp (`CoreTempType=MaxTemperature`)       |
| GPU Usage | Plugin RunCommand + PowerShell | Plugin MSIAfterburner (`DataSource=GPU usage`)        |
| GPU Temp  | No incluida                    | Plugin MSIAfterburner (`DataSource=GPU temperature`)  |
| RAM Usage | Sin cambios                    | Sin cambios                                           |

#### Orden de los elementos

| Original        | Modificado      |
|-----------------|-----------------|
| CPU → RAM → GPU | CPU → GPU → RAM |

#### Tamaño

- Escalado un **10% más grande** manteniendo proporciones
- Fondo: 425×150 → **468×165**
- Círculos: 100×100 → **110×110**
- Separación entre círculos: 125 → **138**

#### Disposición del texto dentro de los círculos

| Original            | Modificado                        |
|---------------------|-----------------------------------|
| Porcentaje → Nombre | Nombre → Porcentaje → Temperatura |

- Textos centrados horizontal y verticalmente dentro de cada círculo
- RAM solo muestra Nombre y Porcentaje (sin temperatura)

#### Fuentes

| Elemento    | Original   | Modificado                         |
|-------------|------------|------------------------------------|
| Porcentaje  | 18pt       | 20pt                               |
| Temperatura | No existía | 9pt (Segoe UI Light, opacidad 150) |
| Nombre      | 12pt       | 11pt                               |

#### Funcionalidad

- **Actualización**: cada 1 segundo (`Update=1000`)
- **Refresh manual**: click con botón medio del ratón
- **Indicador de uso alto**: círculo cambia a rojo cuando CPU/GPU > 85% o RAM > 80%

#### Requisitos

- **MSI Afterburner** corriendo en segundo plano (para GPU)
- **CoreTemp** corriendo en segundo plano (para temperatura de CPU)
- Plugin MSIAfterburner.dll en `C:\Program Files\Rainmeter\Plugins\`

#### Notas

- El uso de CPU puede variar ~2-3% respecto a otras herramientas (comportamiento normal)
- MSI Afterburner debe tener activado "Show in On-Screen Display" para las métricas de GPU
