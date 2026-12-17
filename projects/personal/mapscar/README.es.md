
<div align="center">

<img src="./assets/logo.webp" alt="Logo de MapsCar" width="100"/>

# MapsCar

### Plataforma colaborativa de rendimiento de combustible y movilidad inteligente

![Estado](https://img.shields.io/badge/Estado-Desplegado-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/A%C3%B1o-2026-64748B?style=flat-square)

[![Demostración en vivo](https://img.shields.io/badge/Demo_en_vivo-Visitar_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

MapsCar es una plataforma de software colaborativa diseñada para ayudar a los conductores de Colima, México, a tomar decisiones más informadas sobre dónde abastecerse de combustible.

La plataforma combina información geográfica, características de los vehículos, reseñas de la comunidad y registros de consumo de combustible para proporcionar información estructurada sobre las gasolineras y el rendimiento de combustible reportado.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Tipo de proyecto | Proyecto académico colaborativo |
| Año de desarrollo | 2026 |
| Estado | Desplegado |
| Tamaño del equipo | 3 desarrolladores |
| Rol principal | Desarrollador Full Stack y responsable de arquitectura funcional |
| Alojamiento del frontend | Railway |
| Alojamiento del backend | Railway |
| Plataformas | Web y empaquetado para Android e iOS |
| Institución | Instituto Tecnológico de Colima |
| Titularidad del repositorio | Administrado por un integrante del equipo |

## Problemática y solución propuesta

Los conductores suelen elegir gasolineras en función de su ubicación, los precios anunciados del combustible o recomendaciones informales.

Sin embargo, estos factores no necesariamente proporcionan información suficiente sobre el rendimiento real del combustible.

MapsCar aborda esta problemática centralizando la información generada por los usuarios y organizándola según las características de los vehículos, los registros de consumo de combustible y las evaluaciones de las gasolineras.


## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack y responsable de arquitectura funcional**

Contribuí al diseño, desarrollo, integración, seguridad y despliegue de MapsCar, siendo mi responsabilidad principal la arquitectura funcional del sistema.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Arquitectura funcional, organización de componentes e integración de módulos. |
| Autenticación | Desarrollo e integración de mecanismos de autenticación de usuarios y control de acceso. |
| Seguridad de software | Implementación de mecanismos de seguridad para proteger los servicios y datos de la aplicación. |
| Base de datos | Desarrollo y gestión de la base de datos relacional y su integración con el backend. |
| Frontend | Desarrollo e integración de interfaces de usuario funcionales. |
| Despliegue | Configuración y despliegue del frontend y backend en Railway. |

Mi responsabilidad asignada sobre la arquitectura funcional está documentada en el apartado 3.4.3 del reporte académico oficial del proyecto.

## Funcionalidades principales

### Autenticación y gestión de usuarios

- Registro y autenticación de usuarios.
- Inicio de sesión con Google.
- Autenticación de dos factores.
- Recuperación de contraseña.
- Verificación antibots.
- Control de acceso basado en roles.

### Gestión de vehículos

- Registro, edición y eliminación de vehículos.
- Catálogos de tipos, marcas, modelos y años de vehículos.
- Registros de rendimiento estimado de combustible.

### Gestión de gasolineras

- Mapa geográfico interactivo.
- Búsqueda e información de gasolineras.
- Calificaciones de gasolineras y reseñas de la comunidad.
- Evaluaciones asociadas a vehículos.

### Gestión del consumo de combustible

- Registros de cargas de combustible.
- Seguimiento mensual de gastos de combustible.
- Análisis del rendimiento de combustible.
- Modo conductor.
- Clasificación de gasolineras según la eficiencia económica reportada.

### Administración

- Gestión de usuarios.
- Gestión de gasolineras.
- Moderación de reseñas.
- Administración del catálogo vehicular.
- Funcionalidades exclusivas del administrador.

## Capturas de la aplicación

Las siguientes capturas muestran las principales interfaces
y funcionalidades de MapsCar.

### Autenticación y gestión de usuarios

<div align="center">

| Inicio de sesión | Registro de usuarios |
| :---: | :---: |
| <img src="./assets/screenshots/02-login.jpeg" width="220"/> | <img src="./assets/screenshots/03-register.jpeg" width="220"/> |

</div>

### Exploración de gasolineras y reseñas de la comunidad

<div align="center">

| Mapa interactivo | Detalles de gasolineras | Reseñas de la comunidad |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-gas-stations-map.jpeg" width="220"/> | <img src="./assets/screenshots/05-gas-station-details.jpeg" width="220"/> | <img src="./assets/screenshots/06-reviews.jpeg" width="220"/> |

</div>

### Gestión de vehículos y rendimiento de combustible

<div align="center">

| Gestión de vehículos | Eficiencia de combustible |
| :---: | :---: |
| <img src="./assets/screenshots/07-vehicles.jpeg" width="220"/> | <img src="./assets/screenshots/08-fuel-efficiency.jpeg" width="220"/> |

</div>

### Administración y asistente virtual

<div align="center">

| Panel administrativo | Interfaz del bot |
| :---: | :---: |
| <img src="./assets/screenshots/09-admin-dashboard.jpeg" width="220"/> | <img src="./assets/screenshots/10-bot-interface.jpeg" width="220"/> |

</div>

## Tecnologías utilizadas

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

### Base de datos y ORM

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

### Seguridad y herramientas de desarrollo

![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Turnstile-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

La plataforma sigue una arquitectura modular cliente-servidor con capas independientes de presentación, lógica de negocio y persistencia de datos.

```mermaid
flowchart TD
    WEB[Aplicación web - React]
    MOBILE[Aplicación móvil - Capacitor]
    API[API REST - Node.js y Express]
    AUTH[Autenticación y autorización]
    MODULES[Módulos de lógica de negocio]
    ORM[ORM Prisma]
    DB[(Base de datos MySQL)]
    MAPS[Leaflet / Teselas de mapas]
    SERVICES[Identidad de Google / SMTP / Turnstile]

    WEB --> API
    MOBILE --> API
    WEB --> MAPS
    MOBILE --> MAPS
    API --> AUTH
    API --> MODULES
    AUTH --> SERVICES
    MODULES --> ORM
    AUTH --> ORM
    ORM --> DB
```

## Implementación de seguridad

El sistema incorpora múltiples mecanismos de seguridad:

- Autenticación basada en JWT.
- Autorización basada en roles.
- Generación de hashes de contraseñas con bcrypt.
- Autenticación de dos factores.
- Cifrado AES de determinados datos sensibles.
- Verificación de integridad de reseñas mediante HMAC.
- Encabezados de seguridad HTTP mediante Helmet.
- Restricciones de intercambio de recursos de origen cruzado (CORS).
- Limitación de solicitudes en endpoints sensibles de autenticación.
- Protección antibots mediante Cloudflare Turnstile.
- Advertencia de concientización sobre Self-XSS.

## Pruebas y validación de software

El proceso de desarrollo siguió una metodología iterativa e incremental.

La validación interna incluyó:

- Pruebas funcionales.
- Pruebas de integración de la API.
- Validación del esquema de base de datos.
- Pruebas de autenticación y autorización.
- Pruebas de regresión de seguridad.
- Flujos funcionales de extremo a extremo.
- Pruebas de compatibilidad móvil.

La línea base de desarrollo documentada incluye 21 requerimientos funcionales implementados y una base de datos relacional compuesta por 16 tablas.

La validación con usuarios externos permanece como un área pendiente de evaluación adicional.

## Equipo de desarrollo

| Integrante | Responsabilidad principal |
| :--- | :--- |
| **Ramón Torres Barajas** | Arquitectura funcional y organización del sistema |
| Gabriela Huezo Vargas | Frontend, backend e integración de interfaces |
| Liliana Vargas Higareda | Frontend, backend, UI/UX y validación en campo |


## Demostración en vivo y despliegue

MapsCar se encuentra desplegado y accesible en línea.

[![Demostración en vivo](https://img.shields.io/badge/Demo_en_vivo-Visitar_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

### Infraestructura de despliegue

| Componente | Plataforma de alojamiento |
| :--- | :--- |
| Frontend | Railway |
| API REST del backend | Railway |

![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

**URL de producción:** https://mapscar.up.railway.app/

## Código fuente

- [MapsCar — Repositorio original](https://github.com/LilianaVH/MapsCar)

El repositorio original contiene los siguientes componentes de la aplicación:

- `mapscar-web`: Cliente web y móvil.
- `mapscar-api`: API REST del backend.

El acceso al repositorio es administrado por el equipo original del proyecto.

## Documentación y evidencias del proyecto

Las siguientes evidencias respaldan mis contribuciones técnicas y participación académica en el proyecto MapsCar.

- [Capturas de la aplicación](#capturas-de-la-aplicación)
- [Evidencia de contribuciones en GitHub](#evidencia-de-contribuciones-en-github)
- [Participación en el proyecto académico](#participación-en-el-proyecto-académico)

### Evidencia de contribuciones en GitHub

Las siguientes evidencias documentan mis contribuciones individuales
a MapsCar mediante el historial de commits del proyecto en GitHub.

Estas contribuciones incluyen mejoras de seguridad, compatibilidad
móvil, diseño responsivo, ajustes de despliegue
e integración colaborativa de código.

<details>
<summary><strong>Ver historial de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.webp" width="900"/>
  <img src="./assets/contributions/02-commit-history.webp" width="900"/>
  <img src="./assets/contributions/03-commit-history.webp" width="900"/>
</p>

</details>

### Participación en el proyecto académico

MapsCar fue desarrollado como parte de la asignatura de Proyecto
de Innovación Digital de la carrera de Ingeniería en Sistemas Computacionales
del Instituto Tecnológico de Colima (TecNM).

**Reporte académico oficial:** MapsCar — Proyecto Final (2026).

El reporte documenta la definición del proyecto, las responsabilidades
asignadas al equipo, los requerimientos funcionales, la arquitectura de software,
la implementación, las pruebas y los resultados técnicos.

El siguiente documento contiene extractos seleccionados del
reporte académico original del proyecto, incluyendo la
portada institucional, el resumen del proyecto y las responsabilidades
individuales de desarrollo.

- [Consultar evidencia de participación en el proyecto académico (PDF)](./assets/documentation/mapscar-project-participation.pdf)

La documentación académica completa permanece privada
para proteger la propiedad intelectual del equipo de desarrollo.

## Propiedad intelectual

MapsCar es un proyecto de software colaborativo.

Este portafolio documenta mis contribuciones técnicas sin atribuirme la propiedad exclusiva del proyecto ni de su código fuente.

La información confidencial y el código fuente de acceso restringido no se reproducen sin autorización.

---

<div align="center">

**MapsCar · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
