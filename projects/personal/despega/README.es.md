
<div align="center">

<img src="./assets/logo.png" alt="Logotipo de Despega" width="220"/>

# Despega

### Plataforma de simulación de entrevistas laborales y preparación profesional impulsada por IA

![Estado](https://img.shields.io/badge/Estado-Prototipo_funcional-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/A%C3%B1o-2026-64748B?style=flat-square)
![Categoría](https://img.shields.io/badge/Categor%C3%ADa-Inteligencia_artificial-7C3AED?style=flat-square)
![TRL](https://img.shields.io/badge/Madurez_tecnol%C3%B3gica-TRL_4-0891B2?style=flat-square)
![Despliegue](https://img.shields.io/badge/Despliegue-Local-64748B?style=flat-square)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

Despega es una plataforma web impulsada por inteligencia artificial diseñada para simular entrevistas laborales y ayudar a los candidatos a mejorar su comunicación profesional y desempeño en entrevistas.

La plataforma integra inteligencia artificial generativa, simulación contextual de entrevistas, interacción por voz, evaluación automatizada de respuestas y retroalimentación personalizada.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Tipo de proyecto | Proyecto académico colaborativo |
| Desarrollo de software | Individual |
| Categoría | Inteligencia artificial / CareerTech |
| Periodo de desarrollo | Diciembre de 2026 |
| Institución | Instituto Tecnológico de Colima (TecNM) |
| Asignatura | Inteligencia artificial |
| Rol principal | Desarrollador Full Stack e integrador de IA |
| Estado del desarrollo | Prototipo funcional |
| Madurez tecnológica | TRL 4 — Evaluación del equipo |
| Plataforma | Aplicación web |
| Estado del despliegue | Entorno local |
| Metodología de desarrollo | Design Thinking y desarrollo incremental |
| Proveedor de IA | Google Gemini API |
| Base de datos | SQLite |

## Problemática y solución propuesta

Las personas que buscan empleo suelen enfrentar dificultades durante los procesos de reclutamiento debido a su limitada experiencia en entrevistas, nerviosismo y retroalimentación insuficiente por parte de los empleadores.

Los métodos tradicionales de preparación para entrevistas pueden requerir ayuda de otras personas o acceso a servicios especializados de asesoría.

Despega aborda estos desafíos mediante una plataforma de simulación interactiva que genera preguntas personalizadas, evalúa las respuestas de los candidatos y proporciona recomendaciones estructuradas.

La plataforma permite practicar repetidamente, adaptar las entrevistas a oportunidades laborales específicas y monitorear el progreso a lo largo del tiempo.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack e integrador de IA**

Fui responsable de la implementación completa del software de Despega, desde el diseño inicial del sistema hasta la integración de inteligencia artificial y la validación funcional.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Diseño e implementación de una arquitectura cliente-servidor de tres capas. |
| Desarrollo frontend | Desarrollo de la interfaz web completa mediante React y Vite. |
| Desarrollo backend | Diseño e implementación de la API REST mediante Python y FastAPI. |
| Integración de IA | Integración de Google Gemini para la simulación de entrevistas y la evaluación automatizada. |
| Ingeniería de prompts | Diseño de instrucciones que definen el comportamiento del entrevistador, las reglas de conversación y los criterios de evaluación. |
| Gestión del contexto | Integración de perfiles de candidatos, currículums, descripciones de vacantes e historial de conversación en las solicitudes a la IA. |
| Salidas estructuradas | Procesamiento y validación de respuestas JSON generadas por IA. |
| Interacción por voz | Implementación del reconocimiento y la síntesis de voz mediante Web Speech API. |
| Procesamiento de documentos | Implementación de la extracción de texto de currículums en PDF mediante pypdf. |
| Base de datos | Diseño e implementación de la persistencia de entrevistas y respuestas mediante SQLite y SQLAlchemy. |
| Visualización de datos | Desarrollo de indicadores de puntuación, reportes de retroalimentación y gráficas históricas de progreso. |
| Gamificación | Implementación de componentes animados de lanzamiento y progreso de la entrevista. |
| Optimización de API | Consolidación de la evaluación de respuestas y la generación de la siguiente pregunta en una sola solicitud a la IA. |
| Integración del sistema | Integración del frontend, backend, base de datos y servicios externos de IA. |
| Pruebas | Pruebas funcionales, resolución de problemas y ajustes de compatibilidad. |
| Control de versiones | Gestión del código fuente mediante Git y GitHub. |

## Funcionalidades principales

### Entrevistador virtual impulsado por IA

- Generación personalizada de preguntas de entrevista.
- Puesto de trabajo y nivel de experiencia configurables.
- Categorías de entrevistas generales, conductuales y técnicas.
- Sesiones configurables de 3 a 12 preguntas.
- Preguntas de seguimiento adaptadas al contexto.
- Conservación del historial de conversación.

### Práctica de entrevistas por voz

- Lectura automática de preguntas mediante síntesis de voz.
- Transcripción de voz a texto de las respuestas del candidato.
- Interacción por voz en español de México.
- Transcripción de respuestas editable antes del envío.
- Interacción tradicional mediante texto.

### Evaluación automatizada de respuestas

Cada respuesta del candidato se evalúa mediante tres criterios:

| Criterio | Descripción | Puntuación |
| :--- | :--- | :---: |
| Claridad | Claridad con la que el candidato comunica una idea. | 1–10 |
| Estructura | Organización lógica y desarrollo de la respuesta. | 1–10 |
| Relevancia | Correspondencia con la pregunta de la entrevista y los requisitos del puesto. | 1–10 |

La plataforma también proporciona un comentario de retroalimentación individual para cada respuesta.

### Reportes de retroalimentación personalizada

Al finalizar cada entrevista, la plataforma genera:

- Puntuación general de desempeño de 0 a 100.
- Resumen del desempeño en la entrevista.
- Tres fortalezas identificadas.
- Tres áreas de mejora.
- Tres recomendaciones prácticas.
- Un ejemplo mejorado de la respuesta más débil.
- Detalles de evaluación de cada pregunta.

### Adaptación al currículum y descripción de la vacante

- Carga de currículum en PDF con un tamaño máximo de 5 MB.
- Extracción automática del texto del currículum.
- Información extraída editable.
- Descripción opcional de la vacante.
- Personalización de la entrevista según la experiencia del candidato y los requisitos del puesto.

### Seguimiento del progreso

- Historial de entrevistas completadas.
- Puntuación promedio de desempeño.
- Comparación entre la primera y la última entrevista completada.
- Gráficas históricas de desempeño.
- Promedios de evaluación por criterio.
- Acceso a reportes de entrevistas anteriores.

### Experiencia de entrevista gamificada

- Secuencia animada de lanzamiento de la entrevista.
- Indicador de progreso de la entrevista basado en un cohete.
- Representación visual de la finalización de la entrevista.
- Componentes interactivos alineados con la identidad de marca.

## Capturas de la aplicación

Las siguientes capturas muestran las principales interfaces
y capacidades funcionales del prototipo de Despega,
obtenidas durante su fase de desarrollo y pruebas locales.

### Inicio y configuración de la entrevista

| Página de inicio | Configuración de la entrevista |
| :---: | :---: |
| <img src="./assets/screenshots/01-home.png" alt="Página de inicio" width="450"/> | <img src="./assets/screenshots/02-interview-setup.png" alt="Configuración de la entrevista" width="450"/> |

### Simulación de entrevista con IA y retroalimentación

| Entrevista impulsada por IA | Reporte de retroalimentación personalizada |
| :---: | :---: |
| <img src="./assets/screenshots/03-interview-simulation.png" alt="Simulación de entrevista con IA" width="450"/> | <img src="./assets/screenshots/04-feedback-report.png" alt="Reporte de retroalimentación" width="450"/> |

### Evaluación de respuestas y seguimiento del progreso

| Evaluación detallada de respuestas | Panel de progreso |
| :---: | :---: |
| <img src="./assets/screenshots/05-answer-evaluation.png" alt="Evaluación de respuestas" width="450"/> | <img src="./assets/screenshots/06-progress-dashboard.png" alt="Panel de progreso" width="450"/> |

## Técnicas de inteligencia artificial

| Técnica | Aplicación |
| :--- | :--- |
| Modelos de lenguaje de gran tamaño (LLM) | Generación de preguntas de entrevista, evaluaciones de respuestas y reportes de retroalimentación. |
| Ingeniería de prompts | Definición del comportamiento del entrevistador e instrucciones de evaluación. |
| Personalización contextual | Integración de información del currículum, descripciones de vacantes y perfiles de candidatos. |
| Memoria conversacional | Conservación del contexto de conversación entre los turnos de la entrevista. |
| Evaluación basada en rúbricas | Asignación automatizada de puntuaciones mediante criterios de evaluación predefinidos. |
| Salidas estructuradas | Respuestas basadas en JSON para su procesamiento y visualización en la aplicación. |
| Conversión de voz a texto | Transcripción de las respuestas orales del candidato. |
| Conversión de texto a voz | Lectura automática de preguntas de entrevista. |
| Procesamiento de documentos | Extracción y preparación de la información del currículum. |
| Optimización de solicitudes a la API | Evaluación de respuestas y generación de la siguiente pregunta de forma combinada. |

Despega integra un modelo de lenguaje generativo existente en lugar de entrenar un modelo de IA propio.

Su sistema de evaluación está diseñado para la preparación de entrevistas y no constituye una herramienta validada de selección de personal o evaluación para el reclutamiento.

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
![Ingeniería de prompts](https://img.shields.io/badge/Prompt_Engineering-7C3AED?style=flat-square)

### Base de datos y persistencia

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

### Herramientas de desarrollo

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

Despega sigue una arquitectura cliente-servidor de tres capas que separa la presentación, la lógica de aplicación y la persistencia de datos, integrando servicios externos de inteligencia artificial mediante el backend.

```mermaid
flowchart TD
    USER["Candidato"]

    FRONTEND["Frontend web - React y Vite"]

    SPEECH["Web Speech API"]
    VISUAL["Componentes SVG y CSS"]

    BACKEND["API REST - FastAPI y Python"]

    PROMPTS["Lógica de entrevista e ingeniería de prompts"]
    PDF["Procesamiento de PDF - pypdf"]
    VALIDATION["Validación de datos - Pydantic"]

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

## Flujo de funcionamiento de la aplicación

1. El candidato configura el puesto de trabajo, nivel de experiencia, categoría de entrevista y número de preguntas.
2. De manera opcional, se puede proporcionar un currículum y una descripción de la vacante.
3. El backend prepara instrucciones contextuales para el modelo de IA.
4. Gemini genera la pregunta inicial de la entrevista.
5. El candidato responde mediante texto o voz.
6. Gemini evalúa la respuesta y genera la siguiente pregunta.
7. Los resultados de la evaluación y los turnos de conversación se almacenan en la base de datos.
8. El proceso continúa hasta completar el número de preguntas configurado.
9. Gemini genera un reporte final de retroalimentación personalizada.
10. La entrevista completada se agrega al historial de progreso.

```mermaid
flowchart TD
    START["Configuración de la entrevista"]
    CONTEXT["Contexto y currículum del candidato"]
    QUESTION["Pregunta generada por IA"]
    ANSWER["Respuesta del candidato"]
    EVALUATION["Evaluación de IA"]
    SAVE["Guardar turno de entrevista"]
    CHECK{"¿Entrevista completada?"}
    NEXT["Siguiente pregunta"]
    REPORT["Reporte final de retroalimentación"]
    PROGRESS["Panel de progreso"]

    START --> CONTEXT
    CONTEXT --> QUESTION
    QUESTION --> ANSWER
    ANSWER --> EVALUATION
    EVALUATION --> SAVE
    SAVE --> CHECK
    CHECK -->|No| NEXT
    NEXT --> QUESTION
    CHECK -->|Sí| REPORT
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

El prototipo funcional fue probado localmente en dos computadoras con Windows mediante Google Chrome y Microsoft Edge.

### Resultados de pruebas funcionales

| ID | Prueba | Resultado |
| :--- | :--- | :---: |
| PF-01 | Navegación entre interfaces de la aplicación | Aprobada |
| PF-02 | Configuración e inicialización de la entrevista | Aprobada |
| PF-03 | Carga de currículum en PDF y extracción de texto | Aprobada |
| PF-04 | Lectura de preguntas mediante síntesis de voz | Aprobada |
| PF-05 | Transcripción de respuestas por voz | Aprobada |
| PF-06 | Evaluación automatizada de respuestas | Aprobada |
| PF-07 | Preguntas de seguimiento adaptadas al contexto | Aprobada |
| PF-08 | Visualización del progreso mediante un cohete | Aprobada |
| PF-09 | Generación del reporte final de retroalimentación | Aprobada |
| PF-10 | Múltiples sesiones de entrevista y seguimiento del progreso | Aprobada |
| PF-11 | Instalación en una segunda computadora | Aprobada |

**Resultado de pruebas funcionales: 11 de 11 casos de prueba documentados aprobados.**

### Ejemplo de evaluación con IA

Una entrevista simulada de seis preguntas para un puesto de desarrollador web junior produjo los siguientes resultados:

| Métrica de evaluación | Resultado |
| :--- | :---: |
| Puntuación general | 58/100 |
| Claridad | 6.0/10 |
| Estructura | 5.0/10 |
| Relevancia | 6.2/10 |

La retroalimentación generada fue revisada por el equipo de desarrollo para comprobar su coherencia con las respuestas del candidato, las preguntas de seguimiento contextuales y las puntuaciones individuales.

Estos resultados demuestran el comportamiento del prototipo en un entorno de pruebas controlado. No representan una validación independiente de la precisión de las evaluaciones de IA ni de resultados reales de reclutamiento.

## Desafíos técnicos y soluciones

| Desafío | Solución implementada |
| :--- | :--- |
| Restricciones de acceso a la API de IA | Configuración de un proyecto de Google AI elegible y de las credenciales de API. |
| Límites de solicitudes a la IA | Selección configurable del modelo y combinación de la evaluación con la generación de preguntas. |
| Compatibilidad con Windows | Ajustes de versiones de dependencias para SQLAlchemy. |
| Protección de credenciales de API | Configuración de variables de entorno, exclusiones en `.gitignore` y plantilla `.env.example`. |
| Coherencia conversacional | Inclusión de turnos anteriores de entrevista en las solicitudes a la IA. |
| Procesamiento de respuestas de IA | Salida JSON estructurada y validación de datos en el backend. |

## Nivel de madurez tecnológica

El equipo de desarrollo evaluó a Despega en el nivel de madurez tecnológica 4 (TRL 4).

La evaluación se basó en:

- Identificación e integración de los principales componentes de software.
- Ejecución exitosa del flujo completo de entrevista.
- Pruebas funcionales en un entorno local controlado.
- Validación en dos computadoras.
- Identificación de limitaciones que afectan la escalabilidad futura.

Esta clasificación representa la evaluación académica del equipo, no una certificación externa.

## Créditos de desarrollo y del proyecto

| Colaborador | Responsabilidad |
| :--- | :--- |
| **Ramón Torres Barajas** | Desarrollo completo del software y autoría técnica. |
| Gabriela Huezo Vargas | Diseño del logotipo, identidad visual y desarrollo de marca. |
| Liliana Vargas Higareda | Elaboración del plan de negocios. |

## Entorno de ejecución

| Componente | Tecnología | Entorno |
| :--- | :--- | :--- |
| Frontend web | React y Vite | Local — Puerto 5173 |
| API REST del backend | Python y FastAPI | Local — Puerto 8000 |
| Base de datos | SQLite | Persistencia local |
| Inteligencia artificial | Google Gemini API | Servicio externo en la nube |
| Interacción por voz | Web Speech API | Basado en el navegador |

**Estado del despliegue:** Prototipo funcional local — Sin despliegue público.

La aplicación no ha sido sometida a pruebas en un entorno de despliegue público.

## Limitaciones actuales y desarrollo futuro

El prototipo actual presenta las siguientes limitaciones:

- Sin cuentas de usuario individuales ni autenticación.
- El historial de entrevistas se comparte dentro de la instalación local.
- Dependencia de la disponibilidad y los límites de uso del proveedor externo de IA.
- Compatibilidad limitada de navegadores para el reconocimiento de voz.
- Sin análisis de comunicación no verbal mediante cámara.
- Sin despliegue público en producción.

Las posibles mejoras futuras incluyen:

- Autenticación de usuarios e historiales individuales de entrevistas.
- Despliegue en la nube.
- Validación con personas externas que buscan empleo.
- Mayor compatibilidad con navegadores.
- Mejora de la interacción por voz.
- Análisis de comunicación no verbal.
- Mejoras en la confiabilidad de las evaluaciones de IA.

## Código fuente

El código fuente del proyecto se mantiene en el siguiente repositorio de GitHub:

| Repositorio | Descripción |
| :--- | :--- |
| [Despega](https://github.com/Torresszz/Despega) | Frontend web completo, backend en Python e integración de inteligencia artificial. |

El acceso al repositorio es administrado por el propietario del proyecto.

## Evidencias de contribuciones en GitHub

La siguiente evidencia documenta mi commit inicial de código fuente
en el repositorio de GitHub de Despega el 11 de diciembre de 2026.

<details>
<summary><strong>Ver evidencias de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" alt="Historial de commits de Despega en GitHub" width="900"/>
</p>

</details>

## Participación académica

Despega fue desarrollado como parte de la asignatura de Inteligencia Artificial de la carrera de Ingeniería en Sistemas Computacionales del Instituto Tecnológico de Colima (TecNM).

La documentación académica final está fechada el 13 de diciembre de 2026.

El siguiente documento contiene extractos seleccionados del reporte académico original del proyecto, incluyendo la portada institucional, la arquitectura del sistema, los resultados de las pruebas funcionales, la evaluación de madurez tecnológica y las conclusiones del proyecto.

- [Consultar evidencia de participación académica (PDF)](./assets/documentation/despega-project-participation.pdf)

La documentación académica completa permanece sin publicar en este portafolio para proteger la propiedad intelectual del equipo del proyecto.

## Documentación y evidencias del proyecto

La siguiente documentación respalda el desarrollo técnico
y la participación académica de Despega.

### Evidencias disponibles

- Logotipo oficial e identidad visual de Despega.
- [Capturas de la aplicación](#capturas-de-la-aplicación).
- [Evidencias de contribuciones en GitHub](#evidencias-de-contribuciones-en-github).
- [Documentación de participación académica](#participación-académica).
- [Técnicas de inteligencia artificial](#técnicas-de-inteligencia-artificial).
- [Resultados de pruebas funcionales](#pruebas-y-validación).
- [Arquitectura del sistema](#arquitectura-del-sistema).
- [Flujo de funcionamiento de la aplicación](#flujo-de-funcionamiento-de-la-aplicación).
- [Modelo conceptual de datos](#modelo-de-datos).
- [Evaluación de madurez tecnológica](#nivel-de-madurez-tecnológica).
- [Repositorio de código fuente](#código-fuente).

## Propiedad intelectual

Despega es un proyecto académico colaborativo con responsabilidades asignadas individualmente en desarrollo de software, identidad visual y planificación de negocios.

Este portafolio reconoce las contribuciones correspondientes de cada integrante del equipo.

Las credenciales de API, la información confidencial y los datos sensibles de los candidatos no se reproducen en este portafolio.

---

<div align="center">

**Despega · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
