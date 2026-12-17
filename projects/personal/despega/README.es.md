
<div align="center">

<img src="./assets/logo.png" alt="Despega Logo" width="220"/>

# Despega

### Plataforma de simulación de entrevistas laborales y preparación profesional mediante inteligencia artificial

![Estado](https://img.shields.io/badge/Estado-Prototipo_funcional-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/Año-2026-64748B?style=flat-square)
![Categoría](https://img.shields.io/badge/Categoría-Inteligencia_Artificial-7C3AED?style=flat-square)
![TRL](https://img.shields.io/badge/Madurez_tecnológica-TRL_4-0891B2?style=flat-square)
![Despliegue](https://img.shields.io/badge/Despliegue-Local-64748B?style=flat-square)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

Despega es una plataforma web basada en inteligencia artificial, diseñada para simular entrevistas laborales y ayudar a los candidatos a mejorar su comunicación profesional y desempeño durante los procesos de selección.

La plataforma integra inteligencia artificial generativa, simulación contextual de entrevistas, interacción mediante voz, evaluación automatizada de respuestas y retroalimentación personalizada.

Despega fue desarrollado en diciembre de 2026 como proyecto académico de la asignatura de Inteligencia Artificial del Instituto Tecnológico de Colima (TecNM).

El proyecto fue desarrollado de manera colaborativa, con responsabilidad individual sobre la implementación completa del software.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Tipo de proyecto | Proyecto académico colaborativo |
| Desarrollo de software | Individual |
| Categoría | Inteligencia Artificial / CareerTech |
| Periodo de desarrollo | Diciembre de 2026 |
| Institución | Instituto Tecnológico de Colima (TecNM) |
| Asignatura | Inteligencia Artificial |
| Rol principal | Desarrollador Full Stack e integración de IA |
| Estado del desarrollo | Prototipo funcional |
| Madurez tecnológica | TRL 4 — Evaluación del equipo |
| Plataforma | Aplicación web |
| Estado del despliegue | Entorno local |
| Metodología de desarrollo | Design Thinking y desarrollo incremental |
| Proveedor de IA | Google Gemini API |
| Base de datos | SQLite |

## Problemática y solución propuesta

Las personas que buscan empleo frecuentemente enfrentan dificultades durante los procesos de selección debido a la falta de experiencia en entrevistas, el nerviosismo y la insuficiente retroalimentación por parte de los empleadores.

Los métodos tradicionales de preparación para entrevistas pueden requerir la asistencia de otras personas o el acceso a servicios especializados de asesoría.

Despega aborda estas problemáticas mediante una plataforma de simulación interactiva que genera preguntas personalizadas, evalúa las respuestas de los candidatos y proporciona recomendaciones estructuradas.

La plataforma permite practicar repetidamente, adaptar las entrevistas a oportunidades laborales específicas y monitorear el progreso a lo largo del tiempo.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack e integración de IA**

Fui responsable del desarrollo completo del software de Despega, incluyendo la arquitectura del sistema, desarrollo frontend, desarrollo backend, integración de inteligencia artificial, implementación de la base de datos y pruebas funcionales.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Diseño e implementación de una arquitectura cliente-servidor de tres capas. |
| Desarrollo frontend | Desarrollo completo de la interfaz web mediante React y Vite. |
| Desarrollo backend | Diseño e implementación de la API REST mediante Python y FastAPI. |
| Integración de IA | Integración de Google Gemini para la simulación de entrevistas y evaluación automatizada. |
| Ingeniería de prompts | Diseño de instrucciones que definen el comportamiento del entrevistador, las reglas de conversación y los criterios de evaluación. |
| Gestión del contexto | Integración de perfiles de candidatos, currículums, descripciones de vacantes e historial de conversación en las solicitudes de IA. |
| Salidas estructuradas | Procesamiento y validación de respuestas JSON generadas por la inteligencia artificial. |
| Interacción mediante voz | Implementación del reconocimiento y síntesis de voz mediante Web Speech API. |
| Procesamiento de documentos | Implementación de la extracción de texto de currículums PDF mediante pypdf. |
| Base de datos | Diseño e implementación de la persistencia de entrevistas y respuestas mediante SQLite y SQLAlchemy. |
| Visualización de datos | Desarrollo de indicadores de puntuación, reportes de retroalimentación y gráficas históricas de progreso. |
| Gamificación | Implementación de componentes animados de despegue y progreso durante las entrevistas. |
| Optimización de API | Consolidación de la evaluación de respuestas y generación de la siguiente pregunta en una sola solicitud de IA. |
| Integración del sistema | Integración del frontend, backend, base de datos y servicios externos de inteligencia artificial. |
| Pruebas | Pruebas funcionales, resolución de problemas y ajustes de compatibilidad. |
| Control de versiones | Gestión del código fuente mediante Git y GitHub. |

Todos los componentes de software fueron desarrollados individualmente. La identidad de marca y la planeación empresarial fueron realizadas por otras integrantes del equipo, reconocidas en el apartado de créditos de desarrollo y del proyecto.

## Funcionalidades principales

### Entrevistador virtual basado en IA

- Generación personalizada de preguntas de entrevista.
- Configuración del puesto laboral y nivel de experiencia.
- Entrevistas generales, conductuales y técnicas.
- Sesiones configurables de 3 a 12 preguntas.
- Generación de repreguntas basadas en el contexto.
- Conservación del historial de conversación.

### Práctica de entrevistas mediante voz

- Lectura automática de preguntas mediante síntesis de voz.
- Transcripción de respuestas habladas.
- Interacción mediante voz en español de México.
- Edición de la respuesta transcrita antes de enviarla.
- Interacción tradicional mediante texto.

### Evaluación automatizada de respuestas

Cada respuesta del candidato es evaluada mediante tres criterios:

| Criterio | Descripción | Puntuación |
| :--- | :--- | :---: |
| Claridad | Qué tan claramente comunica una idea el candidato. | 1–10 |
| Estructura | Organización lógica y desarrollo de la respuesta. | 1–10 |
| Relevancia | Correspondencia con la pregunta y los requisitos del puesto. | 1–10 |

La plataforma también proporciona un comentario individual de retroalimentación por cada respuesta.

### Reportes personalizados de retroalimentación

Al finalizar cada entrevista, la plataforma genera:

- Puntuación general de desempeño de 0 a 100.
- Resumen del desempeño durante la entrevista.
- Tres fortalezas identificadas.
- Tres áreas de mejora.
- Tres recomendaciones concretas.
- Un ejemplo mejorado de la respuesta más débil.
- Detalles de evaluación por pregunta.

### Adaptación al currículum y a la vacante

- Carga de currículums en formato PDF con un tamaño máximo de 5 MB.
- Extracción automática del texto del currículum.
- Edición de la información extraída.
- Incorporación opcional de la descripción de la vacante.
- Personalización de entrevistas según la experiencia del candidato y los requisitos del puesto.

### Seguimiento del progreso

- Historial de entrevistas finalizadas.
- Puntuación promedio de desempeño.
- Comparación entre la primera y la última entrevista completada.
- Gráficas históricas de desempeño.
- Promedios de evaluación por criterio.
- Acceso a reportes de entrevistas anteriores.

### Experiencia de entrevista gamificada

- Secuencia animada de inicio de entrevista.
- Indicador de progreso representado mediante un cohete.
- Representación visual de la finalización de la entrevista.
- Componentes interactivos alineados con la identidad de marca.

## Capturas de la aplicación

Las siguientes capturas presentan las principales interfaces
y capacidades funcionales del prototipo de Despega,
obtenidas durante su etapa de desarrollo y pruebas locales.

### Inicio y configuración de entrevista

| Página principal | Configuración de entrevista |
| :---: | :---: |
| <img src="./assets/screenshots/01-home.png" alt="Página principal" width="450"/> | <img src="./assets/screenshots/02-interview-setup.png" alt="Configuración de entrevista" width="450"/> |

### Simulación de entrevistas con IA y retroalimentación

| Entrevista mediante inteligencia artificial | Reporte personalizado |
| :---: | :---: |
| <img src="./assets/screenshots/03-interview-simulation.png" alt="Simulación de entrevista" width="450"/> | <img src="./assets/screenshots/04-feedback-report.png" alt="Reporte de retroalimentación" width="450"/> |

### Evaluación de respuestas y seguimiento del progreso

| Evaluación detallada de respuestas | Panel de progreso |
| :---: | :---: |
| <img src="./assets/screenshots/05-answer-evaluation.png" alt="Evaluación de respuestas" width="450"/> | <img src="./assets/screenshots/06-progress-dashboard.png" alt="Panel de progreso" width="450"/> |

Todas las capturas corresponden al prototipo funcional
ejecutado dentro de un entorno de desarrollo local.

## Técnicas de inteligencia artificial

| Técnica | Aplicación |
| :--- | :--- |
| Modelos de lenguaje de gran tamaño (LLM) | Generación de preguntas, evaluación de respuestas y reportes de retroalimentación. |
| Ingeniería de prompts | Definición del comportamiento del entrevistador e instrucciones de evaluación. |
| Personalización contextual | Integración de información del currículum, descripción de vacantes y perfiles de candidatos. |
| Memoria conversacional | Conservación del contexto durante los diferentes turnos de la entrevista. |
| Evaluación basada en rúbricas | Puntuación automatizada mediante criterios de evaluación predefinidos. |
| Salidas estructuradas | Respuestas JSON para su procesamiento y visualización en la aplicación. |
| Speech-to-Text | Transcripción de respuestas habladas del candidato. |
| Text-to-Speech | Lectura automática de las preguntas de entrevista. |
| Procesamiento de documentos | Extracción y preparación de información del currículum. |
| Optimización de solicitudes de API | Evaluación de respuestas y generación de la siguiente pregunta en una sola consulta. |

Despega integra un modelo de lenguaje generativo existente, en lugar de entrenar un modelo de inteligencia artificial propio.

Su sistema de evaluación está diseñado para la preparación de entrevistas y no constituye una herramienta validada de selección de personal o evaluación de candidatos.

## Tecnologías utilizadas

### Frontend

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_5-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_6-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)
![Web Speech API](https://img.shields.io/badge/Web_Speech_API-2563EB?style=flat-square)

### Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-475569?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pypdf](https://img.shields.io/badge/pypdf-3776AB?style=flat-square)
![python-dotenv](https://img.shields.io/badge/python--dotenv-64748B?style=flat-square)

### Inteligencia artificial

![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Google AI Studio](https://img.shields.io/badge/Google_AI_Studio-4285F4?style=flat-square)
![Google GenAI SDK](https://img.shields.io/badge/Google_GenAI_SDK-4285F4?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-7C3AED?style=flat-square)

### Base de datos y persistencia

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

### Herramientas de desarrollo

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

Despega sigue una arquitectura cliente-servidor de tres capas que separa la capa de presentación, la lógica de aplicación, los servicios externos de inteligencia artificial y la persistencia de datos.

```mermaid
flowchart TD
    USER["Candidato"]

    FRONTEND["Frontend web - React y Vite"]

    SPEECH["Web Speech API"]
    VISUAL["Componentes SVG y CSS"]

    BACKEND["API REST - FastAPI y Python"]

    PROMPTS["Logica de entrevista e ingenieria de prompts"]
    PDF["Procesamiento PDF - pypdf"]
    VALIDATION["Validacion de datos - Pydantic"]

    AI["Google Gemini API"]
    ORM["SQLAlchemy"]
    DB[(Base de datos SQLite)]

    USER --> FRONTEND

    FRONTEND --> SPEECH
    FRONTEND --> VISUAL
    FRONTEND <-->|HTTP y JSON| BACKEND

    BACKEND --> PROMPTS
    BACKEND --> PDF
    BACKEND --> VALIDATION

    PROMPTS <--> AI
    BACKEND --> ORM
    ORM <--> DB
```

## Flujo de funcionamiento

1. El candidato configura el puesto laboral, nivel de experiencia, categoría de entrevista y número de preguntas.
2. Opcionalmente, se proporciona un currículum y la descripción de la vacante.
3. El backend prepara las instrucciones contextuales para el modelo de inteligencia artificial.
4. Gemini genera la primera pregunta de la entrevista.
5. El candidato responde mediante texto o voz.
6. Gemini evalúa la respuesta y genera la siguiente pregunta.
7. Los resultados de evaluación y turnos de conversación se almacenan en la base de datos.
8. El proceso continúa hasta completar el número de preguntas configurado.
9. Gemini genera un reporte final personalizado de retroalimentación.
10. La entrevista finalizada se agrega al historial de progreso.

```mermaid
flowchart TD
    START["Configuracion de entrevista"]
    CONTEXT["Contexto del candidato y CV"]
    QUESTION["Pregunta generada por IA"]
    ANSWER["Respuesta del candidato"]
    EVALUATION["Evaluacion mediante IA"]
    SAVE["Guardar turno de entrevista"]
    CHECK{"Entrevista finalizada?"}
    NEXT["Siguiente pregunta"]
    REPORT["Reporte final de retroalimentacion"]
    PROGRESS["Panel de progreso"]

    START --> CONTEXT
    CONTEXT --> QUESTION
    QUESTION --> ANSWER
    ANSWER --> EVALUATION
    EVALUATION --> SAVE
    SAVE --> CHECK
    CHECK -->|No| NEXT
    NEXT --> QUESTION
    CHECK -->|Si| REPORT
    REPORT --> PROGRESS
```

## Modelo de datos

La aplicación utiliza un modelo de datos relacional basado en entrevistas y sus correspondientes turnos de conversación.

```mermaid
erDiagram
    INTERVIEW ||--o{ INTERVIEW_TURN : contiene

    INTERVIEW {
        int id PK
        string position
        string experience_level
        string interview_type
        text resume_text
        text job_description
        int question_count
        string status
        int overall_score
        json report
        datetime created_at
    }

    INTERVIEW_TURN {
        int id PK
        int interview_id FK
        int question_number
        text question
        text answer
        int clarity_score
        int structure_score
        int relevance_score
        text feedback
    }
```

Este diagrama representa la estructura conceptual de datos descrita en la documentación académica.

## Pruebas y validación

El prototipo funcional fue probado localmente en dos computadoras con Windows mediante los navegadores Google Chrome y Microsoft Edge.

### Resultados de pruebas funcionales

| ID | Prueba | Resultado |
| :--- | :--- | :---: |
| PF-01 | Navegación entre interfaces de la aplicación | Aprobada |
| PF-02 | Configuración e inicio de entrevista | Aprobada |
| PF-03 | Carga y extracción de texto de currículums PDF | Aprobada |
| PF-04 | Lectura de preguntas mediante síntesis de voz | Aprobada |
| PF-05 | Transcripción de respuestas mediante voz | Aprobada |
| PF-06 | Evaluación automatizada de respuestas | Aprobada |
| PF-07 | Generación de repreguntas contextuales | Aprobada |
| PF-08 | Visualización del progreso mediante un cohete | Aprobada |
| PF-09 | Generación del reporte final de retroalimentación | Aprobada |
| PF-10 | Múltiples entrevistas y seguimiento del progreso | Aprobada |
| PF-11 | Instalación en una segunda computadora | Aprobada |

**Resultado de pruebas funcionales: 11 de 11 casos de prueba documentados fueron aprobados.**

### Ejemplo de evaluación mediante inteligencia artificial

Una entrevista simulada de seis preguntas para el puesto de desarrollador web junior produjo los siguientes resultados:

| Métrica de evaluación | Resultado |
| :--- | :---: |
| Puntuación general | 58/100 |
| Claridad | 6.0/10 |
| Estructura | 5.0/10 |
| Relevancia | 6.2/10 |

La retroalimentación generada fue revisada por el equipo de desarrollo para verificar su coherencia con las respuestas del candidato, las repreguntas contextuales y las puntuaciones individuales.

Estos resultados demuestran el comportamiento del prototipo dentro de un entorno de pruebas controlado. No representan una validación independiente de la precisión de las evaluaciones de inteligencia artificial ni de los resultados de procesos de contratación reales.

## Desafíos técnicos y soluciones

| Desafío | Solución implementada |
| :--- | :--- |
| Restricciones de acceso a la API de inteligencia artificial | Configuración de un proyecto de Google AI elegible y sus credenciales de API. |
| Límites de solicitudes de inteligencia artificial | Selección configurable del modelo y combinación de evaluación y generación de preguntas. |
| Compatibilidad con Windows | Ajustes en las versiones de dependencias de SQLAlchemy. |
| Protección de credenciales de API | Configuración de variables de entorno, exclusiones mediante `.gitignore` y plantilla `.env.example`. |
| Coherencia conversacional | Incorporación de los turnos anteriores de entrevista en las solicitudes de inteligencia artificial. |
| Procesamiento de respuestas de IA | Salidas estructuradas en JSON y validación de datos en el backend. |

## Nivel de madurez tecnológica

El equipo de desarrollo evaluó Despega en el nivel de madurez tecnológica 4 (TRL 4).

La evaluación se realizó considerando:

- Identificación e integración de los principales componentes de software.
- Ejecución satisfactoria del flujo completo de entrevista.
- Pruebas funcionales en un entorno local controlado.
- Validación en dos computadoras.
- Identificación de limitaciones que afectan la escalabilidad futura.

Esta clasificación representa una evaluación académica del equipo y no una certificación externa.

## Créditos de desarrollo y del proyecto

| Colaborador | Responsabilidad |
| :--- | :--- |
| **Ramón Torres Barajas** | Desarrollo completo del software, arquitectura, frontend, backend, integración de inteligencia artificial, base de datos e integración del sistema. |
| Gabriela Huezo Vargas | Diseño del logotipo, identidad visual y desarrollo de marca. |
| Liliana Vargas Higareda | Elaboración del plan de negocios. |

## Entorno de ejecución

Despega opera actualmente en un entorno de desarrollo local.

| Componente | Tecnología | Entorno |
| :--- | :--- | :--- |
| Frontend web | React y Vite | Local — Puerto 5173 |
| API REST del backend | Python y FastAPI | Local — Puerto 8000 |
| Base de datos | SQLite | Persistencia local |
| Inteligencia artificial | Google Gemini API | Servicio externo en la nube |
| Interacción mediante voz | Web Speech API | Navegador web |

**Estado del despliegue:** Prototipo funcional local — Sin despliegue público.

La aplicación no ha sido sometida a pruebas dentro de un entorno desplegado públicamente.

## Limitaciones actuales y desarrollo futuro

El prototipo actual presenta las siguientes limitaciones:

- Ausencia de cuentas individuales de usuario y autenticación.
- Historial de entrevistas compartido dentro de la instalación local.
- Dependencia de la disponibilidad y los límites de uso del proveedor externo de inteligencia artificial.
- Compatibilidad limitada de navegadores para el reconocimiento de voz.
- Ausencia de análisis de comunicación no verbal mediante cámara.
- Ausencia de un despliegue público en producción.

Las posibles mejoras futuras incluyen:

- Autenticación de usuarios e historiales individuales de entrevistas.
- Despliegue en la nube.
- Validación con personas externas al equipo que buscan empleo.
- Compatibilidad con navegadores adicionales.
- Mejoras en la interacción mediante voz.
- Análisis de comunicación no verbal.
- Mejoras en la confiabilidad de las evaluaciones mediante inteligencia artificial.

## Código fuente

El código fuente del proyecto se mantiene en el siguiente repositorio de GitHub:

| Repositorio | Descripción |
| :--- | :--- |
| [Despega](https://github.com/Torresszz/Despega) | Frontend web completo, backend en Python e integración de inteligencia artificial. |

El acceso al repositorio es administrado por el propietario del proyecto.

## Evidencia de contribuciones en GitHub

La implementación completa del software de Despega fue
desarrollada individualmente por Ramón Torres Barajas.

La siguiente evidencia documenta el commit inicial del
código fuente en el repositorio de GitHub del proyecto,
realizado el 11 de diciembre de 2026.

<details>
<summary><strong>Ver evidencia de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" alt="Historial de commits de Despega" width="900"/>
</p>

</details>

## Participación académica

Despega fue desarrollado como parte de la asignatura de Inteligencia Artificial de la carrera de Ingeniería en Sistemas Computacionales del Instituto Tecnológico de Colima (TecNM).

La documentación académica final está fechada el 13 de diciembre de 2026.

El siguiente documento contiene extractos seleccionados del informe académico original, incluyendo la portada institucional, la arquitectura del sistema, los resultados de las pruebas funcionales, la evaluación de madurez tecnológica y las conclusiones del proyecto.

- [Consultar evidencia de participación académica (PDF)](./assets/documentation/despega-project-participation.pdf)

La documentación académica completa no se publica en este portafolio para proteger la propiedad intelectual del equipo del proyecto.

## Documentación y evidencias

Esta sección del portafolio documenta la arquitectura del sistema, las funcionalidades implementadas, las técnicas de inteligencia artificial, las pruebas funcionales y las contribuciones técnicas individuales relacionadas con Despega.

### Evidencias disponibles

- Logotipo oficial e identidad visual de Despega.
- [Capturas de las interfaces](#capturas-de-la-aplicación).
- [Evidencias de contribuciones en GitHub](#evidencia-de-contribuciones-en-github).
- [Documentación de participación académica](#participación-académica).
- [Resultados de pruebas funcionales](#pruebas-y-validación).
- Diagramas de arquitectura y flujo de funcionamiento.
- Modelo conceptual de base de datos.
- Repositorio de código fuente.

## Propiedad intelectual

Despega fue desarrollado como un proyecto académico colaborativo con responsabilidades asignadas de manera independiente.

Esta sección del portafolio documenta mis contribuciones individuales de ingeniería de software y reconoce la autoría original de la identidad visual y del plan de negocios del proyecto.

Las credenciales de API, información confidencial y datos sensibles de los candidatos no se reproducen en este portafolio.

---

<div align="center">

**Despega · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
