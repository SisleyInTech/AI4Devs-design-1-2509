
## 🔍 Definición y Análisis de Producto para LTI

### 📝 Descripción Breve del Software LTI

**LTI (Leveraging Talent Insights)** es el *Applicant Tracking System* (ATS) de nueva generación diseñado para transformar el reclutamiento en **PYMEs tecnológicas**. Superamos los sistemas tradicionales al centrarnos en la **eficiencia operativa** y la **colaboración en tiempo real**.

El valor fundamental de LTI reside en la **automatización inteligente**. Utilizamos **Inteligencia Artificial** para tareas de alto volumen y repetitivas, como el análisis exhaustivo de CVs, la generación de borradores de descripciones de puestos y la priorización de candidatos. Esto permite a los equipos de RR.HH. y a los *Hiring Managers* centrar su tiempo en la interacción y la toma de decisiones estratégicas.

Nuestra principal diferenciación y ventaja competitiva es el **Motor de Colaboración en Tiempo Real**. LTI proporciona un espacio compartido y dinámico para que reclutadores y managers evalúen, comenten y muevan candidatos a través del *pipeline* simultáneamente. Esto elimina los cuellos de botella y las inconsistencias que provienen del uso de correos electrónicos y hojas de cálculo externas.

En resumen, LTI no es solo un gestor de candidatos; es una **plataforma de inteligencia de talento** que convierte el proceso de selección, históricamente lento y manual, en un motor de crecimiento rápido, eficiente y colaborativo, ideal para el ritmo acelerado de las *startups* y las PYMEs tecnológicas.

---

### 🚀 Funciones Principales de LTI

Las siguientes funciones definen el *core* del sistema LTI:

1.  **Motor de Publicación de Ofertas Inteligente:**
    * Generación de borradores de descripciones de puesto asistida por IA.
    * Sincronización automática con portales de empleo y redes sociales.
2.  **Análisis de CVs y *Scoring* con IA:**
    * Extracción automática de datos (*parsing*) del CV.
    * Generación de una **puntuación de *fit*** basada en los requisitos de la oferta y un resumen de las habilidades del candidato.
3.  **Gestión Visual del *Pipeline* (Kanban):**
    * Interfaz *drag-and-drop* para mover candidatos entre fases de selección.
    * Automatización de mensajes al candidato al cambiar de fase.
4.  **Panel de Colaboración en Tiempo Real:**
    * Espacio único para que Reclutadores y Managers dejen comentarios, notas y calificaciones sobre un candidato.
    * Notificaciones instantáneas sobre cambios de estado y menciones.
5.  **Programación de Entrevistas Automatizada:**
    * Integración con calendarios (Google, Outlook).
    * Envío de enlaces de videollamada y recordatorios automáticos.
6.  **Módulo de Informes y Analíticas:**
    * Métricas clave (Time-to-Hire, Cost-per-Hire, fuente de candidaturas).
    * *Dashboards* personalizables y exportación de datos.
7.  **Base de Datos de Talento (*Talent Pool*):**
    * Almacenamiento y búsqueda de candidatos no seleccionados para futuras ofertas.

---

### 🖼️ Diagrama Lean Canvas de LTI

| Bloque | Descripción |
| :--- | :--- |
| **1. Problema** | - Los ATS existentes son complejos y lentos. - Alta carga de trabajo manual (filtrado, *scheduling*). - Desconexión y retrasos en la colaboración entre reclutadores y managers. |
| **2. Solución** | - Automatización IA del *screening* y la generación de contenido. - Plataforma de colaboración unificada y en tiempo real. - *Pipeline* visual y fácil de usar. |
| **3. Propuesta de Valor Única** | **"El ATS colaborativo e inteligente que reduce el *Time-to-Hire* en un 40% para equipos tecnológicos."** |
| **4. Ventaja Injusta** | Motor de IA propietario, afinado específicamente para perfiles y jerga tecnológica (*Machine Learning Engineers, DevOps, etc.*). |
| **5. Segmentos de Clientes** | **PYMEs Tecnológicas** (50-500 empleados) con alto volumen de contratación de perfiles técnicos y de ingeniería. |
| **6. Métricas Clave** | - *Time-to-Hire* (Tiempo promedio para cubrir una vacante). - Tasa de Adopción y Frecuencia de uso del panel de colaboración. - % de reducción de tareas manuales (por la IA). |
| **7. Canales** | - **Venta Directa** (Equipos internos de *Sales*). - ***Partnerships* con Consultoras de RR.HH.** (que utilizan LTI con sus clientes). - *Marketing* de Contenidos (SEO/SEM). |
| **8. Estructura de Costes** | - Desarrollo y Mantenimiento del Motor de IA (Alto). - Costes de *Cloud Computing* y escalabilidad. - Salarios del equipo de Producto/Ingeniería. |
| **9. Fuentes de Ingresos** | - **Suscripción Mensual/Anual** (Modelo SaaS) basada en el número de usuarios (seats) o el número de vacantes activas. |

---
---

## 📝 Documentación de Casos de Uso (UML)

### 📊 3 Casos de Uso Principales de LTI

| Caso de Uso | "Creación y Aprobación de Oferta" | "Análisis Inteligente de Candidato" | "Colaboración en Evaluación" |
| :--- | :--- | :--- | :--- |
| **Actor Principal** | Reclutador / Manager | Reclutador | Reclutador / Manager |
| **Objetivo** | Publicar una oferta de trabajo tras obtener la validación del Manager. | Obtener una evaluación rápida y precisa de un candidato usando IA. | Facilitar la toma de decisiones y el *feedback* en tiempo real sobre un candidato. |
| **Pre-condiciones** | El Usuario tiene rol de **Reclutador** o **Manager**. | El candidato debe haber aplicado y el CV debe haber sido subido al sistema. | El candidato está en una fase de evaluación específica. |
| **Post-condiciones** | La **Oferta** cambia su estado a **"Publicada"**. Se notifica al Reclutador. | El registro del **Candidato** tiene asociados una **Puntuación de *Fit*** y un **Resumen de Habilidades** generados por IA. | Se registra un nuevo **Comentario** o **Calificación** asociado al candidato, visible por el equipo. |
| **Flujo Normal** | 1. El Reclutador inicia la creación. 2. La IA **`<<include>>`** genera un borrador. 3. El Reclutador revisa y envía al Manager. 4. El Manager recibe la notificación. 5. El Manager revisa y **Aprueba la Oferta**. 6. El sistema la publica automáticamente. | 1. El Reclutador selecciona la función de Análisis IA. 2. El sistema **`<<include>>`** llama al Motor de IA. 3. La IA procesa el CV y la descripción de la Oferta. 4. La IA genera el *scoring* y el resumen. 5. El sistema actualiza el registro del Candidato y notifica al Reclutador. | 1. Un Actor (R o M) accede al perfil del candidato. 2. El Actor añade una **Calificación** (1-5 estrellas). 3. El Actor añade un **Comentario** y menciona a otro miembro. 4. El sistema notifica al miembro mencionado. 5. El Reclutador puede **`<<extend>>`** solicitar un *feedback* específico al Manager. |

---

### 🎨 Descripción Textual de los Diagramas UML de Casos de Uso

A continuación, se describe la estructura de los diagramas UML asociados a cada caso de uso, especificando Actores, Casos de Uso y Relaciones clave.

#### 1. Diagrama UML: Creación y Aprobación de Oferta

* **Actores:**
    * **Reclutador:** Actor principal que inicia el proceso.
    * **Manager:** Actor secundario que participa en la aprobación.
* **Casos de Uso Principales:**
    * **(CU1) Crear Oferta de Empleo** (Relacionado con Reclutador).
    * **(CU2) Aprobar Oferta** (Relacionado con Manager).
* **Relaciones:**
    * **(CU1) Crear Oferta de Empleo** **`<<include>>`** **Generar Borrador con IA**: El Reclutador siempre utiliza la funcionalidad de IA al crear una oferta.
    * **(CU1) Crear Oferta de Empleo** **`<<include>>`** **Solicitar Aprobación**: El CU1 necesariamente termina solicitando el CU2.
    * **(CU2) Aprobar Oferta** **`<<extend>>`** **Rechazar Oferta**: El Manager puede extender su acción rechazando la oferta, lo que requiere un flujo de trabajo adicional (notificación al Reclutador para edición).

#### 2. Diagrama UML: Análisis Inteligente de Candidato

* **Actor:**
    * **Reclutador:** Actor principal que requiere la información.
* **Casos de Uso Principales:**
    * **(CU3) Analizar Candidato con IA** (Relacionado con Reclutador).
* **Relaciones:**
    * **(CU3) Analizar Candidato con IA** **`<<include>>`** **Extraer Datos del CV (Parsing)**: Es un paso necesario y obligatorio para el análisis.
    * **(CU3) Analizar Candidato con IA** **`<<include>>`** **Calcular Puntuación de Fit**: Es el resultado esencial del proceso de análisis.
    * **(CU3) Analizar Candidato con IA** **`<<extend>>`** **Sugerir Preguntas de Entrevista**: El sistema puede extender el análisis para sugerir preguntas específicas basadas en las brechas o fortalezas detectadas en el CV.

#### 3. Diagrama UML: Colaboración en Evaluación

* **Actores:**
    * **Reclutador:** Participa en la evaluación.
    * **Manager:** Participa en la evaluación.
* **Casos de Uso Principales:**
    * **(CU4) Registrar Evaluación** (Relacionado con Reclutador y Manager).
* **Relaciones:**
    * **(CU4) Registrar Evaluación** **`<<include>>`** **Dejar Calificación Numérica**: Es una parte obligatoria de la evaluación para estandarizar el proceso.
    * **(CU4) Registrar Evaluación** **`<<extend>>`** **Mencionar Miembro del Equipo**: El usuario puede extender su acción para notificar a un compañero, pero no es obligatorio en toda evaluación.
    * **(CU4) Registrar Evaluación** **`<<extend>>`** **Bloquear Candidato para Puesto Específico**: Si el *feedback* es muy negativo, el actor puede extender la acción bloqueando futuras postulaciones automáticas.



---
---

¡Absolutamente! Abordemos la **Fase 3: Modelado de Datos**. Como Arquitecto de Bases de Datos Senior, me centraré en un diseño relacional robusto para LTI, optimizando la gestión de ofertas, candidatos y la colaboración.

---

## 💾 Modelo de Datos Lógico (Relacional) para LTI

El siguiente modelo lógico define las 6 entidades principales y sus atributos esenciales, incluyendo las Claves Primarias (PK) y Foráneas (FK) para asegurar la integridad referencial.

### 📜 Entidades y Atributos

| Entidad | Atributo | Tipo de Dato | Clave | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **Usuario** | `id_usuario` | INT | **PK** | Identificador único del usuario. |
| (Actor) | `nombre_completo` | VARCHAR(150) | | Nombre del Reclutador o Manager. |
| | `email` | VARCHAR(100) | ÚNICA | Correo electrónico, usado para login. |
| | `rol` | VARCHAR(50) | | Rol en el sistema ('Reclutador', 'Manager', 'Admin'). |
| | `fecha_creacion` | TIMESTAMP | | Fecha de alta del usuario. |
| **Oferta** | `id_oferta` | INT | **PK** | Identificador único de la oferta de trabajo. |
| (Puesto) | `id_creador` | INT | **FK (Usuario)** | Usuario que creó la oferta. |
| | `titulo` | VARCHAR(255) | | Título del puesto (ej. 'Software Engineer'). |
| | `descripcion` | TEXT | | Descripción detallada del puesto (incluye borrador IA). |
| | `estado` | VARCHAR(50) | | Estado de la oferta ('Borrador', 'Pendiente', 'Publicada', 'Cerrada'). |
| | `salario_rango` | VARCHAR(100) | | Rango salarial ofrecido. |
| **Candidato** | `id_candidato` | INT | **PK** | Identificador único del candidato. |
| (Persona) | `nombre` | VARCHAR(100) | | Nombre de pila. |
| | `email` | VARCHAR(100) | ÚNICA | Contacto principal del candidato. |
| | `telefono` | VARCHAR(20) | | Teléfono de contacto. |
| | `cv_texto_ia` | TEXT | | Texto extraído del CV para análisis de IA. |
| | `puntuacion_fit` | DECIMAL(3, 2) | | Puntuación de *fit* calculada por la IA (0.00 a 5.00). |
| **Aplicacion** | `id_aplicacion` | INT | **PK** | Identificador único de la postulación. |
| (N:M Oferta/Cand.) | `id_candidato` | INT | **FK (Candidato)** | Referencia al candidato. |
| | `id_oferta` | INT | **FK (Oferta)** | Referencia a la oferta. |
| | `fecha_postulacion` | TIMESTAMP | | Momento en que se postuló. |
| | `fase_pipeline` | VARCHAR(50) | | Fase actual en el proceso ('Screening', 'Entrevista', 'Oferta'). |
| **Evaluacion** | `id_evaluacion` | INT | **PK** | Identificador único de la evaluación. |
| (Feedback Estructurado) | `id_aplicacion` | INT | **FK (Aplicacion)** | Evaluación asociada a una postulación específica. |
| | `id_evaluador` | INT | **FK (Usuario)** | Usuario (Reclutador/Manager) que realiza la evaluación. |
| | `calificacion_final` | INT | | Puntuación estandarizada (ej. 1 a 5). |
| | `tipo_evaluacion` | VARCHAR(50) | | Tipo de evaluación ('Technical', 'Cultural', 'Hiring Manager'). |
| **Comentario** | `id_comentario` | INT | **PK** | Identificador único del comentario colaborativo. |
| (Colaboración) | `id_aplicacion` | INT | **FK (Aplicacion)** | Comentario asociado a una postulación. |
| | `id_autor` | INT | **FK (Usuario)** | Usuario que dejó el comentario. |
| | `texto_comentario` | TEXT | | Contenido del comentario. |
| | `fecha_comentario` | TIMESTAMP | | Momento en que se realizó. |

---

### 🔗 Explicación de Relaciones Críticas

Las relaciones entre estas entidades aseguran la trazabilidad y la consistencia de los datos en el sistema ATS LTI:

#### **Relaciones Uno a Muchos (1:N)**

1.  **`Usuario` 1 : N `Oferta`:**
    * Un **Usuario** (el creador) puede ser responsable de muchas **Ofertas**.
    * La tabla `Oferta` contiene la **FK** `id_creador` que referencia a `Usuario.id_usuario`.

2.  **`Aplicacion` 1 : N `Evaluacion` / `Comentario`:**
    * Una **Aplicacion** (una postulación específica) puede tener muchas **Evaluaciones** (por diferentes entrevistadores) y muchos **Comentarios** asociados.
    * Tanto la tabla `Evaluacion` como la tabla `Comentario` contienen la **FK** `id_aplicacion` que referencia a `Aplicacion.id_aplicacion`. Esto vincula todo el *feedback* y la colaboración directamente al *pipeline* de un candidato en una oferta específica.

3.  **`Usuario` 1 : N `Evaluacion` / `Comentario`:**
    * Un **Usuario** puede crear muchas **Evaluaciones** y muchos **Comentarios**.
    * Las tablas `Evaluacion` y `Comentario` contienen las **FKs** `id_evaluador` e `id_autor`, respectivamente, que referencian a `Usuario.id_usuario`.

#### **Relación Muchos a Muchos (N:M)**

1.  **`Candidato` N : M `Oferta` (a través de `Aplicacion`):**
    * Un **Candidato** puede postularse a muchas **Ofertas**.
    * Una **Oferta** puede recibir muchos **Candidatos**.
    * Esta relación se resuelve mediante la tabla intermedia (o de enlace) **`Aplicacion`**. La tabla `Aplicacion` tiene claves foráneas a `Candidato` y `Oferta`, y su clave primaria (`id_aplicacion`) es lo que se evalúa y comenta en el sistema.

---
---

## 🏛️ Diseño de Arquitectura de Alto Nivel (LTI)

### 1. Diseño de Alto Nivel Explicado

**Estilo Arquitectónico Elegido: Microservicios en la Nube (Cloud-Native)**

Hemos elegido una arquitectura de **Microservicios** alojada en la Nube.

#### **Justificación:**

1.  **Escalabilidad Independiente:** La funcionalidad central de un ATS, como la gestión de candidatos, tiene patrones de carga diferentes a los del Motor de IA. Al separarlos en microservicios, podemos escalar el **Servicio de IA** de manera intensiva y rápida (ej. usando GPUs) solo cuando se requiera el análisis masivo de CVs, sin afectar el rendimiento de la interfaz de usuario.
2.  **Tecnología Heterogénea:** Permite que cada servicio utilice la tecnología más adecuada. Por ejemplo, el **Servicio de Reclutamiento** puede usar Python/Django para lógica de negocio rápida, mientras que el **Servicio de IA** puede usar *frameworks* de *Machine Learning* como PyTorch o TensorFlow, manteniendo las bases de datos optimizadas para cada caso (ej. SQL para transacciones, NoSQL para *Talent Pool*).
3.  **Resiliencia:** El fallo en un microservicio (ej. si el Servicio de IA se satura) no derriba toda la aplicación, manteniendo operativos los servicios esenciales como la interfaz y la gestión de ofertas.

#### **Componentes Clave:**

1.  **Aplicación Web (SPA):** La interfaz de usuario construida con React/Vue.js que maneja la colaboración en tiempo real y la visualización de datos.
2.  **API Gateway:** Punto de entrada único que maneja la autenticación, la autorización y el enrutamiento del tráfico a los microservicios internos.
3.  **Servicio de Reclutamiento Core:** Maneja la lógica de negocio principal (creación/edición de ofertas, gestión del *pipeline*, usuarios, permisos). Se conecta a la **Base de Datos Relacional (SQL)**.
4.  **Servicio de Inteligencia Artificial (AI Engine):** Dedicado al análisis de CVs, *scoring*, extracción de datos y generación de descripciones de puesto. Se comunica con otros servicios de forma **asíncrona**.
5.  **Base de Datos (SQL/NoSQL):** Una **Base de Datos SQL** para datos transaccionales (Oferta, Aplicación, Usuario) y posiblemente una **Base de Datos NoSQL** (ej. MongoDB, ElasticSearch) para datos semi-estructurados o de *Talent Pool*.

---

### 2. Diagrama de Arquitectura General (C4 - Nivel de Contenedor)

**Contexto:** LTI - Sistema ATS de Última Generación.

**Usuarios y Sistemas Externos:**

* **Usuario (Actor):** Reclutador o Manager.
* **Portal de Empleo (Sistema Externo):** Recibe publicaciones y envía postulaciones.

**Contenedores de LTI:**

| Contenedor | Tipo | Responsabilidad | Tecnología |
| :--- | :--- | :--- | :--- |
| **Aplicación Web LTI** | Aplicación | Presentación y UI. Colaboración en Tiempo Real. | SPA (React/Vue.js) |
| **API Gateway** | Código | Autenticación, Enrutamiento. | Edge Service (ej. Nginx, API Management Tool) |
| **Servicio de Reclutamiento Core** | Microservicio | Gestión de Ofertas, Candidatos, Pipeline, Usuarios. | Java/Kotlin (Spring Boot) |
| **Servicio de Inteligencia Artificial** | Microservicio | Análisis de CVs, *Scoring*, Generación de texto. | Python (TensorFlow/PyTorch) |
| **Base de Datos Relacional** | Almacén | Persistencia de datos transaccionales (Modelo de Datos Lógico). | PostgreSQL |
| **Cola de Mensajes Asíncrona** | Almacén | Comunicación de eventos asíncronos (ej. solicitud de análisis IA). | Kafka/RabbitMQ |

**Relaciones Clave:**

1.  **Usuario** usa la **Aplicación Web LTI** (HTTPS).
2.  **Aplicación Web LTI** interactúa con **API Gateway** (HTTPS/JSON).
3.  **API Gateway** enruta peticiones al **Servicio de Reclutamiento Core**.
4.  **Servicio de Reclutamiento Core** lee/escribe datos transaccionales en la **Base de Datos Relacional** (SQL).
5.  **Servicio de Reclutamiento Core** **Publica** la necesidad de análisis en la **Cola de Mensajes Asíncrona** (ej. "Nuevo CV subido").
6.  **Servicio de Inteligencia Artificial** **Consume** los mensajes de la **Cola de Mensajes Asíncrona** para iniciar el análisis.
7.  **Servicio de Inteligencia Artificial** devuelve los resultados (*scoring*, resumen) al **Servicio de Reclutamiento Core** (a través de una API o *callback* asíncrono).

---

### 3. Diagrama C4 (Nivel 3 - Componente Clave: Servicio de IA)

**Contenedor:** Servicio de Inteligencia Artificial (AI Engine)

**Propósito:** Proporcionar análisis de *Machine Learning* y capacidades de generación de texto a otros microservicios.

| Componente | Responsabilidad | Tecnología | Interfaz |
| :--- | :--- | :--- | :--- |
| **API de Eventos (Listener)** | Consume eventos de la Cola de Mensajes (ej. *CV_UPLOADED*). | Listener (Java/Python) | Cola de Mensajes Asíncrona. |
| **Módulo de Análisis de CV (NLP)** | Coordina el flujo de análisis: pre-procesamiento, extracción y *scoring*. | Python | Función/Método Interno. |
| **Modelo de *Embedding* (NLP)** | Algoritmo entrenado que convierte el texto del CV en vectores numéricos de alta densidad (embeddings). | PyTorch/TensorFlow | Modelo serializado. |
| **Módulo de Generación de Texto** | Crea resúmenes y borradores de descripciones de puesto usando Modelos de Lenguaje Grandes (LLMs). | Python (OpenAI/Proprietary LLM) | API Interna / Librería. |
| **Módulo de Persistencia de Resultados** | Guarda el *scoring* final y los *insights* de la IA. | Cliente HTTP/API | Servicio de Reclutamiento Core. |

**Flujo de Componentes:**

1.  El **API de Eventos (Listener)** recibe un mensaje de la **Cola de Mensajes Asíncrona** con la referencia al CV y la oferta.
2.  El **Módulo de Análisis de CV (NLP)** toma el texto del CV.
3.  El **Modelo de *Embedding* (NLP)** procesa el texto para generar los vectores de características.
4.  El **Módulo de Análisis de CV (NLP)** usa esos vectores para calcular el *scoring* de *fit* y el resumen.
5.  El **Módulo de Generación de Texto** es llamado para crear un resumen legible de los *insights*.
6.  Finalmente, el **Módulo de Persistencia de Resultados** llama al **Servicio de Reclutamiento Core** para actualizar el registro del Candidato con la Puntuación de *Fit* y el Resumen de Habilidades.

---
---

## 🎨 Generación de Diagramas Técnicos para LTI

### 1\. Modelo de Datos (Diagrama Entidad–Relación)

**📝 Título:** Diagrama Entidad-Relación Lógico (ERD) del Sistema LTI

**🧩 Descripción breve del propósito y contexto:**
Este diagrama representa las seis entidades clave definidas en el modelo de datos (Usuario, Oferta, Candidato, Aplicacion, Evaluación, Comentario) y las cardinalidades de sus relaciones, esencial para el diseño de la base de datos relacional.

```plantuml
@startuml
hide methods
hide stereotypes
left to right direction

entity Usuario {
  *id_usuario : INT (PK)
  --
  nombre_completo : VARCHAR
  rol : VARCHAR
  email : VARCHAR (ÚNICA)
}

entity Oferta {
  *id_oferta : INT (PK)
  --
  id_creador : INT (FK)
  titulo : VARCHAR
  estado : VARCHAR
  salario_rango : VARCHAR
}

entity Candidato {
  *id_candidato : INT (PK)
  --
  nombre : VARCHAR
  email : VARCHAR (ÚNICA)
  cv_texto_ia : TEXT
  puntuacion_fit : DECIMAL
}

entity Aplicacion {
  *id_aplicacion : INT (PK)
  --
  *id_candidato : INT (FK)
  *id_oferta : INT (FK)
  fecha_postulacion : TIMESTAMP
  fase_pipeline : VARCHAR
}

entity Evaluacion {
  *id_evaluacion : INT (PK)
  --
  id_aplicacion : INT (FK)
  id_evaluador : INT (FK)
  calificacion_final : INT
  tipo_evaluacion : VARCHAR
}

entity Comentario {
  *id_comentario : INT (PK)
  --
  id_aplicacion : INT (FK)
  id_autor : INT (FK)
  texto_comentario : TEXT
  fecha_comentario : TIMESTAMP
}

' Relaciones
Usuario "1" -- "0..N" Oferta : crea
Usuario "1" -- "0..N" Evaluacion : realiza
Usuario "1" -- "0..N" Comentario : publica

Candidato "1" }|--o{ Aplicacion : postula

Oferta "1" }|--o{ Aplicacion : recibe

Aplicacion "1" }|--o{ Evaluacion : tiene

Aplicacion "1" }|--o{ Comentario : tiene

@enduml
```

-----

### 2\. Diagrama de Secuencia

**📝 Título:** Diagrama de Secuencia — Análisis Inteligente de CV

**🧩 Descripción breve del propósito y contexto:**
Muestra el flujo de mensajes y la comunicación asíncrona necesaria para que el **Servicio de IA** procese un CV y devuelva el *scoring* de *fit* al **Servicio de Reclutamiento Core**.

```mermaid
sequenceDiagram
    participant Reclutador as R
    participant AppWeb as FW
    participant Gateway as GW
    participant ReclutamientoCore as RC
    participant ColaMensajes as QM
    participant AIService as IA

    R->>FW: Sube CV a una Aplicación
    FW->>GW: POST /aplicaciones/{id}/cv
    GW->>RC: Llama a endpoint interno
    
    RC->>RC: Extrae datos básicos y persiste CV
    RC->>QM: Publica evento (CV_SUBIDO)
    Note over QM,IA: Proceso Asíncrono
    
    IA->>QM: Consume evento (CV_SUBIDO)
    IA->>IA: Ejecuta Modelo de Embedding
    IA->>IA: Calcula Puntuación de Fit
    
    IA->>RC: PUT /aplicaciones/{id}/scoring
    RC->>RC: Actualiza Aplicacion con Puntuación y Resumen IA
    
    RC-->>GW: OK (Asíncrono - No hay espera)
    
    Note over RC: El RC notifica al R (websocket/polling)
    RC->>FW: Evento (Puntuación Lista)
    FW->>R: Muestra Puntuación IA
```

-----

### 3\. Diagrama de Flujo

**📝 Título:** Diagrama de Flujo — Proceso de Aprobación de Oferta

**🧩 Descripción breve del propósito y contexto:**
Representa la lógica de negocio del caso de uso "Creación y Aprobación de Oferta", incluyendo la intervención de la IA y el *workflow* de aprobación del *Hiring Manager*.

```mermaid
flowchart TD
    A[Inicio: Reclutador Inicia Creación] --> B{Generar Descripción?};
    
    B -- Sí --> C[Llamar Servicio de IA];
    C --> D[IA Genera Borrador de Puesto];
    D --> E[Reclutador Edita y Revisa Oferta];
    
    B -- No --> E;
    
    E --> F{Enviar para Aprobación};
    F --> G[Manager Recibe Notificación];
    
    G --> H{Manager Aprueba?};
    
    H -- Sí --> I[Oferta cambia a Estado: Aprobada];
    I --> J[Publicar Oferta en Portales Externos];
    J --> K[Fin: Oferta Publicada];
    
    H -- No --> L[Manager Añade Comentarios de Rechazo];
    L --> M[Notificar Rechazo al Reclutador];
    M --> E;
```

-----

### 4\. Diagrama de Caso de Uso

**📝 Título:** Diagrama de Caso de Uso — Interacciones Principales del Sistema LTI

**🧩 Descripción breve del propósito y contexto:**
Muestra los actores clave del sistema LTI (Humanos y Sistemas) y sus interacciones con los casos de uso principales.
@startuml
skinparam linetype ortho
```plantuml
@startuml
left to right direction
actor Candidato
actor Reclutador
actor Manager
actor SistemaIA <<system>>

rectangle "Sistema ATS LTI" {
  usecase (1. Crear Oferta) as UC1
  usecase (2. Evaluar Candidato) as UC2
  usecase (3. Aprobar Oferta) as UC3
  usecase (4. Analizar CV (IA)) as UC4
  usecase (5. Colaborar en Evaluación) as UC5
}

Candidato --> (Postular a Oferta)

Reclutador --> UC1
Reclutador --> UC2
Reclutador --> UC5

Manager --> UC3
Manager --> UC2
Manager --> UC5

UC1 ..> UC3 : <<include>>
UC2 ..> UC4 : <<include>>

(Postular a Oferta) .> UC4 : <<include>>
UC4 <.. SistemaIA : <<use>>

@enduml
```

-----

### 5\. Diagrama de Infraestructura / Arquitectura

**📝 Título:** Diagrama de Contenedor C4 — Arquitectura General de LTI

**🧩 Descripción breve del propósito y contexto:**
Describe la estructura de alto nivel del sistema (Nivel 2 del Modelo C4), mostrando la aplicación, los microservicios, la base de datos y la cola de mensajes, y cómo se relacionan en la Nube.

```plantuml
@startuml
skinparam linetype ortho
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

System_Boundary(c1, "Sistema ATS LTI - Cloud") {
    
    Container(web, "Aplicación Web LTI", "SPA (React)", "Interfaz para Reclutadores y Managers. Colaboración en tiempo real.")

    Container(gateway, "API Gateway", "Edge Service", "Enrutamiento, Autenticación y balanceo de carga.")

    Container(core, "Servicio de Reclutamiento Core", "Microservicio (Spring Boot)", "Gestiona Ofertas, Pipeline, Usuarios, Permisos. API REST principal.")
    
    Container(ai, "Servicio de Inteligencia Artificial", "Microservicio (Python/PyTorch)", "Análisis de CV, Scoring de candidatos y Generación de texto.")
    
    Container(db, "Base de Datos LTI", "PostgreSQL", "Almacena todos los datos transaccionales del ATS (Ofertas, Aplicaciones, Evaluaciones).")
    
    Container(queue, "Cola de Mensajes", "Kafka/RabbitMQ", "Canal de comunicación asíncrona para IA y notificaciones.")
}

Person(user, "Reclutador/Manager")
System(ext, "Portales de Empleo Externos")

Rel(user, web, "Usa (HTTPS)")
Rel(web, gateway, "Llama a la API (JSON/HTTPS)")
Rel(gateway, core, "Ruta peticiones")

Rel(core, db, "Lee y Escribe (SQL)")
Rel(core, queue, "Publica eventos (CV_SUBIDO, OFERTA_CREADA)")
Rel(ai, queue, "Consume eventos de análisis")
Rel(ai, core, "Actualiza datos", "API PUT /scoring")

Rel(core, ext, "Publica ofertas")
@enduml
```

-----

### 6\. Roadmap o Diagrama de Gantt

**📝 Título:** Roadmap de Desarrollo de la Versión 1.0 de LTI

**🧩 Descripción breve del propósito y contexto:**
Representa una planificación simplificada del proyecto, dividiendo el desarrollo de la Versión 1.0 del ATS LTI en fases trimestrales (Q).

```mermaid
gantt
    title Roadmap V1.0 - LTI (Applicant Tracking System)
    dateFormat  YYYY-MM-DD
    section Q1: Fundación y Core
    Análisis y Diseño           :a1, 2025-01-01, 3w
    Configuración de Arquitectura :after a1, 4w
    Desarrollo del Servicio Core :d1, 2025-02-15, 6w
    Integración de DB y API Gateway :5w
    
    section Q2: IA y Colaboración
    Desarrollo del Motor de IA  :2025-04-01, 8w
    Implementación del Scoring  :8w
    Diseño de Interfaz de Colaboración :4w
    Funcionalidad de Chat/Comentarios :2025-05-25, 4w
    
    section Q3: QA y Despliegue
    QA y Pruebas Funcionales     :2025-07-01, 6w
    Pruebas de Rendimiento e IA  :4w
    Preparación de Documentación  :2025-08-15, 3w
    Lanzamiento V1.0 (MVP)     :crit, 2025-09-15, 1w
```