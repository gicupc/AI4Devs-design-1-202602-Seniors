# Prompts utilizados para generar LTI-GFS.md

**Herramienta:** Claude (Anthropic) — claude.ai  
**Autor:** GFS  
**Fecha:** Marzo 2026

---

## Prompt 1 — Descripción, valor añadido y funciones principales

```
Actúa como product manager senior especializado en SaaS de RRHH.
Estoy diseñando un ATS (Applicant Tracking System) del futuro llamado LTI.
La propuesta de valor diferencial es: IA explicable para el cribado, colaboración en tiempo real entre reclutadores y managers, automatización de tareas repetitivas, y experiencia moderna para candidatos.

Por favor, genera:
1. Una descripción breve del software (3-4 párrafos)
2. Una tabla comparativa de ventajas competitivas vs. competidores clave (Workday, Greenhouse, Breezy HR)
3. Un listado de las 8 funciones principales con descripción de cada una
4. Un Lean Canvas completo en formato tabla ASCII

Usa un tono profesional pero directo. El output debe estar en español y ser apto para un documento de especificación técnica.
```

---

## Prompt 2 — Casos de uso

```
Siguiendo con el diseño del ATS LTI, necesito los 3 casos de uso principales del sistema.

Para cada caso de uso proporciona:
- Actor principal y actores secundarios
- Descripción en 2-3 líneas
- Flujo principal paso a paso (8-10 pasos)
- Diagrama en sintaxis PlantUML (con actores, casos de uso, y relaciones <<include>> y <<extend>> donde aplique)

Los 3 casos de uso deben ser:
1. Publicación de oferta con asistencia IA
2. Cribado automático y gestión del pipeline Kanban
3. Coordinación de entrevistas y evaluación colaborativa

Usa notación UML estándar en los diagramas PlantUML.
```

---

## Prompt 3 — Modelo de datos

```
Diseña el modelo de datos completo para el ATS LTI.

Requisitos:
- Cubre todas las entidades necesarias para las funcionalidades: gestión de vacantes, candidatos, pipeline de selección, entrevistas, evaluaciones colaborativas (scorecards), comentarios, notificaciones y multi-tenancy (empresas).
- Para cada entidad lista: nombre del campo, tipo de dato, restricciones (PK, FK, NOT NULL).
- Usa tipos de datos estándar SQL (UUID, VARCHAR, TEXT, INTEGER, DECIMAL, TIMESTAMP, BOOLEAN, ENUM, JSONB).
- Incluye al final un diagrama de relaciones en formato texto tipo crow's foot notation.

Formato de salida: bloques ASCII por entidad + diagrama de relaciones al final.
```

---

## Prompt 4 — Diseño del sistema a alto nivel

```
Diseña la arquitectura de alto nivel del ATS LTI como una aplicación SaaS multi-tenant.

Incluye:
1. Descripción de cada capa del sistema (frontend, API gateway, microservicios, event bus, almacenamiento, integraciones)
2. Justificación de las decisiones arquitectónicas clave
3. Una tabla con los microservicios y su responsabilidad
4. Un diagrama ASCII de alto nivel que muestre la arquitectura completa con flujos de datos

Tecnologías sugeridas: React (frontend), API Gateway, microservicios en Node.js o Python, Apache Kafka (event bus), PostgreSQL, Redis, S3, Elasticsearch.
```

---

## Prompt 5 — Diagrama C4

```
Genera un diagrama C4 completo (niveles 1, 2, 3 y 4) para el componente AI Service del ATS LTI.

El AI Service es responsable de:
- Parseo y extracción de texto de CVs
- Generación de embeddings semánticos
- Matching CV vs. Job Description
- Scoring explicable (0-100) con resumen en lenguaje natural
- Detección de sesgos en ofertas de empleo

Para cada nivel del C4:
- Nivel 1 (Contexto): muestra LTI, actores externos y el AI Service en su contexto
- Nivel 2 (Contenedores): muestra los contenedores internos del AI Service (API, Queue, Workers, DB, etc.)
- Nivel 3 (Componentes): desglosa los componentes dentro del Pipeline Orchestrator
- Nivel 4 (Código): detalla el Score & Explain Engine con entradas, proceso y salidas

Usa formato de diagrama ASCII para todos los niveles. Incluye las tecnologías concretas usadas.
```

---

