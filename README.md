# Práctica IA (RA4 · b+c) — Big Data, análisis, rentabilidad y valoración IA

## 1) Caso y objetivo de negocio
- Empresa/sector (real o ficticia): PayPal / sector de pagos digitales
- Problema a resolver: Detección de transacciones fraudulentas en tiempo real sin bloquear pagos legítimos.
- Objetivo de negocio (rentabilidad): Reducir pérdidas por fraude, reducir el número de transacciones fraudulentas y minimizar falsos positivos para no perder clientes.

## 2) Big Data: recogida masiva de datos
Describe por qué es Big Data (volumen, velocidad, variedad).
- **Volumen:** Millones de eventos diarios.
- **Velocidad:** Procesamiento en milisegundos por transacción.
- **Variedad:** Series temporales, eventos estructurados, logs y texto.
- Fuente 1:
* Importe, hora, país, método de pago, dispositivo.
* Millones de transacciones diarias.
- Fuente 2:
* Frecuencia de compra, patrones de login, historial del usuario.
- Fuente 3:
* Listas negras internacionales.
* IP sospechosas.
* Información geográfica.
- Volumen/velocidad (estimación):
* Más de 10 millones de transacciones diarias.
* Miles de eventos procesados por segundo.
* Decisión automática en menos de 300 milisegundos por operación.
- Formatos (texto, eventos, series temporales, imágenes, etc.):
* Eventos estructurados (transacciones).
* Series temporales (historial de actividad).
* Logs técnicos.
* Texto (descripciones y metadatos).
* Datos geográficos (coordenadas/IP).


## 3) Tratamiento/análisis: pipeline de datos
Explica el flujo de forma ordenada:
- Ingesta (captura/eventos): Streaming en tiempo real de cada transacción.
- Limpieza/normalización: Normalización de moneda, fecha y eliminación de registros corruptos.
- Almacenamiento (data lake/warehouse): Data Lake para histórico completo y Data Warehouse para análisis estructurado.
- Preparación de variables (features):
  * Frecuencia de compras.
  * Distancia geográfica entre compras consecutivas.
  * Cambio inusual de dispositivo.
  * Score histórico de riesgo.
- Análisis/BI (opcional): Dashboards de fraude por país, hora y segmento.

## 4) IA aplicada: modelo y decisión
- Tipo de IA/técnica (clasificación, predicción, recomendación, anomalías, NLP...): Clasificación supervisada (Machine Learning) + detección de anomalías.
- Entrada del modelo (qué datos usa):Datos transaccionales + comportamiento histórico + datos externos.
- Salida del modelo (qué produce):Probabilidad de fraude (score entre 0 y 1).
- Decisión que habilita (qué hace la empresa con esa salida):
* Score alto → bloquear transacción.
* Score medio → solicitar verificación adicional.
* Score bajo → aprobar automáticamente.

## 5) Rentabilidad: KPIs antes/después (mínimo 3)
### KPI 1: Pérdidas por fraude
- Antes: 1,2%
- Después: 0,4%
- Mejora: Reducción del 66% en pérdidas directas.

### KPI 2: Falsos positivos
- Antes: 8%
- Después: 3%
- Mejora: Mayor satisfacción y retención de clientes.

### KPI 3: Coste operativo de revisión manual
- Antes: 100% base
- Después: -40%
- Mejora: Menos revisiones manuales → reducción de costes laborales.

- **Relación clara:**  
Big Data → análisis masivo → modelo IA → decisión automática → menos fraude y menos costes → mayor margen neto.

## 6) Diagrama del pipeline (ASCII o Mermaid)
[Transacciones en tiempo real]
↓
[Streaming / Ingesta]
↓
[Limpieza y normalización]
↓
[Data Lake + Data Warehouse]
↓
[Feature Engineering]
↓
[Modelo ML de fraude]
↓
[Score de riesgo]
↓
[Bloquear / Verificar / Aprobar]

## 7) Riesgos y mitigación
**Riesgo 1: Sesgo algorítmico**  
El modelo podría penalizar injustamente ciertos perfiles o países.

- **Mitigación:** Auditorías periódicas, métricas de equidad y supervisión humana en casos límite.

**Riesgo 2: Model Drift**  
Los patrones de fraude cambian con el tiempo.

- **Mitigación:** Reentrenamiento continuo, monitorización en tiempo real y validación A/B.

## 8) Valoración (criterio c): importancia presente y futura de la IA (10–15 líneas)
### Importancia actual (hoy):
La IA es clave en sectores digitales de alto volumen como fintech, comercio electrónico y banca. Permite procesar millones de eventos en tiempo real, reducir pérdidas económicas y automatizar decisiones complejas con alta precisión. Mejora la eficiencia operativa, disminuye costes y aumenta la seguridad en entornos digitales.

### Importancia futura (3–5 años):
En los próximos años veremos sistemas más autónomos, modelos adaptativos y mayor integración de IA generativa en procesos empresariales. La IA permitirá decisiones cada vez más predictivas y personalizadas, así como automatización avanzada en gestión de riesgos y ciberseguridad.

### Condiciones/limitaciones (datos, costes, regulación, ética, seguridad, empleo):
La calidad de los datos es fundamental para evitar errores y sesgos. Los costes de infraestructura pueden ser elevados. La regulación será más estricta para garantizar transparencia y protección de datos. Además, existen retos éticos y posibles impactos en el empleo operativo.

### Conclusión razonada:
La IA ya no es una ventaja opcional, sino una infraestructura estratégica imprescindible para competir en mercados digitales. Sin embargo, su implementación debe ser responsable, supervisada y alineada con objetivos de negocio claros para garantizar sostenibilidad y confianza.


## 9) Fuentes oficiales (mín. 2)
- Big Data/analítica: https://www.gartner.com/en/information-technology/glossary/big-data  
- IA/técnica/modelo: https://aiindex.stanford.edu/
