
<div align="center">

# MapsCar

### Plataforma Colaborativa de Rendimiento de Combustible y Movilidad Inteligente

![Estado](https://img.shields.io/badge/Estado-Desplegado-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/Año-2026-64748B?style=flat-square)

[English](./README.md) | **Español**

[Regresar al portafolio](../../README.es.md)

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
| Rol principal | Responsable de arquitectura funcional |
| Plataformas | Web y empaquetado Android e iOS |
| Institución | Instituto Tecnológico de Colima |
| Propiedad del repositorio | Administrado por una integrante del equipo |

## Problemática y solución propuesta

Los conductores suelen seleccionar gasolineras considerando su ubicación, los precios anunciados o recomendaciones informales.

Sin embargo, estos factores no necesariamente proporcionan información suficiente sobre el rendimiento real del combustible.

MapsCar busca atender esta problemática mediante la centralización de información generada por los usuarios, considerando las características de sus vehículos, los registros de consumo y las evaluaciones de las estaciones de servicio.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Responsable de Arquitectura Funcional**

Mi responsabilidad principal consistió en la arquitectura funcional del sistema, procurando la organización de sus componentes y la coherencia entre sus módulos.

Mis responsabilidades asignadas incluyeron:

- Definición y supervisión de la arquitectura funcional.
- Organización de la estructura general del sistema.
- Supervisión de la coherencia entre los módulos.
- Colaboración con el equipo de desarrollo.
- Apoyo en la organización e integración de los componentes.

Estas responsabilidades se encuentran documentadas en la sección 3.4.3 del reporte académico oficial del proyecto.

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

## Demostración en producción

URL de despliegue: Pendiente de incorporar al portafolio.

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

Se incorporarán capturas y evidencias adicionales autorizadas dentro del portafolio.

## Propiedad intelectual

MapsCar fue desarrollado de manera colaborativa.

Esta sección del portafolio documenta mi participación profesional y técnica sin atribuirme la propiedad exclusiva del proyecto o de su código fuente.

No se reproduce información confidencial ni código fuente de acceso restringido.

---

<div align="center">

**MapsCar · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../README.es.md)

</div>
