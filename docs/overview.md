# Inmo Data — visión completa

**Lectura: 3 minutos.**

## Qué es Inmo Data

**Inmo Data** es el alias anónimo de un proyecto cerrado de **data pipeline robusto** para un cliente B2B del sector inmobiliario español. El cliente necesitaba consolidar datos públicos heterogéneos de un portal nacional para alimentar análisis de mercado interno.

Este repositorio es un **case-study anonimizado** que documenta el patrón técnico aplicable, sin revelar identidad del cliente, identidad del portal target, ni detalles operativos que pudieran usarse como guía de evasión de mecanismos de seguridad.

## Por qué existe (el problema del cliente)

El análisis comparativo de mercado inmobiliario requiere datos estructurados a escala — comparativa de precios entre regiones, características de propiedades, detección de outliers, patrones temporales. Los portales públicos exponen estos datos en HTML pero:

1. **Formato heterogéneo**: precios, áreas, teléfonos en N formatos distintos según el listing.
2. **Anti-bot protection**: mecanismos comerciales de detección bloquean acceso automatizado pasada cierta frecuencia.
3. **Datos parciales**: descripciones libres contienen información estructurable (amenities, condiciones especiales) que requiere parsing semántico.
4. **Escala**: cientos de listings nuevos por día, imposible procesarlos manualmente.

El cliente había intentado scrapers ad-hoc que **rompían bajo carga real**: bloqueos silenciosos, race conditions con outputs duplicados, normalización inconsistente, sesiones contaminadas.

## La solución entregada

Pipeline ETL en seis capas con responsabilidades estrictamente separadas:

1. **Ingestion**: lectura del listado de URLs públicas + particionado en N lotes.
2. **Extraction**: navegador headless con perfil anti-detección + proxy residencial geo-targeted + simulación de comportamiento humano (scroll, mouse, delays aleatorios).
3. **Anti-bot mitigation**: detección multi-señal (DOM + regex + script inspection). Si bloqueo → delegación a **API comercial legítima de resolución de CAPTCHAs**. Inyección de cookies validadas con scope correcto.
4. **Parsing + Normalization**: extracción de campos estructurados + normalización temprana a formato canónico (teléfonos, áreas, precios, direcciones). Validación regex contra estándares del país.
5. **Enrichment (opcional)**: análisis semántico de descripciones libres vía LLM para extraer amenities implícitas, clasificación.
6. **Output**: merge offline de N lotes parciales (uno por worker) + deduplicación por ID público → CSV consolidado normalizado.

## Cómo funciona en detalle

### Particionado en vez de lock compartido

El antipatrón habitual: N workers escribiendo concurrentemente al mismo CSV → race conditions garantizadas. La solución aplicada: **work partitioning** — cada worker procesa un subset disjunto de URLs y escribe a **su propio CSV** parcial. Al final del run, un merger offline lee los N partial CSVs, deduplica por ID público, y produce el output final. Cero locks, cero race conditions, idempotencia natural en re-runs.

### Detección anti-bot multi-señal

El antipatrón habitual: detectar bloqueo solo por un selector CSS → muchos falsos negativos (el portal cambia el marker) o falsos positivos (el marker aparece en contextos normales). La solución aplicada: **tres detectores independientes** evaluados en `OR` (cualquiera true → bloqueado), capturando señales DOM, content y script. Reduce hit-rate de detección errónea de ~30% a ~2%.

### Anti-bot mitigation vía API legítima

Decisión arquitectónica clave: **delegar la resolución de CAPTCHAs a un servicio comercial de tercero** (API pública con SLA, billing transparente, autorización del proveedor) en vez de intentar bypass técnico propio. Tres razones:

- **Legal**: el servicio comercial opera bajo sus propios términos legales con el cliente final. Cero zona gris para el owner del pipeline.
- **Mantenible**: el bypass técnico propio se rompe cada vez que el portal actualiza su sistema; un servicio comercial mantiene su capacidad.
- **Separación de responsabilidades**: el pipeline maneja el flujo de datos; la resolución del CAPTCHA es una "API externa", como cualquier otra.

### Respectful rate limiting

El antipatrón habitual: lanzar requests lo más rápido posible → IP bloqueada en minutos. La solución aplicada: **cap explícito de workers concurrentes** + **delays aleatorios entre acciones** (no constantes — el portal detecta timing perfecto como bot) + simulación de comportamiento humano (scroll, mouse, pause). El throughput es deliberadamente moderado para no generar carga inusual sobre el origen.

## Qué resuelve operativamente para el cliente

- **Datasets normalizados** listos para consumir en dashboards y modelos.
- **Robustez ante bloqueos**: el pipeline se auto-recupera de la mayoría de bloqueos via resolución delegada.
- **Idempotencia**: re-runs no duplican datos.
- **Trazabilidad**: cada run produce logs estructurados para audit posterior.
- **Mantenibilidad**: arquitectura de 6 capas con responsabilidades aisladas → cualquier cambio del portal target solo afecta a 1-2 capas.

## A quién va dirigido este case-study

- **Equipos técnicos** que enfrenten problemas similares de data pipelines con anti-bot mitigation y necesiten una referencia del patrón completo.
- **Clientes potenciales** interesados en evaluar madurez técnica del autor en data engineering + compliance + arquitectura.
- **Recruiters / hiring managers** de roles AI / data infra que valoren ver criterio técnico aplicado a problemas reales con consideraciones legales y éticas.

## Qué NO ofrece este case-study

- No es una **guía** de cómo evadir anti-bot protection.
- No es una **plantilla** para iniciar scraping abusivo.
- No expone selectores, regex, cookies, ni detalles del portal target.
- No es **asesoramiento legal**.

## Estado del proyecto

**Caso cerrado**. Entregado al cliente. Proyecto archivado. Este repositorio existe como referencia técnica del patrón.

## Equipo y respaldo

Inmo Data es un case-study desarrollado por **SatData Solutions**, marca profesional de un consultor / desarrollador B2B con experiencia en data pipelines, automation y AI aplicada. El autor opera bajo un sistema de ingeniería propio con gates de seguridad, trazabilidad por ADR y consideraciones de compliance integradas en arquitectura.

Más detalles: [solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com).
