# Resumen Ejecutivo

Este análisis evaluó la eficiencia de conversión DC→AC y la salud operativa de una planta solar de 24 inversores, con el objetivo de identificar candidatos a mantenimiento predictivo y anomalías que puedan anticipar fallas (enfoque combinado: **A. Eficiencia de conversión** + **B. Detección de anomalías**), y se extendió con un **diagnóstico no supervisado formal** (clustering + detección sistemática de anomalías) y un **componente predictivo** (forecasting de eficiencia) para los inversores en declive.

**Conclusión principal:** la planta en conjunto opera de forma estable (eficiencia mediana 97.8%-98.3% durante todo el periodo 2017-2023, sin degradación sistémica), pero **3 inversores específicos requieren atención** (`inv_01`, `inv_08`, `inv_21`) —confirmados cuantitativamente por clustering jerárquico, no solo por inspección visual—, se detectaron **4 errores de telemetría puntuales** (2 ya conocidos + 2 nuevos, encontrados por una regla sistemática de anomalías) y **1 hueco estructural de sensor** que deben documentarse antes de usar estos datos en producción. El componente predictivo proyecta que, con la desaceleración ya observada en 2022-2023, ninguno de los 2 inversores en declive gradual cruzaría un umbral crítico de eficiencia (95%) en los próximos 3 años, aunque se recomienda mantener la inspección preventiva.

## Datos analizados (origen, dimensiones, periodo)

- **Origen:** `2107_electrical_data (1).csv`, ubicado en la raíz del proyecto (`C:\Documentos\cuatrimetre9\Mineria\EVA02`), ~438 MB.
- **Dimensiones:** 632,952 filas × 120 columnas.
- **Periodo:** 2017-11-01 00:00:00 a 2023-11-07 23:55:00, con muestreo cada 5 minutos (~6 años).
- **Estructura:** 1 columna de fecha (`measured_on`) + 24 inversores × 5 variables eléctricas cada uno (`dc_current`, `dc_voltage`, `ac_current`, `ac_voltage`, `ac_power`).
- **Manejo de memoria:** dado el tamaño del archivo, la inspección inicial se hizo con `nrows` y lectura por `chunksize`, y la carga completa se optimizó con `dtype=float32` (~292 MB en memoria en vez de ~584 MB con `float64` por defecto).

## Calidad de datos y limpieza aplicada

| Hallazgo | Decisión aplicada | Justificación |
|---|---|---|
| `measured_on` como texto | Convertido a `datetime64` | Necesario para ordenar, graficar series de tiempo y detectar huecos |
| Nombres de columna con sufijo de ID y 1 typo (`inv_15_..._iinv_...`) | Normalizados a `snake_case` (`inv_XX_variable`), typo corregido | Legibilidad; verificado sin colisiones de nombres |
| 0 duplicados de timestamp en el archivo completo; 6 saltos de 1h05min | Documentado, sin corrección | Los 6 saltos coinciden exactamente con el cambio de horario de verano (DST) en EE.UU. (segundo domingo de marzo, 2018-2023) — artefacto esperado, no error |
| `inv_05` sin columna `dc_voltage` | Excluido de cálculos que dependan de `dc_voltage` | Hueco estructural de origen (ID de columna faltante en el archivo fuente), no un error de nombre; no se fabrica el dato |
| Bloque de 1,728 nulos (6 días) en `inv_04/05/06/07` | **No se imputa** | Corresponde exactamente a los últimos 6 días de todo el dataset (2023-11-02 a 2023-11-07); imputar fabricaría producción y distorsionaría tanto la eficiencia como la detección de anomalías |
| 2 filas con valores físicamente imposibles (`inv_04` 2022-06-07 12:35; `inv_07` 2019-06-20 10:45, con `dc_voltage ≈ 1.38×10¹²`) | Excluidas explícitamente del cálculo de eficiencia | Confirmado mediante inspección de contexto (filas rodeadas de ceros, valores fuera de todo rango físico) que son errores de telemetría puntuales, no eventos reales |

## Hallazgos principales (con métricas duras)

1. **La planta no muestra degradación sistémica.** Mediana global de eficiencia estable entre 0.978 y 0.983 durante 2017-2023 (2017: 0.9798 → 2023: 0.9817).
2. **23 de 24 inversores son evaluables** para el indicador de eficiencia (`inv_05` queda fuera por falta de `dc_voltage`). Rango de eficiencia mediana: **0.971 a 0.987** (97.1%-98.7%).
3. **`inv_01` y `inv_08` muestran declive gradual** — patrón de degradación real:
   - `inv_01`: 0.9834 (2017) → 0.9704 (2021), caída de **1.30 puntos porcentuales**, con leve estabilización en 2022-2023.
   - `inv_08`: 0.9793 (2017) → 0.9687 (2021), caída de **1.06 puntos porcentuales**.
4. **`inv_21` muestra una caída abrupta**, no gradual: de 0.9813 (2018) a 0.9714 (2019) en un solo año (**0.99 puntos**), con recuperación lenta hacia 2023 (0.9752) — más compatible con un evento puntual que con desgaste.
5. **`inv_17` (2020) e `inv_23` (2021)** muestran caídas aisladas de un solo año con recuperación al siguiente — posibles eventos temporales (mantenimiento, clima atípico).
6. **4 errores de telemetría puntuales confirmados** (2 encontrados por inspección manual + 2 encontrados por la regla sistemática del análisis no supervisado, ver más abajo), con evidencia física irrefutable en el caso de `inv_07` (voltaje DC de 1.38 billones de voltios).
7. **`inv_04`, `inv_05`, `inv_06` e `inv_07` dejan de reportar durante los últimos 6 días de todo el dataset** — posible desconexión, fin de monitoreo o mantenimiento coordinado, no explicado por los datos disponibles.

## Análisis no supervisado (clustering y detección sistemática de anomalías)

**Clustering jerárquico (Ward) sobre el perfil de eficiencia anual estandarizado por inversor:**

- Se estandarizó (z-score) el perfil de eficiencia anual de cada inversor a lo largo de sus propios años (2017-2023), para agrupar por **forma de la tendencia**, no por nivel absoluto de eficiencia.
- El corte en 3 grupos separa exactamente a `inv_01`, `inv_08` e `inv_21` en un mismo cluster, distinto del resto de la planta — **confirma cuantitativamente**, sin usar la clasificación manual como insumo, que estos 3 inversores se comportan distinto al resto. KMeans (mismo k) coincide al 100% con esta partición.
- A este nivel de agregación la técnica no distingue automáticamente el declive gradual (`inv_01`/`inv_08`) del evento abrupto (`inv_21`) dentro del cluster; esa distinción más fina se sigue apoyando en la inspección año a año ya documentada, y es la base para excluir a `inv_21` del componente predictivo.
- Hallazgo adicional no buscado: los 20 inversores restantes se subdividen en 2 grupos (9 y 11 inversores) que reflejan dos patrones anuales distintos no relacionados con falla (uno con pico relativo en 2019, otro con mejora sostenida hacia 2023) — variación ambiental o de ubicación en la planta, no degradación.

**Detección sistemática de anomalías (z-score robusto por MAD, sobre `dc_voltage` en las 632,952 filas):**

- Se formalizó el criterio usado manualmente en una regla reproducible, excluyendo el 0 estructural nocturno (que de otro modo distorsiona la referencia de "operación normal" y produce falsos positivos masivos — se probó y descartó un umbral que no excluía este 0).
- El método recupera automáticamente el error ya conocido (`inv_07`, 2019-06-20, ~1.38×10¹² V) y **encuentra 2 anomalías nuevas** no detectadas por inspección manual: `inv_02` (2019-11-04 08:45, 1750.76 V frente a ~700 V normal) e `inv_04` (2022-06-27 13:15, 1487.77 V frente a ~596 V normal, en una **fecha distinta** al glitch de `inv_04` ya conocido de 2022-06-07). En ambos casos nuevos el voltaje salta a ~2.4x el valor normal mientras la corriente y la potencia se mantienen en rango — inconsistente físicamente, consistente con un glitch de sensor/transmisión.

## Componente predictivo: forecasting de eficiencia

**Definición del problema:** forecasting de la eficiencia mensual futura (no clasificación) para los inversores del cluster de declive gradual (`inv_01`, `inv_08`). Se excluye `inv_21` de forma justificada: su patrón es un cambio de nivel abrupto con recuperación parcial, no una tendencia — ajustar un modelo de tendencia a un evento puntual violaría el supuesto del modelo. Un cambio de nivel requeriría técnicas de detección de puntos de cambio, fuera del alcance de este análisis.

**Modelos comparados** (serie mensual, 73 meses; división temporal 60/12 respetando el orden, sin mezclar):

| Inversor | Modelo | MAE | RMSE | MAPE |
|---|---|---|---|---|
| inv_01 | Lineal | 0.0067 | 0.0070 | 0.69% |
| inv_01 | **Polinomial (grado 2)** | **0.0034** | **0.0046** | **0.35%** |
| inv_08 | Lineal | 0.0056 | 0.0060 | 0.58% |
| inv_08 | **Polinomial (grado 2)** | **0.0025** | **0.0028** | **0.26%** |

El modelo polinomial gana en las 4 métricas para ambos inversores: el lineal sobreestima la caída porque asume que el declive de 2017-2021 continúa a la misma velocidad, sin capturar el aplanamiento de 2022-2023 ya documentado. Nota honesta: el R² es negativo en ambos casos porque la eficiencia real varió muy poco en los últimos 12 meses (ya en meseta) — el error absoluto (MAE/MAPE) es la métrica relevante aquí, no la varianza explicada en un periodo ya estabilizado.

**Interpretación y proyección:** con el modelo ganador, **ninguno de los 2 inversores cruzaría el umbral crítico de 95% de eficiencia en los próximos 36 meses**. Es consistente con la estabilización ya observada desde 2021-2022. Si la velocidad de caída original (1-1.3 puntos porcentuales cada 4 años) se hubiera mantenido sin aplanarse, habría motivo de alarma a 3 años; con la meseta actual el riesgo inmediato es bajo, pero se recomienda mantener la inspección preventiva y repetir la proyección cuando haya más meses de datos.

**Limitaciones declaradas:** la extrapolación asume que el patrón pasado continúa (no incorpora mantenimiento futuro ni variables externas como irradiancia/temperatura); 3 años de proyección es un horizonte largo relativo a los ~6 años de historia disponible, por lo que se reporta como estimación orientativa, no como fecha exacta de falla.

## Gráficos clave recomendados

1. **Ranking horizontal de eficiencia mediana por inversor** (2017-2023), con los 3 inversores de atención (`inv_01`, `inv_08`, `inv_21`) resaltados en color de alerta sobre el resto en gris neutro, y línea de referencia de la mediana de planta.
2. **Tendencia anual de eficiencia** para los 3 inversores de atención vs. la mediana de la planta — distingue visualmente el patrón de declive gradual (`inv_01`, `inv_08`) del patrón de caída abrupta (`inv_21`).
3. Complementarios (generados durante el EDA, útiles como respaldo): histograma/boxplot de `ac_power` mostrando el ciclo día/noche, y scatterplot `dc_power` vs `ac_power` con línea de referencia de 100% de eficiencia.

## Recomendaciones o insights accionables

- **Programar inspección preventiva de `inv_01` y `inv_08`**: el patrón de declive gradual y consistente en 4 años es la señal más clásica de desgaste de componentes (ej. capacitores, conexiones DC) — son los candidatos más sólidos a mantenimiento predictivo real.
- **Investigar qué ocurrió con `inv_21` en 2019**: la caída abrupta de casi 1 punto porcentual en un solo año sugiere un evento puntual (falla, ajuste, reemplazo parcial) que valdría la pena cruzar con bitácoras de mantenimiento si existen.
- **Revisar los años atípicos de `inv_17` (2020) e `inv_23` (2021)** contra registros de mantenimiento o condiciones climáticas de esos periodos.
- **Auditar por qué `inv_04/05/06/07` dejaron de reportar en los últimos 6 días del dataset** — determinar si fue una desconexión real, fin de contrato de monitoreo, o un problema de recolección de datos.
- **Revisar la instrumentación de `inv_05`** para agregar sensor de voltaje DC — actualmente no se puede monitorear su eficiencia con el mismo método que el resto de la planta.
- **Corregir en origen los 4 errores de telemetría** detectados (`inv_02`, `inv_04` ×2, `inv_07`) — son evidencia de que el sistema de captura puede producir lecturas físicamente imposibles; vale la pena revisar el pipeline de sensores/transmisión.
- **Investigar la causa común de los picos de voltaje DC** (`inv_02`, `inv_04`, `inv_07`): en los 3 casos la corriente/potencia se mantienen normales mientras el voltaje se dispara — perfil consistente con un mismo tipo de falla de sensor/transmisión, no eventos aislados sin relación.
- **Repetir la proyección de eficiencia de `inv_01`/`inv_08` cuando haya más meses de datos**, para confirmar si la meseta 2022-2023 se mantiene o si el declive se reanuda.

## Qué aprendiste en este análisis (3 viñetas técnicas)

- **Optimizar memoria no es opcional con archivos de cientos de MB**: usar `dtype=float32` en vez de `float64` por defecto, combinado con lectura por `chunksize` para las verificaciones iniciales, permitió trabajar con un archivo de 438 MB sin arriesgar la RAM, y cargarlo completo al final de forma consciente (~292 MB reales) solo cuando ya se sabía que era seguro.
- **No todo outlier estadístico es una anomalía de negocio**: distinguir entre un evento real y un error de captura requiere mirar el contexto (¿es sostenido o puntual?) y la plausibilidad física de las variables relacionadas — un valor de voltaje de 1.38 billones de voltios es prueba suficiente de un glitch, sin necesidad de modelos estadísticos complejos.
- **Un indicador construido (eficiencia = AC/DC) exige validar su escala antes de confiar en él**: comprobar empíricamente que dividir entre 1000 daba un ratio físicamente sensato (¬97%) evitó reportar una métrica sin sentido, y elegir un umbral mínimo de potencia (con un barrido de valores, no arbitrario) evitó que el ruido de baja luz distorsionara la conclusión.

## Próximos pasos recomendados

- Si existen datos de irradiancia solar o clima, cruzarlos con las caídas de `inv_17`, `inv_21` e `inv_23` para descartar causas ambientales antes de asumir falla de equipo.
- Si hay bitácoras de mantenimiento de la planta, cruzarlas con las fechas exactas encontradas (2019 para `inv_21`, 2020 para `inv_17`, 2021 para `inv_23`, y el bloque de nov-2023 en `inv_04/05/06/07`) para confirmar o descartar las hipótesis planteadas aquí.
- Extender la regla sistemática de anomalías (hoy centrada en `dc_voltage`) a `ac_power`/`ac_voltage`/corrientes, con un baseline consciente del ciclo día/noche (el z-score global sobre toda la serie no funciona ahí: se probó y produce miles de falsos positivos en las transiciones de amanecer/atardecer).
- Explorar una metodología de detección de cambio de nivel (changepoint detection) para `inv_21`, ya que el forecasting de tendencia no es apropiado para su patrón de caída abrupta.
- Repetir la proyección de `inv_01`/`inv_08` con más meses de datos para confirmar si la meseta se sostiene.
