
<div align="center">

<img src="./assets/logo.png" alt="Uver RouteMate Logo" width="220"/>

# Uver (RouteMate)

### Plataforma de movilidad y viajes compartidos

![Estado](https://img.shields.io/badge/Estado-Funcional-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Individual-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/Año-2026-64748B?style=flat-square)
![Categoría](https://img.shields.io/badge/Categoría-MobilityTech-0891B2?style=flat-square)
![Despliegue](https://img.shields.io/badge/Despliegue-Actualmente_inactivo-64748B?style=flat-square)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

Uver (RouteMate) es una plataforma de movilidad compartida diseñada para conectar conductores que cuentan con espacios disponibles en sus vehículos con pasajeros que necesitan trasladarse hacia destinos similares.

La aplicación fue desarrollada para atender las problemáticas de movilidad en el estado de Colima, México, proporcionando una alternativa a los servicios tradicionales de transporte mediante la coordinación de viajes compartidos.

La plataforma integra geolocalización, mapas interactivos, publicación de viajes, solicitudes de pasajeros, gestión de reservas de asientos y un panel administrativo.

El proyecto combina conceptos de plataformas de viajes compartidos y servicios de transporte orientados a conductores dentro de un ecosistema digital unificado.

Uver fue desarrollado entre mayo y junio de 2026 como proyecto académico de desarrollo de software. La interfaz de la aplicación utiliza la marca RouteMate, mientras que el repositorio de código fuente conserva el nombre original del proyecto, Uver.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Nombre del proyecto | Uver (RouteMate) |
| Tipo de proyecto | Proyecto académico individual |
| Categoría | MobilityTech / Movilidad compartida |
| Periodo de desarrollo | Mayo – Junio de 2026 |
| Rol principal | Desarrollador Full Stack y móvil |
| Desarrollo de software | Individual |
| Estado del desarrollo | Aplicación funcional |
| Estado del despliegue | Anteriormente desplegado, actualmente inactivo |
| Región objetivo | Colima, México |
| Roles de usuario | Conductor, pasajero y administrador |
| Frontend | Flutter y Dart |
| Backend | Node.js |
| Persistencia de datos | Almacenamiento clave-valor basado en Redis |
| Infraestructura en la nube | Vercel |
| Propiedad del repositorio | Personal |

## Problemática y solución propuesta

Muchas personas que cuentan con vehículos particulares realizan trayectos diarios con espacios disponibles para pasajeros, mientras que otras necesitan trasladarse hacia destinos similares y enfrentan costos elevados de transporte o alternativas de movilidad limitadas.

Estas circunstancias representan una oportunidad para mejorar el aprovechamiento de la capacidad vehicular y facilitar la coordinación de los traslados.

Uver aborda esta problemática mediante una plataforma digital que permite a los conductores publicar viajes disponibles y a los pasajeros encontrar oportunidades de transporte de acuerdo con sus necesidades de traslado.

La solución propuesta busca:

- Conectar conductores y pasajeros con destinos similares.
- Facilitar la búsqueda de viajes mediante geolocalización y mapas interactivos.
- Permitir la distribución de los gastos de transporte.
- Mejorar el aprovechamiento de la capacidad disponible de los vehículos.
- Simplificar la coordinación entre conductores y pasajeros.
- Proporcionar herramientas administrativas para gestionar la plataforma.

La plataforma fue concebida como una alternativa de movilidad compartida, en lugar de un servicio convencional de taxi bajo demanda.

La reducción de los costos de transporte, el tráfico y el impacto ambiental representa beneficios esperados de la solución propuesta, los cuales no fueron medidos de manera independiente.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack y móvil**

Fui responsable del desarrollo completo del software de Uver, incluyendo la arquitectura de la aplicación, desarrollo frontend, implementación del backend, persistencia de datos, integración de geolocalización, funcionalidades administrativas y despliegue en la nube.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Diseño y organización de la aplicación y sus servicios complementarios. |
| Desarrollo móvil | Desarrollo de la aplicación Flutter mediante Dart. |
| Desarrollo web | Implementación del panel administrativo web. |
| Desarrollo backend | Desarrollo e integración de servicios de API mediante Node.js. |
| Persistencia de datos | Integración de almacenamiento clave-valor basado en Redis. |
| Gestión de usuarios | Implementación del registro y administración de cuentas de conductores y pasajeros. |
| Autenticación | Desarrollo de las funcionalidades de inicio de sesión y gestión de sesiones. |
| Funcionalidades basadas en roles | Implementación de flujos diferenciados para conductores, pasajeros y administradores. |
| Geolocalización | Integración de posicionamiento geográfico y gestión de coordenadas. |
| Integración de mapas | Implementación de la exploración de viajes mediante mapas interactivos. |
| Gestión de viajes | Desarrollo de funcionalidades de publicación, búsqueda y administración de viajes. |
| Flujo de reservas | Implementación de solicitudes de pasajeros y procesos de aceptación o rechazo por parte del conductor. |
| Gestión documental | Implementación de interfaces para la entrega de documentación durante el registro de cuentas. |
| Administración | Desarrollo de la gestión de usuarios, conductores, pasajeros y monitoreo de viajes activos. |
| Despliegue en la nube | Configuración y despliegue de la aplicación mediante Vercel y sus servicios de datos asociados. |
| Control de versiones | Gestión del código fuente mediante Git y GitHub. |

Todo el desarrollo de software fue realizado individualmente.

## Funcionalidades principales

### Autenticación y gestión de cuentas

- Registro e inicio de sesión de usuarios.
- Registro de cuentas de conductores y pasajeros.
- Selección de rol durante el registro.
- Gestión de información personal.
- Gestión de sesiones.
- Navegación hacia el perfil de usuario.
- Inicio de sesión administrativo.

### Aplicación para pasajeros

La interfaz del pasajero permite descubrir oportunidades de transporte disponibles y solicitar asientos en los viajes publicados.

Sus principales capacidades incluyen:

- Consulta de viajes disponibles.
- Filtrado de viajes por origen y destino.
- Exploración mediante mapas interactivos.
- Visualización de información de los viajes.
- Consulta de horarios de salida.
- Consulta de asientos disponibles.
- Visualización de la duración estimada del viaje.
- Consulta del costo de transporte.
- Solicitudes de reserva de asientos.
- Gestión de solicitudes del pasajero.

### Aplicación para conductores

La interfaz del conductor permite a los propietarios de vehículos publicar viajes y gestionar las solicitudes de pasajeros.

Sus principales capacidades incluyen:

- Registro de cuentas de conductores.
- Entrega de documentación requerida.
- Publicación de viajes.
- Selección del lugar de origen.
- Selección del punto de encuentro mediante mapas.
- Configuración del destino.
- Configuración del horario de salida.
- Configuración de la duración estimada del viaje.
- Configuración de la cuota de transporte.
- Configuración de la capacidad vehicular.
- Gestión de viajes publicados.
- Consulta de solicitudes de pasajeros.
- Aceptación o rechazo de solicitudes.
- Seguimiento de pasajeros confirmados.

### Flujo de reserva de viajes

La plataforma proporciona un proceso coordinado de reservas entre pasajeros y conductores.

1. El conductor publica un viaje con su destino, horario de salida, costo y asientos disponibles.
2. El pasajero encuentra el viaje mediante el listado de viajes disponibles o el mapa interactivo.
3. El pasajero envía una solicitud de reserva de asiento.
4. El conductor revisa la solicitud pendiente.
5. El conductor acepta o rechaza la solicitud.
6. El estado de la reserva se actualiza.
7. Los pasajeros confirmados se reflejan en la interfaz de gestión de viajes del conductor.

El flujo de reservas no incluye un sistema integrado de procesamiento de pagos electrónicos en la versión documentada.

### Geolocalización y mapas interactivos

- Gestión de ubicaciones geográficas.
- Visualización de mapas interactivos.
- Manejo de coordenadas geográficas.
- Exploración de viajes mediante mapas.
- Selección de lugares de origen y puntos de encuentro.
- Visualización de información de viajes mediante marcadores en el mapa.

### Documentación de registro

La aplicación incluye interfaces para la entrega de documentación de acuerdo con el rol seleccionado por el usuario.

| Documento | Pasajero | Conductor |
| :--- | :---: | :---: |
| Identificación oficial (INE) | Requerido | Requerido |
| Tarjeta de circulación o documentación vehicular | — | Requerido |
| Licencia de conducir | — | Requerido |

Estas interfaces permiten recopilar la documentación requerida durante el registro.

Las funcionalidades documentadas no constituyen una verificación independiente de identidad, validación automatizada de documentos ni certificación regulatoria.

### Panel administrativo

El panel administrativo proporciona acceso centralizado a las funcionalidades de gestión de la plataforma.

Sus principales capacidades incluyen:

- Autenticación administrativa.
- Resumen general de la plataforma.
- Estadísticas de conductores registrados.
- Estadísticas de pasajeros registrados.
- Consulta de usuarios registrados.
- Gestión de conductores.
- Gestión de pasajeros.
- Acceso a documentación entregada.
- Controles de eliminación de usuarios.
- Monitoreo de viajes activos.
- Visualización del origen, destino y capacidad de los viajes.

## Roles y responsabilidades de usuario

| Rol | Capacidades principales |
| :--- | :--- |
| Pasajero | Buscar viajes, explorar mapas, enviar solicitudes de reserva y gestionar información personal. |
| Conductor | Publicar viajes, configurar detalles de transporte, gestionar pasajeros y procesar solicitudes de reserva. |
| Administrador | Gestionar usuarios registrados, consultar documentación y monitorear viajes activos. |

La plataforma proporciona interfaces y flujos de funcionamiento diferenciados de acuerdo con las responsabilidades asociadas a cada rol.

## Capturas de la aplicación

Las siguientes capturas presentan las interfaces originales
y las funcionalidades implementadas de Uver (RouteMate)
durante su desarrollo académico.

### Autenticación y registro

| Inicio de sesión | Registro de pasajero | Registro de conductor |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/01-login.png" width="220"/> | <img src="./assets/screenshots/02-passenger-register.png" width="220"/> | <img src="./assets/screenshots/03-driver-register.png" width="220"/> |

### Aplicación del pasajero

| Pantalla principal | Viajes disponibles | Búsqueda de viajes |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-home.png" width="220"/> | <img src="./assets/screenshots/05-available-rides.png" width="220"/> | <img src="./assets/screenshots/06-ride-search.png" width="220"/> |

| Mapa interactivo | Reserva de asiento |
| :---: | :---: |
| <img src="./assets/screenshots/07-map-exploration.png" width="220"/> | <img src="./assets/screenshots/08-seat-reservation.png" width="220"/> |

### Aplicación del conductor

| Publicación de viajes | Gestión de solicitudes de pasajeros |
| :---: | :---: |
| <img src="./assets/screenshots/09-publish-ride.png" width="220"/> | <img src="./assets/screenshots/10-ride-requests.png" width="220"/> |

### Panel administrativo

#### Inicio de sesión administrativo

<p align="center">
  <img src="./assets/screenshots/11-admin-login.png" width="800"/>
</p>

#### Resumen general de la plataforma

<p align="center">
  <img src="./assets/screenshots/12-admin-dashboard.png" width="800"/>
</p>

#### Gestión de conductores

<p align="center">
  <img src="./assets/screenshots/13-driver-management.png" width="800"/>
</p>

#### Gestión de pasajeros

<p align="center">
  <img src="./assets/screenshots/14-passenger-management.png" width="800"/>
</p>

#### Monitoreo de viajes activos

<p align="center">
  <img src="./assets/screenshots/15-active-rides.png" width="800"/>
</p>

Las capturas fueron extraídas de la presentación académica
original del proyecto. La información personal visible
ha sido ocultada para proteger la privacidad de los usuarios.

## Tecnologías utilizadas

### Frontend y desarrollo móvil

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![REST API](https://img.shields.io/badge/REST_API-2563EB?style=flat-square)

### Base de datos y persistencia

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Vercel KV](https://img.shields.io/badge/Vercel_KV-000000?style=flat-square&logo=vercel&logoColor=white)
![Shared Preferences](https://img.shields.io/badge/Shared_Preferences-02569B?style=flat-square)

### Geolocalización y mapas

![Flutter Map](https://img.shields.io/badge/Flutter_Map-02569B?style=flat-square)
![Geolocator](https://img.shields.io/badge/Geolocator-0891B2?style=flat-square)
![LatLong2](https://img.shields.io/badge/LatLong2-0891B2?style=flat-square)

### Librerías complementarias

| Librería | Propósito |
| :--- | :--- |
| HTTP | Comunicación con los servicios del backend. |
| Shared Preferences | Persistencia local de datos de la aplicación. |
| Flutter Map | Visualización de mapas geográficos interactivos. |
| Geolocator | Funcionalidades de geolocalización del dispositivo. |
| LatLong2 | Representación y procesamiento de coordenadas geográficas. |
| Image Picker | Selección de imágenes para las interfaces de entrega de documentación. |
| URL Launcher | Apertura de enlaces externos y servicios compatibles. |

### Infraestructura en la nube y herramientas de desarrollo

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

Uver sigue una arquitectura cliente-servidor que separa las interfaces de la aplicación, los servicios del backend y la persistencia de datos en la nube.

La plataforma proporciona interfaces diferenciadas para pasajeros, conductores y administradores, integrando funcionalidades compartidas mediante el backend.

El siguiente diagrama representa la arquitectura conceptual del sistema desplegado.

```mermaid
flowchart TD
    PASSENGER[Pasajero]
    DRIVER[Conductor]
    ADMIN[Administrador]

    PAPP["Interfaz de pasajero - Flutter"]
    DAPP["Interfaz de conductor - Flutter"]
    DASHBOARD["Panel administrativo web"]

    MAPS["Mapas interactivos y geolocalizacion"]
    API["Servicios API - Node.js"]
    STORAGE[("Redis / Vercel KV")]

    PASSENGER --> PAPP
    DRIVER --> DAPP
    ADMIN --> DASHBOARD

    PAPP --> MAPS
    DAPP --> MAPS

    PAPP <-->|HTTP| API
    DAPP <-->|HTTP| API
    DASHBOARD <-->|HTTP| API

    API <--> STORAGE
```

## Flujo de funcionamiento

La aplicación coordina tres flujos complementarios: publicación de viajes, reserva de viajes y supervisión administrativa.

```mermaid
flowchart TD
    START["Registro e inicio de sesion"]
    ROLE{"Rol del usuario"}

    DRIVER["Interfaz del conductor"]
    PASSENGER["Interfaz del pasajero"]
    ADMIN["Interfaz administrativa"]

    PUBLISH["Publicar viaje"]
    AVAILABLE["Viajes disponibles"]
    SEARCH["Buscar y explorar viajes"]
    REQUEST["Solicitar asiento"]

    REVIEW["Conductor revisa solicitud"]
    DECISION{"Aceptar solicitud?"}

    CONFIRMED["Reserva confirmada"]
    REJECTED["Reserva rechazada"]

    MANAGE["Gestionar usuarios y monitorear viajes"]

    START --> ROLE

    ROLE -->|Conductor| DRIVER
    ROLE -->|Pasajero| PASSENGER
    ROLE -->|Administrador| ADMIN

    DRIVER --> PUBLISH
    PUBLISH --> AVAILABLE

    PASSENGER --> SEARCH
    AVAILABLE --> SEARCH
    SEARCH --> REQUEST

    REQUEST --> REVIEW
    REVIEW --> DECISION

    DECISION -->|Si| CONFIRMED
    DECISION -->|No| REJECTED

    ADMIN --> MANAGE
```

## Modelo conceptual de datos

La aplicación gestiona usuarios, viajes publicados, solicitudes de reserva y documentación de registro.

El siguiente diagrama ilustra las relaciones conceptuales entre las principales entidades del negocio.

```mermaid
erDiagram
    USER ||--o{ RIDE : publica
    USER ||--o{ RESERVATION : solicita
    RIDE ||--o{ RESERVATION : recibe
    USER ||--o{ DOCUMENT : entrega
```

| Entidad | Información principal |
| :--- | :--- |
| Usuario | Información de cuenta, datos de contacto y rol asignado. |
| Viaje | Conductor, origen, destino, horario de salida, duración, costo y capacidad disponible. |
| Reserva | Pasajero, viaje asociado y estado de la solicitud. |
| Documento | Documentación de registro entregada y asociada a un usuario. |

Este modelo representa las relaciones lógicas del negocio, en lugar de un esquema físico de base de datos relacional.

La aplicación utiliza persistencia clave-valor basada en Redis.

## Infraestructura de despliegue

Uver fue desplegado anteriormente mediante Vercel, utilizando servicios asociados de almacenamiento clave-valor basados en Redis para la persistencia de datos de la aplicación.

| Componente | Tecnología | Entorno |
| :--- | :--- | :--- |
| Interfaces de aplicación | Flutter | Móvil y web |
| Panel administrativo | Interfaz web | Despliegue en Vercel |
| Servicios backend | Node.js | Vercel |
| Persistencia de datos | Redis / Vercel KV | Almacenamiento en la nube |
| Funcionalidades geográficas | Flutter Map y Geolocator | Integración con la aplicación |

```mermaid
flowchart TD
    MOBILE["Aplicacion Flutter"]
    ADMIN["Panel administrativo web"]

    subgraph CLOUD["Infraestructura en la nube de Vercel"]
        HOSTING["Alojamiento de aplicacion web"]
        FUNCTIONS["Servicios API - Node.js"]
    end

    KV[("Almacenamiento clave-valor Redis")]

    MOBILE --> FUNCTIONS
    ADMIN --> HOSTING
    HOSTING --> FUNCTIONS

    FUNCTIONS <--> KV
```

**Estado del despliegue:** Anteriormente desplegado — Actualmente inactivo.

El despliegue original en internet se encuentra actualmente inactivo. El código fuente de la aplicación permanece respaldado en su repositorio de GitHub.

## Créditos de desarrollo y del proyecto

| Colaborador | Responsabilidad |
| :--- | :--- |
| **Ramón Torres Barajas** | Desarrollo completo del software, arquitectura del sistema, aplicación móvil, administración web, servicios backend, integración de geolocalización, persistencia de datos y despliegue en la nube. |

La implementación del software fue desarrollada individualmente como parte de un proyecto académico.

## Validación del proyecto

Las funcionalidades de la aplicación fueron demostradas mediante sus interfaces móviles y administrativas durante su desarrollo académico.

La presentación disponible del proyecto documenta los siguientes flujos de funcionamiento:

- Registro de conductores y pasajeros.
- Autenticación de usuarios.
- Consulta de viajes disponibles.
- Filtrado de viajes y exploración de mapas.
- Publicación de viajes.
- Solicitudes de reserva de asientos.
- Aceptación de solicitudes por parte del conductor.
- Visualización de pasajeros confirmados.
- Autenticación administrativa.
- Gestión de conductores y pasajeros.
- Consulta de viajes activos.

Estas demostraciones proporcionan evidencia de los flujos de funcionamiento implementados en la aplicación.

En este portafolio no se afirman resultados de pruebas formales de rendimiento, auditorías independientes de seguridad ni pruebas a escala de producción.

## Limitaciones actuales y desarrollo futuro

Uver representa una implementación académica de una plataforma de movilidad compartida.

Las posibles áreas de desarrollo futuro incluyen:

- Reactivación del despliegue en producción.
- Mejoras en la verificación de identidad y documentación.
- Fortalecimiento de los controles de privacidad y protección de datos personales.
- Algoritmos avanzados de coincidencia de viajes.
- Optimización de rutas.
- Procesamiento integrado de pagos.
- Sistemas de calificación de pasajeros y conductores.
- Ampliación de las pruebas de escalabilidad y confiabilidad.
- Validación con usuarios externos.
- Mecanismos adicionales de seguridad y cumplimiento de la normativa de transporte.

Estas funcionalidades representan posibles mejoras futuras y no se presentan como capacidades implementadas.

## Código fuente

El código fuente de Uver se mantiene en el siguiente repositorio público de GitHub:

| Repositorio | Descripción |
| :--- | :--- |
| [Uver (RouteMate)](https://github.com/Torresszz/uver) | Aplicación Flutter, servicios API del backend y configuración de despliegue. |

El repositorio conserva el nombre original del proyecto, Uver, mientras que las interfaces de la aplicación utilizan la marca RouteMate.

## Evidencia de contribuciones en GitHub

La implementación completa del software de Uver (RouteMate)
fue desarrollada individualmente por Ramón Torres Barajas.

Las siguientes evidencias documentan mis contribuciones
individuales mediante el historial de commits del
repositorio de GitHub del proyecto.

<details>
<summary><strong>Ver historial de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" width="900"/>
  <img src="./assets/contributions/02-commit-history.png" width="900"/>
  <img src="./assets/contributions/03-commit-history.png" width="900"/>
</p>

</details>

El repositorio original se encuentra disponible públicamente
para consultar el código fuente y el historial de contribuciones.

- [Consultar repositorio de código fuente](https://github.com/Torresszz/uver)
- [Consultar historial de commits individuales](https://github.com/Torresszz/uver/commits/main/?author=Torresszz)

## Participación académica

Uver fue desarrollado entre mayo y junio de 2026 como proyecto académico de desarrollo de software enfocado en las problemáticas de movilidad de Colima, México.

El proyecto integra desarrollo móvil, geolocalización, infraestructura en la nube y gestión administrativa dentro de una aplicación funcional de movilidad compartida.

Los materiales disponibles de la presentación académica documentan la solución propuesta y las interfaces implementadas.

## Documentación y evidencias

Esta sección del portafolio documenta la arquitectura
de la aplicación, las funcionalidades implementadas,
la infraestructura tecnológica y las contribuciones
técnicas individuales relacionadas con Uver (RouteMate).

### Evidencias disponibles

- Identidad visual del proyecto.
- [Capturas de la aplicación](#capturas-de-la-aplicación).
- [Evidencia de contribuciones en GitHub](#evidencia-de-contribuciones-en-github).
- [Validación del proyecto](#validación-del-proyecto).
- Diagramas de arquitectura y flujo de funcionamiento.
- Modelo conceptual de datos.
- Arquitectura de despliegue en la nube.
- Repositorio público de código fuente.

### Nota sobre la identidad visual

El logotipo presentado en este portafolio fue creado
con asistencia de inteligencia artificial después del
periodo original de desarrollo, como una nueva propuesta
de identidad visual para Uver (RouteMate).

Las capturas de la aplicación conservan el diseño
original de sus interfaces.

## Propiedad intelectual y privacidad

Uver fue desarrollado mediante trabajo individual de ingeniería de software como parte de un proyecto académico.

Esta sección del portafolio documenta mis contribuciones técnicas y las funcionalidades implementadas en la aplicación.

Los documentos de identificación personal, información privada de usuarios, credenciales y datos sensibles de registro no se reproducen en este portafolio.

La aplicación se presenta como una solución académica de movilidad compartida y no como un servicio de transporte certificado o comercialmente operado.

---

<div align="center">

**Uver (RouteMate) · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
