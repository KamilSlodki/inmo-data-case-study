# Arquitectura — Inmo Data Pipeline

Pipeline ETL en seis capas con responsabilidades estrictamente separadas. Cada capa testable de forma independiente. Sin lock compartido en I/O.

## Visión por capas

```
Ingestion Tier       → URL list partitioning + worker dispatch
Extraction Tier      → headless browser + anti-detection + residential proxy
Detection Tier       → multi-signal anti-bot detection
Mitigation Tier      → third-party CAPTCHA resolution API client
Transformation Tier  → parsing + normalization + optional LLM enrichment
Output Tier          → partial CSV per worker → offline merge + dedup
```

---

## Ingestion Tier

**Master Controller**:
- Lee lista de URLs públicas desde CSV input.
- Particiona en N lotes disjuntos (uno por worker).
- Lanza N procesos paralelos (`multiprocessing.Process`).
- Cada worker recibe su lote vía argumento.
- No comparte estado con workers durante ejecución.

**Decisión clave**: **work partitioning** en vez de queue compartida. El cliente del case-study procesaba batches conocidos (no streaming), así que particionado estático es más simple y robusto que orquestación dinámica.

---

## Extraction Tier

**Browser headless con perfil anti-detección**:
- Chromium controlado vía Playwright (sync API por simplicidad de manejo de errores en este caso de uso).
- Cada worker tiene su propio `BrowserContext` aislado (no comparte cookies entre workers).
- Conectado vía CDP a navegador comercial con perfil anti-detección (servicio de tercero que provee fingerprinting humano: WebGL, canvas, audio context, plugins, fonts, timezone, language).

**Proxy residencial geo-targeted**:
- Servicio comercial de proxies residenciales con cobertura del país del portal target.
- Rotación de IP por worker (cada worker su sesión).
- Credenciales en `.env`, nunca en código.

**Simulación de comportamiento humano**:
- Scroll aleatorio (rango definido), no constante.
- Mouse moves en pasos pequeños hacia targets.
- `PageDown` ocasional.
- Sleeps aleatorios entre acciones (1-2 segundos, distribución no uniforme).
- 2-4 interacciones por sesión, no más (excesivas también son detectables).

---

## Detection Tier

**Multi-signal anti-bot detector**:

Tres detectores independientes evaluados en `OR`. Si cualquiera retorna `True`, el extractor considera la sesión bloqueada y delega a la capa de mitigación:

1. **DOM detector**: busca presencia de selectores conocidos asociados a interstitial / CAPTCHA. Set parametrizable.
2. **Content regex detector**: regex sobre texto visible / HTML buscando keywords del anti-bot system (en lenguaje genérico, no específico del proveedor).
3. **Script inspector**: enumera `<script src="...">` cargados en la página. Si matchea con dominios conocidos de anti-bot services → bloqueado.

Esto evita falsos negativos (un solo marker que cambia rompe la detección) y falsos positivos (un marker que aparece en contextos normales).

---

## Mitigation Tier

**CAPTCHA resolver client**:

- Cliente HTTP que se comunica con API comercial de resolución de CAPTCHAs.
- Submit del task → recibe `task_id`.
- Polling con timeout adaptativo:
  - Máximo N iteraciones × intervalo SLA → timeout máximo bounded.
  - Logs de estado por iteración.
  - Si timeout real → excepción que reencola el item para otro worker / sesión nueva.
- Cookies / tokens devueltos por la API se inyectan en el navegador headless con scope correcto (`domain` exacto, `path: /`, `secure: true`, `sameSite: Lax`).
- Tras inyección: `reload()` de la página y espera de respuesta del portal antes de continuar.

**Decisión arquitectónica**: la mitigación está **separada** del extractor. El extractor detecta el bloqueo y pasa a mitigation; mitigation no sabe nada del DOM. Permite testear cada capa independientemente.

---

## Transformation Tier

**Field parser**:
- Extracción de campos del DOM con selectores parametrizables.
- Maneja casos de campos opcionales (no fallar si falta un campo no crítico).
- Output: dict con campos raw (sin normalizar).

**Normalizer**:
- Funciones puras por tipo de campo:
  - `normalize_phone(raw)` → formato canónico `+{country_code}{digits}`.
  - `normalize_area(raw)` → unidad canónica (m²).
  - `normalize_price(raw)` → enteros en céntimos / moneda canónica.
  - `normalize_address(raw)` → estructura de subcampos (street, number, city, postal_code).
- Validación regex contra estándares del país.
- Aplicado **early** (en la salida del parser, no al final del pipeline).

**LLM enricher (opcional)**:
- Análisis semántico de descripciones libres vía API comercial de LLM.
- Extracción de amenities implícitas, clasificación de condiciones especiales, detección de palabras clave de mercado.
- Operación opcional con feature flag — se puede ejecutar pipeline sin enrichment para entregables que no lo requieren.
- Coste por API call factor de billing al cliente.

---

## Output Tier

**Partial CSV per worker**:
- Cada worker escribe a `results_worker_N.csv` durante su ejecución.
- Escritura incremental por fila (cada listing parseado se vuelca inmediatamente).
- Cero lock contention.

**Offline merger**:
- Tras terminar todos los workers, un proceso separado lee los N CSVs parciales.
- Deduplicación por ID público del listing.
- Validación de schema final.
- Write del CSV consolidado.

**Decisión arquitectónica**: separar partial outputs + merge final en vez de output compartido es más simple, más debuggable (puedes inspeccionar el output de cada worker individualmente) y más idempotente (re-run reproduce mismo output deterministamente).

---

## Decisiones de diseño clave

| Decisión | Razón | Alternativa descartada |
|---|---|---|
| Playwright (sync API) sobre Selenium | Más rápido, fingerprinting más resistente a detección | Selenium: detectable con feature flags conocidas; Puppeteer: solo Node, ecosystem Python preferido |
| `multiprocessing.Process` sobre threads / asyncio | Aislamiento total de contexto entre workers; cada uno su BrowserContext | `asyncio.gather`: comparte el mismo event loop; un worker bloqueado afecta a todos. `threading`: GIL limita CPU-bound tasks |
| Work partitioning estático sobre queue dinámica | Batches conocidos; partitioning más simple y robusto | Queue compartida: requiere broker (Redis / RabbitMQ) — overhead innecesario para este caso |
| Anti-bot mitigation vía API comercial | Legal, mantenible, separación de responsabilidades | Bypass técnico propio: zona gris legal, mantenimiento permanente |
| Normalización en parsing (early) | Errores no se propagan downstream | Normalización en consumer: errores se propagan 5 capas; cuesta 5× más debugging |
| CSV como output | Portable, fácil consumo cliente, sin dependencia DB | Parquet / DB: el cliente trabajaba con Excel + análisis ad-hoc, CSV era más alineado |
| Sync API Playwright sobre async | Manejo de errores más explícito en este caso de uso | Async API: requería más boilerplate de error handling sin ganancia clara de throughput (el throughput está limitado por rate limiting respetuoso) |
| LLM enrichment opcional | El cliente quería elegir qué entregables pagaban enrichment | LLM siempre: coste API innecesario para entregables que solo necesitan estructura básica |

---

## Stack técnico resumido

| Capa | Tecnología |
|------|------------|
| Lenguaje | Python 3.10+ |
| Browser automation | Playwright (sync + async) |
| Anti-detection | Browser comercial con perfil anti-detección (servicio terceros) |
| Proxy infra | Servicio comercial de proxies residenciales geo-targeted |
| Anti-bot mitigation | API comercial de resolución de CAPTCHAs |
| Data manipulation | Pandas + NumPy |
| HTTP client | `requests` |
| LLM enrichment | Commercial LLM API (opcional, feature flag) |
| Config | `python-dotenv` |
| Concurrency | `multiprocessing.Process` con work partitioning |
| Output format | CSV (UTF-8) |

---

## Trazabilidad y observabilidad

- Logs estructurados por worker (un log file por worker).
- Estado de cada listing trackeado: extraído / bloqueado / resuelto / fallido.
- Métricas por run: total processed, success rate, average resolution time, timeout rate, dedup rate.
- Output incluye `run_id` + timestamp para correlación posterior.

---

## Limitaciones conocidas (transparencia operacional)

- **Throughput moderado deliberadamente** para respetar rate limiting del portal.
- **Dependencia de API comercial de CAPTCHAs**: si el servicio cambia precios o disponibilidad, impacta el pipeline.
- **Selectores parametrizables**: si el portal cambia estructura significativamente, requiere actualización manual de los parametros (no auto-adapta).
- **LLM enrichment con coste**: cada listing enriquecido es una API call al LLM.
- **Sin streaming**: el pipeline asume batches conocidos; no procesa listings en tiempo real.
