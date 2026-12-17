
<div align="center">

<img src="./assets/logo.webp" alt="Logo de MapsCar" width="100"/>

# MapsCar

### Plataforma Colaborativa de Rendimiento de Combustible y Movilidad Inteligente

![Estado](https://img.shields.io/badge/Estado-Desplegado-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/Año-2026-64748B?style=flat-square)

[![Demostración](https://img.shields.io/badge/Demostración-Visitar_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

[English](./README.md) | **Español**

[Regresar al portafolio](../../../README.es.md)

</div>

---

## Descripción general

MapsCar es una plataforma colaborativa de software diseñada para ayudar a los conductores del estado de Colima, México, a tomar decisiones más informadas al momento de seleccionar una estación de servicio.

La plataforma integra información geográfica, características de los vehículos, evaluaciones de la comunidad y registros de consumo para proporcionar información organizada sobre gasolineras y rendimiento de combustible reportado por los usuarios.

El proyecto fue desarrollado como parte de una iniciativa de Innovación Digital en el Instituto Tecnológico de Colima, perteneciente al Tecnológico Nacional de México.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Tipo de proyecto | Proyecto académico colaborativo |
| Año de desarrollo | 2026 |
| Estado | Desplegado |
| Equipo | 3 desarrolladores |
| Rol principal | Desarrollador Full Stack y responsable de arquitectura funcional |
| Alojamiento frontend | Railway |
| Alojamiento backend | Railway |
| Plataformas | Web y empaquetado Android e iOS |
| Institución | Instituto Tecnológico de Colima |
| Propiedad del repositorio | Administrado por una integrante del equipo |

## Problemática y solución propuesta

Los conductores suelen seleccionar gasolineras considerando su ubicación, los precios anunciados o recomendaciones informales.

Sin embargo, estos factores no necesariamente proporcionan información suficiente sobre el rendimiento real del combustible.

MapsCar busca atender esta problemática mediante la centralización de información generada por los usuarios, considerando las características de sus vehículos, los registros de consumo y las evaluaciones de las estaciones de servicio.


## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack y Responsable de Arquitectura Funcional**

Participé en el diseño, desarrollo, integración, seguridad y despliegue de MapsCar, teniendo como responsabilidad principal la arquitectura funcional del sistema.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Arquitectura funcional, organización de componentes e integración de módulos. |
| Autenticación | Desarrollo e integración de mecanismos de autenticación y control de acceso. |
| Seguridad informática | Implementación de mecanismos de seguridad para proteger los servicios y datos de la aplicación. |
| Base de datos | Desarrollo y gestión de la base de datos relacional e integración con el backend. |
| Frontend | Desarrollo e integración de interfaces de usuario funcionales. |
| Despliegue | Configuración y despliegue del frontend y backend mediante Railway. |

Mis responsabilidades abarcaron diferentes capas de la aplicación, desde la persistencia de datos y la lógica de negocio hasta las interfaces de usuario y el despliegue.

Mi responsabilidad asignada sobre la arquitectura funcional se encuentra documentada en la sección 3.4.3 del reporte académico oficial del proyecto.

## Funcionalidades principales

### Autenticación y gestión de usuarios

- Registro e inicio de sesión.
- Inicio de sesión mediante Google.
- Autenticación de dos factores.
- Recuperación de contraseña.
- Verificación contra bots.
- Control de acceso mediante roles.

### Gestión de vehículos

- Registro, edición y eliminación de vehículos.
- Catálogos de tipos, marcas, modelos y años.
- Registro de rendimiento estimado de combustible.

### Gestión de gasolineras

- Mapa geográfico interactivo.
- Búsqueda y consulta de estaciones.
- Calificaciones y reseñas de usuarios.
- Evaluaciones asociadas a vehículos.

### Gestión del consumo de combustible

- Registro de cargas de combustible.
- Seguimiento de gastos mensuales.
- Análisis del rendimiento.
- Modo Conductor.
- Ranking de gasolineras según el costo y rendimiento reportados.

### Administración

- Gestión de usuarios.
- Administración de gasolineras.
- Moderación de reseñas.
- Administración de catálogos vehiculares.
- Funcionalidades exclusivas para administradores.

## Capturas de la aplicación

Las siguientes capturas presentan las principales interfaces
y capacidades funcionales de MapsCar.

### Autenticación y gestión de usuarios

<div align="center">

| Inicio de sesión | Registro de usuarios |
| :---: | :---: |
| <img src="./assets/screenshots/02-login.jpeg" width="220"/> | <img src="./assets/screenshots/03-register.jpeg" width="220"/> |

</div>

### Exploración de gasolineras y reseñas

<div align="center">

| Mapa interactivo | Detalles de gasolineras | Reseñas de usuarios |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-gas-stations-map.jpeg" width="220"/> | <img src="./assets/screenshots/05-gas-station-details.jpeg" width="220"/> | <img src="./assets/screenshots/06-reviews.jpeg" width="220"/> |

</div>

### Gestión vehicular y rendimiento de combustible

<div align="center">

| Gestión de vehículos | Rendimiento de combustible |
| :---: | :---: |
| <img src="./assets/screenshots/07-vehicles.jpeg" width="220"/> | <img src="./assets/screenshots/08-fuel-efficiency.jpeg" width="220"/> |

</div>

### Administración y asistente virtual

<div align="center">

| Panel de administración | Interfaz del bot |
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

### Seguridad y herramientas

![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Turnstile-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

La plataforma utiliza una arquitectura modular cliente-servidor, separando las capas de presentación, lógica de negocio y persistencia de datos.

```mermaid
flowchart TD
    WEB[Aplicacion Web - React]
    MOBILE[Aplicacion Movil - Capacitor]
    API[API REST - Node.js y Express]
    AUTH[Autenticacion y Autorizacion]
    MODULES[Modulos de Negocio]
    ORM[Prisma ORM]
    DB[(Base de Datos MySQL)]
    MAPS[Leaflet / Mosaicos Cartograficos]
    SERVICES[Google Identity / SMTP / Turnstile]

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

El sistema incorpora diferentes mecanismos de seguridad:

- Autenticación mediante JWT.
- Autorización basada en roles.
- Hash de contraseñas mediante bcrypt.
- Autenticación de dos factores.
- Cifrado AES de información sensible seleccionada.
- Verificación de integridad de reseñas mediante HMAC.
- Encabezados de seguridad HTTP mediante Helmet.
- Restricciones de CORS.
- Limitación de solicitudes en endpoints sensibles.
- Protección contra bots mediante Cloudflare Turnstile.
- Advertencia de seguridad contra Self-XSS.

## Pruebas y validación del software

El desarrollo se realizó mediante una metodología iterativa e incremental.

La validación interna incluyó:

- Pruebas funcionales.
- Pruebas de integración de la API.
- Validación del esquema de base de datos.
- Pruebas de autenticación y autorización.
- Pruebas de regresión de seguridad.
- Recorridos funcionales de extremo a extremo.
- Pruebas de compatibilidad móvil.

La línea base documentada incluye 21 requisitos funcionales implementados y una base de datos relacional compuesta por 16 tablas.

La validación con usuarios externos permanece como un área de evaluación futura.

## Equipo de desarrollo

| Integrante | Responsabilidad principal |
| :--- | :--- |
| **Ramón Torres Barajas** | Arquitectura funcional y organización del sistema |
| Gabriela Huezo Vargas | Frontend, backend e integración de interfaces |
| Liliana Vargas Higareda | Frontend, backend, UI/UX y validación de campos |


## Demostración en producción y despliegue

MapsCar se encuentra desplegado y disponible en línea.

[![Demostración](https://img.shields.io/badge/Demostración-Visitar_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

### Infraestructura de despliegue

| Componente | Plataforma de alojamiento |
| :--- | :--- |
| Frontend | Railway |
| API REST del backend | Railway |

![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

**URL de producción:** https://mapscar.up.railway.app/

## Código fuente

- [MapsCar — Repositorio original](https://github.com/LilianaVH/MapsCar)

El repositorio original contiene los siguientes componentes:

- `mapscar-web`: Cliente web y móvil.
- `mapscar-api`: API REST del backend.

El acceso al repositorio es administrado por el equipo original del proyecto.

## Documentación y evidencias

Mi participación se encuentra documentada en el reporte académico oficial:

**MapsCar — Proyecto Final (2026)**

Instituto Tecnológico de Colima.

El reporte contiene la definición del proyecto, responsabilidades del equipo, requisitos, arquitectura, implementación, pruebas y resultados técnicos.

Las capturas de las interfaces se encuentran disponibles en la sección [Capturas de la aplicación](#capturas-de-la-aplicación). Posteriormente se incorporarán evidencias técnicas y documentales adicionales autorizadas.

### Evidencia de contribuciones en GitHub

Las siguientes evidencias documentan mis contribuciones
individuales a MapsCar mediante el historial de commits
del repositorio del proyecto.

Estas contribuciones incluyen mejoras de seguridad,
compatibilidad móvil, diseño adaptable, ajustes de
despliegue e integración colaborativa de código.

<details>
<summary><strong>Ver historial de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.webp" width="900"/>
  <img src="./assets/contributions/02-commit-history.webp" width="900"/>
  <img src="./assets/contributions/03-commit-history.webp" width="900"/>
</p>

</details>

### Evidencia de participación académica

MapsCar fue desarrollado como parte de la asignatura
Proyecto de Innovación Digital de la carrera de Ingeniería
en Sistemas Computacionales del Instituto Tecnológico
de Colima (TecNM).

El siguiente documento contiene extractos seleccionados
del proyecto académico original, incluyendo la portada
institucional, el resumen en inglés y las responsabilidades
individuales dentro del desarrollo.

- [Consultar evidencia de participación académica (PDF)](./assets/documentation/mapscar-project-participation.pdf)

La documentación académica completa se mantiene privada
para proteger la propiedad intelectual del equipo de desarrollo.

## Propiedad intelectual

MapsCar fue desarrollado de manera colaborativa.

Esta sección del portafolio documenta mi participación profesional y técnica sin atribuirme la propiedad exclusiva del proyecto o de su código fuente.

No se reproduce información confidencial ni código fuente de acceso restringido.

---

<div align="center">

**MapsCar · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
