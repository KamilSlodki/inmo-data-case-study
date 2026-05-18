# Protocolo de documentación

Este proyecto se desarrolló bajo el protocolo de documentación propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema. **La documentación es activo de primera clase, no afterthought.**

> Este case-study es **anonimizado**. Los nombres del cliente, del portal real y de los stacks comerciales se omiten. El protocolo descrito es el mismo aplicado al proyecto real entregado bajo acuerdo de confidencialidad.

---

## 5 capas documentales

### 1. arc42 — Marco de arquitectura del software

Marco estandarizado de 12 secciones (introducción + objetivos · restricciones · contexto · estrategia de solución · vista de bloques · vista de runtime · vista de despliegue · conceptos cross-cutting · decisiones arquitectónicas · requisitos de calidad · riesgos · glosario).

**En este repo (versión pública anonimizada):**
- [`docs/overview.md`](overview.md) — secciones 1–3 (introducción + restricciones + contexto del problema).
- [`docs/architecture.md`](architecture.md) — secciones 4–7 (vista de bloques + runtime + despliegue).
- Resto vive en el entregable original bajo NDA.

### 2. C4 — Modelo visual de arquitectura

Notación Simon Brown: Context · Container · Component · Code. Diagramas embebidos como **Mermaid** para render nativo en GitHub.

**En este repo:**
- [`assets/diagrams/c4-context.mmd`](../assets/diagrams/c4-context.mmd) — diagrama Context.
- [`assets/diagrams/c4-container.mmd`](../assets/diagrams/c4-container.mmd) — diagrama Container.

### 3. ADR — Architecture Decision Records

Cada decisión estructural del proyecto real se documentó como ADR versionada con plantilla fija:

```
Contexto      → qué problema / qué tensión
Decisión      → qué se eligió
Alternativas  → qué más se evaluó y por qué se descartó
Consecuencias → trade-offs aceptados (positivos y negativos)
Plan rollout  → cómo se materializa
Plan rollback → cómo se revierte si rompe algo
```

Las ADRs del entregable original permanecen bajo NDA. Este case-study reconstruye los **patrones de decisión** sin reproducir las ADRs literales.

### 4. Runbooks operativos

Procedimientos paso a paso para incidentes recurrentes (anti-bot escalation, polling fallido, work partitioning), mantenimiento programado y rollback. Entregados al cliente bajo NDA.

### 5. Postmortems formales

Cada incidente productivo cierra con postmortem versionado: cronología, causa raíz (5 whys), acción correctiva (que escala a ADR si aplica), métrica observable para prevenir recurrencia. Los aprendizajes transferibles (no específicos del cliente) alimentan el `engineering-playbook` cross-proyecto del autor.

---

## Disciplina cross-proyecto

- **Engineering-playbook propio** con 60+ archivos doctrinales evolucionados iterativamente desde incidentes reales (no copy-paste de buenas prácticas genéricas).
- **`verify-findings` adversarial**: cualquier auditoría / hallazgo pasa por un segundo agente independiente antes de cerrar; ratio de ruido objetivo < 15%.
- **Convenciones**: español, sin emojis en archivos de trabajo, tono operativo y directo, "lo que no aporta evidencia, fuera".

---

*Detalles operativos completos del playbook y del entregable original bajo acuerdo de confidencialidad.*
