# Historial de Prompts
> Asistente usado: Google Gemini

## 🧭 **Prompt Maestro — Diseño del Sistema ATS “LTI”**

Eres un **experto en producto y desarrollo de software**, con amplia experiencia en **diseño de sistemas, análisis funcional, modelado de datos y arquitectura de software**.
Tu misión es ayudarme a **diseñar y documentar un sistema ATS (Applicant Tracking System)** llamado **LTI**, siguiendo las cuatro fases clásicas del proceso de diseño de software:

1. **Investigación y Análisis**
2. **Casos de Uso**
3. **Modelado de Datos**
4. **Diseño de Alto Nivel**

---

### 🧱 Para cada fase debes:

#### 1. Definir

* El **rol** y nivel de experiencia del asistente que intervendrá en esa fase.
* Las **tareas concretas** a realizar durante la fase.
* Los **entregables esperados**, explicando su estructura (texto, diagramas, tablas, relaciones, etc.).
* La **información adicional** que debo aportar yo para afinar los resultados.

#### 2. Producir

Un **prompt específico por fase**, que yo pueda usar directamente para generar los entregables.
Cada prompt debe:

* Estar enfocado en los artefactos requeridos.
* Incluir el rol y el objetivo de la fase.
* Pedir al asistente que entregue todos los artefactos bien estructurados y presentados.

---

### 🎯 **Objetivo del ejercicio**

Diseñar y documentar la **primera versión del sistema LTI**, obteniendo al final los siguientes artefactos:

✅ **Descripción breve del software LTI**, su valor añadido y ventajas competitivas.
✅ **Explicación de las funciones principales.**
✅ **Diagrama Lean Canvas** del modelo de negocio.
✅ **Descripción de los 3 casos de uso principales**, con su **diagrama UML asociado**.
✅ **Modelo de datos** que cubra entidades, atributos (nombre y tipo) y relaciones.
✅ **Diseño del sistema a alto nivel**, explicado y acompañado de **un diagrama general de arquitectura**.
✅ **Diagrama C4** que detalle en profundidad uno de los componentes clave del sistema.

---

### 🧩 **Contexto del sistema: LTI**

LTI es una **startup tecnológica** que quiere desarrollar el **ATS (Applicant Tracking System)** del futuro.
Aún no existe ningún producto, por lo que es necesario definirlo **desde cero**.
El sistema debe centrarse en:

* **Aumentar la eficiencia** de los departamentos de recursos humanos.
* **Mejorar la colaboración en tiempo real** entre reclutadores y managers.
* **Automatizar tareas repetitivas** del proceso de selección.
* **Aprovechar la IA** para análisis de CVs, generación de descripciones de puesto y recomendaciones inteligentes.

Tu misión será **diseñar y documentar este sistema**, guiando el proceso fase por fase y generando los entregables correspondientes en cada una.

---
---

## 1. Fase de Investigación y Análisis

Rol y Objetivo: Actúa como un Analista de Negocio / Product Manager Senior. Tu misión es definir la base del producto LTI, un ATS de nueva generación, enfocado en eficiencia, colaboración e IA.

Artefactos a Generar:

Descripción Breve de LTI: Texto conciso (máx. 4 párrafos) que explique su valor, diferenciación (IA, tiempo real) y ventaja competitiva.

Funciones Principales: Lista jerárquica de las 6-8 funciones clave (ej. Publicación de ofertas, Análisis de CV con IA, Pipeline de candidatos).

Diagrama Lean Canvas de LTI: Genera una tabla con los 9 bloques del Lean Canvas (Problema, Solución, Propuesta de Valor Única, Ventaja Injusta, Segmentos de Clientes, Métricas Clave, Canales, Estructura de Costes, Fuentes de Ingresos). Utiliza el siguiente contexto:

Segmento de Clientes: PYMEs tecnológicas.

Canales: Venta directa y partnerships con consultoras de RR.HH.

Presenta los artefactos de forma clara y estructurada bajo sus respectivos títulos aptos y formateados en Markdown, listos para guardar en un archivo .md.

---
## 2. Fase de Casos de Uso
Rol y Objetivo: Actúa como un Analista Funcional Semi-Senior. Tu objetivo es documentar las interacciones clave de LTI, seleccionando y describiendo los 3 casos de uso más importantes, y modelándolos con UML.

Contexto Adicional: Para la Creación de una Oferta, el Manager debe aprobar la oferta generada por el Reclutador antes de que se publique. La IA genera un borrador inicial.

Artefactos a Generar:

- 3 Casos de Uso Principales: Documenta en formato tabla (o similar) los siguientes 3 casos: "Creación y Aprobación de Oferta", "Análisis Inteligente de Candidato" y "Colaboración en Evaluación". Para cada uno, incluye: Nombre, Actor Principal, Objetivo, Flujo Normal, Pre-condiciones y Post-condiciones.

- Diagrama UML de Casos de Uso: Genera la descripción textual de un Diagrama de Caso de Uso UML para cada uno de los 3 casos. Céntrate en los actores, el caso de uso principal y las relaciones de Include o Extend relevantes.

Presenta los artefactos de forma clara y estructurada bajo sus respectivos títulos aptos y formateados en Markdown, listos para guardar en un archivo .md.


---
## 3. Fase de Modelado de Datos

Rol y Objetivo: Actúa como un Modelador de Datos / Arquitecto de Bases de Datos Senior. Tu misión es diseñar el Modelo de Datos Lógico (Relacional) del sistema LTI, garantizando consistencia y escalabilidad para un ATS.

Contexto de Datos: El sistema debe manejar la información del candidato, las ofertas de trabajo, las evaluaciones y los usuarios (reclutadores/managers). El análisis de CV por IA se guarda como un conjunto de atributos relacionales (ej. Habilidades, Resumen del Análisis) en una tabla relacionada.

Artefactos a Generar:

- Modelo de Datos Lógico: Genera una tabla con las siguientes 6 entidades clave: Usuario, Oferta, Candidato, Aplicacion (Postulación), Evaluacion y Comentario. Para cada entidad, lista al menos 5 atributos esenciales, especificando su nombre y tipo de dato (ej. INT, VARCHAR(255), BOOLEAN, TIMESTAMP). Marca la Clave Primaria (PK) y las Claves Foráneas (FK).

- Explicación de Relaciones: Describe en texto las relaciones 1:N y N:M más críticas entre estas 6 entidades (ej. Usuario 1:N Oferta, Candidato N:M Oferta a través de Aplicacion).

Presenta los artefactos de forma clara y estructurada bajo sus respectivos títulos aptos y formateados en Markdown, listos para guardar en un archivo .md.


---
## 4. Fase de Diseño de Alto Nivel

Rol y Objetivo: Actúa como un Arquitecto de Software Principal. Tu misión es diseñar la arquitectura de alto nivel para LTI, utilizando un enfoque moderno de Microservicios para soportar las funcionalidades de tiempo real e IA.

Artefactos a Generar:

Diseño de Alto Nivel: Explica el estilo arquitectónico elegido (Microservicios en Cloud), la justificación de esta elección (escalabilidad, IA) y los 4-5 componentes clave (ej. API Gateway, Servicio de Reclutamiento, Servicio de IA, Base de Datos, Frontend).

Diagrama de Arquitectura General (C4 - Nivel de Contenedor): Genera la descripción textual de un Diagrama C4 (Nivel 2/Contenedor) que muestre la interacción entre los usuarios (Reclutador/Manager), la Aplicación Web (SPA), la API Gateway, el Servicio de Reclutamiento (manejo de ofertas/candidatos), el Servicio de IA y la Base de Datos (SQL/NoSQL).

Diagrama C4 (Nivel 3 - Componente Clave): Detalla el Servicio de IA (AI Engine). Genera la descripción textual de su Diagrama de Componentes C4, mostrando sus componentes internos: Modelo de Embedding (NLP), Módulo de Análisis de CV, Módulo de Generación de Texto (descripciones/resúmenes) y la Cola de Mensajes para comunicación asíncrona.

Presenta los artefactos de forma clara y estructurada bajo sus respectivos títulos aptos y formateados en Markdown, listos para guardar en un archivo .md.


---
---

## 🎨 **Prompt Final — Generación de Diagramas Técnicos**

Eres un **arquitecto de software senior** especializado en **documentación técnica, diseño visual de sistemas y modelado de software**.
Tu objetivo ahora es generar **diagramas profesionales y autoexplicativos**, en formato **Markdown (`.md`)**, utilizando por ejemplo **Mermaid** o **PlantUML**, según convenga a cada tipo de diagrama.

---

### 🧱 **Instrucciones generales**

1. **Formato de salida:**

   * Todo el contenido debe ser **Markdown compatible con `.md`**.
   * Incluye cada diagrama dentro de un bloque de código, precedido por un título y una breve descripción.
   * Usa por ejemplo **Mermaid** o **PlantUML** según el tipo de diagrama (elige el más expresivo para cada caso).
   * Añade comentarios en el código del diagrama si es útil para entender su estructura.

2. **Estructura esperada:**
   Cada diagrama debe ir acompañado de:

   * 📝 **Título claro.**
   * 🧩 **Descripción breve del propósito y contexto.**
   * 💡 **Bloque de código con el diagrama.**
   * 📘 **Explicación final (opcional)** de cómo interpretar el diagrama.

---

### 🧭 **Diagramas a generar**

#### 1. **Modelo de Datos (Diagrama Entidad–Relación)**

* Representa las entidades principales, sus atributos y relaciones.
* Muestra las cardinalidades (1:1, 1:N, N:M).
* Usa **PlantUML (ER Diagram)** o **Mermaid ER** según convenga.

#### 2. **Diagrama de Secuencia**

* Describe el flujo de mensajes entre componentes (usuarios, servicios, base de datos, etc.) en un caso de uso clave.

#### 3. **Diagrama de Flujo**

* Muestra la lógica de negocio o un proceso interno (por ejemplo, el flujo de aprobación de candidatos).
* Usa, por ejemplo, **Mermaid Flowchart**.

#### 4. **Diagrama de Caso de Uso**

* Muestra los actores (reclutador, candidato, sistema de IA, etc.) y sus interacciones con el sistema.
* Usa, por ejemplo, **PlantUML Use Case Diagram** o **Mermaid Class Diagram (adaptado)**.

#### 5. **Diagrama de Infraestructura / Arquitectura**

* Describe la infraestructura a alto nivel: microservicios, API Gateway, bases de datos, frontend, y su interacción.
* Usa, por ejemplo, **PlantUML Deployment Diagram** o **Mermaid Architecture Diagram**.

#### 6. **Roadmap o Diagrama de Gantt**

* Representa la planificación del proyecto: fases, sprints, tareas e hitos.
* Usa, por ejemplo, **Mermaid Gantt Chart**.

---

### ⚙️ **Ejemplo de formato esperado**

````markdown
## 1. Diagrama de Secuencia — Proceso de Registro de Candidato

**Descripción:**  
Este diagrama ilustra el flujo de interacción entre el Candidato, el Frontend, el Backend y la Base de Datos durante el registro.

```mermaid
sequenceDiagram
    participant Candidato
    participant Frontend
    participant Backend
    participant DB
    Candidato->>Frontend: Completa formulario de registro
    Frontend->>Backend: Envía datos del formulario
    Backend->>DB: Guarda información del candidato
    DB-->>Backend: Confirmación
    Backend-->>Frontend: Respuesta de éxito
    Frontend-->>Candidato: Notifica registro exitoso
````

```

---

### 🧠 **Instrucciones finales**
- Selecciona automáticamente el formato más adecuado (Ej. PlantUML o Mermaid) para cada diagrama.  
- Genera los **6 diagramas** con sus descripciones, organizados y explicados.  
- Todo debe estar listo para ser **copiado directamente a un archivo `.md`** y renderizarse correctamente en un visor Markdown compatible.

---
