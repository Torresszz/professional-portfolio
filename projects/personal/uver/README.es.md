
<div align="center">

<img src="./assets/logo.png" alt="Logotipo de Uver RouteMate" width="220"/>

# Uver (RouteMate)

### Plataforma de movilidad y viajes compartidos

![Estado](https://img.shields.io/badge/Estado-Funcional-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Individual-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/A%C3%B1o-2026-64748B?style=flat-square)
![Categoría](https://img.shields.io/badge/Categor%C3%ADa-MobilityTech-0891B2?style=flat-square)
![Despliegue](https://img.shields.io/badge/Despliegue-Actualmente_Inactivo-64748B?style=flat-square)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

Uver (RouteMate) es una plataforma de movilidad compartida diseñada para conectar a conductores que disponen de asientos libres en sus vehículos con pasajeros que viajan hacia destinos similares.

La aplicación aborda los desafíos de movilidad en el estado de Colima, México, mediante viajes compartidos coordinados como alternativa a los servicios de transporte tradicionales.

La plataforma integra geolocalización, mapas interactivos, publicación de viajes, solicitudes de pasajeros, gestión de reservaciones de asientos y un panel administrativo.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Nombre del proyecto | Uver (RouteMate) |
| Tipo de proyecto | Proyecto académico individual |
| Categoría | MobilityTech / Movilidad compartida |
| Periodo de desarrollo | Mayo – junio de 2026 |
| Rol principal | Desarrollador Full Stack y móvil |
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

Muchas personas que poseen vehículos particulares viajan diariamente con asientos disponibles, mientras que otras necesitan trasladarse a destinos similares y enfrentan costos elevados de transporte o alternativas de movilidad limitadas.

Uver aborda estos desafíos mediante una plataforma de movilidad compartida diseñada para:

- Conectar a conductores y pasajeros con destinos similares.
- Facilitar la búsqueda de viajes mediante geolocalización y mapas interactivos.
- Permitir compartir los gastos de transporte.
- Mejorar el aprovechamiento de la capacidad disponible de los vehículos.
- Simplificar la coordinación entre conductores y pasajeros.
- Proporcionar herramientas administrativas para la gestión de la plataforma.

La plataforma fue concebida como una alternativa de movilidad compartida y no como un servicio convencional de taxi bajo demanda.

Las posibles reducciones en costos de transporte, tráfico e impacto ambiental representan beneficios esperados de la solución propuesta y no se midieron de manera independiente.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack y móvil**

Fui responsable del ciclo de vida completo del desarrollo de software de Uver, desde el diseño inicial del sistema hasta su despliegue en la nube.

### Contribuciones técnicas individuales

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Diseño y organización de la aplicación y sus servicios de soporte. |
| Desarrollo móvil | Desarrollo de la aplicación Flutter utilizando Dart. |
| Desarrollo web | Implementación del panel administrativo web. |
| Desarrollo backend | Desarrollo e integración de servicios API con Node.js. |
| Persistencia de datos | Integración de almacenamiento clave-valor basado en Redis. |
| Gestión de usuarios | Implementación del registro y gestión de cuentas de conductores y pasajeros. |
| Autenticación | Desarrollo de funcionalidades de inicio de sesión y gestión de sesiones de usuario. |
| Funcionalidades basadas en roles | Implementación de flujos diferenciados para conductores, pasajeros y administradores. |
| Geolocalización | Integración de posicionamiento geográfico y gestión de coordenadas. |
| Integración de mapas | Implementación de exploración de viajes mediante mapas interactivos. |
| Gestión de viajes | Desarrollo de funcionalidades de publicación, búsqueda y gestión de viajes. |
| Flujo de reservación | Implementación de solicitudes de pasajeros y flujos de aceptación o rechazo por parte del conductor. |
| Gestión de documentos | Implementación de interfaces de envío de documentos para el registro de cuentas. |
| Administración | Desarrollo de la gestión de usuarios, conductores y pasajeros, así como del monitoreo de viajes activos. |
| Despliegue en la nube | Configuración y despliegue de la aplicación mediante Vercel y sus servicios de datos asociados. |
| Control de versiones | Gestión del código fuente mediante Git y GitHub. |

## Funcionalidades principales

### Autenticación y gestión de cuentas

- Registro e inicio de sesión de usuarios.
- Registro de cuentas de conductores y pasajeros.
- Gestión de información personal.
- Gestión de sesiones.
- Navegación por el perfil de usuario.
- Inicio de sesión administrativo.

### Aplicación del pasajero

- Búsqueda de viajes disponibles.
- Filtrado de viajes por origen y destino.
- Exploración de mapas interactivos.
- Visualización de información de viajes.
- Consulta de horarios de salida.
- Consulta de asientos disponibles.
- Visualización de la duración estimada del viaje.
- Consulta del costo de transporte.
- Solicitudes de reservación de asientos.
- Gestión de solicitudes de pasajeros.

### Aplicación del conductor

- Registro de cuentas de conductores.
- Envío de documentos requeridos.
- Publicación de viajes.
- Selección del lugar de salida.
- Selección del punto de recogida mediante el mapa.
- Configuración del destino.
- Configuración del horario de salida.
- Configuración de la duración estimada del viaje.
- Configuración de la aportación económica para el transporte.
- Configuración de la capacidad del vehículo.
- Gestión de viajes publicados.
- Consulta de solicitudes de pasajeros.
- Aceptación o rechazo de solicitudes de pasajeros.
- Seguimiento de pasajeros confirmados.

### Flujo de reservación de viajes

La plataforma proporciona un proceso coordinado de reservación entre pasajeros y conductores.

1. Un conductor publica un viaje con su destino, horario de salida, costo y asientos disponibles.
2. Un pasajero encuentra el viaje mediante la lista de viajes disponibles o el mapa interactivo.
3. El pasajero envía una solicitud de reservación de asiento.
4. El conductor revisa la solicitud pendiente.
5. El conductor acepta o rechaza la solicitud.
6. Se actualiza el estado de la reservación.
7. Los pasajeros confirmados se muestran en la interfaz de gestión de viajes del conductor.

El flujo de reservación no incluye un sistema integrado de procesamiento de pagos electrónicos en la versión documentada.

### Geolocalización y mapas interactivos

- Gestión de ubicación geográfica.
- Visualización de mapas interactivos.
- Manejo de coordenadas geográficas.
- Exploración de viajes mediante mapas.
- Selección de lugares de salida y puntos de encuentro.
- Visualización de información de viajes mediante marcadores en el mapa.

### Documentación de registro

La aplicación incluye interfaces de envío de documentos de acuerdo con el rol de usuario seleccionado.

| Documento | Pasajero | Conductor |
| :--- | :---: | :---: |
| Documento de identificación (INE) | Requerido | Requerido |
| Documentación de registro vehicular | — | Requerido |
| Licencia de conducir | — | Requerido |

La funcionalidad documentada no acredita una verificación independiente de identidad, una validación automatizada de documentos ni una certificación normativa.

### Panel administrativo

- Autenticación administrativa.
- Vista general de la plataforma.
- Estadísticas de conductores registrados.
- Estadísticas de pasajeros registrados.
- Consulta de usuarios registrados.
- Gestión de conductores.
- Gestión de pasajeros.
- Acceso a la documentación enviada.
- Controles de eliminación de usuarios.
- Monitoreo de viajes activos.
- Visualización del origen, destino y capacidad de los viajes.

## Roles y responsabilidades de los usuarios

| Rol | Capacidades principales |
| :--- | :--- |
| Pasajero | Buscar viajes, explorar mapas, enviar solicitudes de reservación y gestionar información personal. |
| Conductor | Publicar viajes, configurar detalles del transporte, gestionar pasajeros y procesar solicitudes de reservación. |
| Administrador | Gestionar usuarios registrados, consultar documentación y monitorear viajes activos. |

## Capturas de la aplicación

Las siguientes capturas muestran las interfaces originales
y las funcionalidades implementadas de Uver (RouteMate)
durante su desarrollo académico.

### Autenticación y registro

| Inicio de sesión | Registro de pasajero | Registro de conductor |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/01-login.png" width="220"/> | <img src="./assets/screenshots/02-passenger-register.png" width="220"/> | <img src="./assets/screenshots/03-driver-register.png" width="220"/> |

### Aplicación del pasajero

| Pantalla de inicio | Viajes disponibles | Búsqueda de viajes |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-home.png" width="220"/> | <img src="./assets/screenshots/05-available-rides.png" width="220"/> | <img src="./assets/screenshots/06-ride-search.png" width="220"/> |

| Mapa interactivo | Reservación de asiento |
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

#### Vista general de la plataforma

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

Las capturas se extrajeron de la presentación académica
original del proyecto. La información personal visible se
ocultó para proteger la privacidad de los usuarios.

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

### Bibliotecas complementarias

| Biblioteca | Propósito |
| :--- | :--- |
| HTTP | Comunicación con servicios backend. |
| Shared Preferences | Persistencia local de datos de la aplicación. |
| Flutter Map | Visualización de mapas geográficos interactivos. |
| Geolocator | Funcionalidad de geolocalización del dispositivo. |
| LatLong2 | Representación y procesamiento de coordenadas geográficas. |
| Image Picker | Selección de imágenes para interfaces de envío de documentos. |
| URL Launcher | Apertura de URL externas y servicios compatibles. |

### Infraestructura en la nube y herramientas de desarrollo

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

Uver sigue una arquitectura cliente-servidor que conecta las interfaces de pasajeros, conductores y administradores con servicios backend compartidos y persistencia de datos en la nube.

El siguiente diagrama representa la arquitectura conceptual del sistema desplegado anteriormente.

```mermaid
flowchart TD
    PASSENGER[Pasajero]
    DRIVER[Conductor]
    ADMIN[Administrador]

    PAPP["Interfaz del pasajero - Flutter"]
    DAPP["Interfaz del conductor - Flutter"]
    DASHBOARD["Panel administrativo web"]

    MAPS["Mapas interactivos y geolocalización"]
    API["Servicios API de Node.js"]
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

## Flujo de funcionamiento de la aplicación

La aplicación coordina tres flujos complementarios: publicación de viajes, reservación de viajes y supervisión administrativa.

```mermaid
flowchart TD
    START[Registro e inicio de sesión de usuario]
    ROLE{Rol de usuario}

    DRIVER[Interfaz del conductor]
    PASSENGER[Interfaz del pasajero]
    ADMIN[Interfaz administrativa]

    PUBLISH[Publicar viaje]
    AVAILABLE[Viajes disponibles]
    SEARCH[Buscar y explorar viajes]
    REQUEST[Solicitar asiento]

    REVIEW[El conductor revisa la solicitud]
    DECISION{¿Aceptar solicitud?}

    CONFIRMED[Reservación confirmada]
    REJECTED[Reservación rechazada]

    MANAGE[Gestionar usuarios y monitorear viajes]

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

    DECISION -->|Sí| CONFIRMED
    DECISION -->|No| REJECTED

    ADMIN --> MANAGE
```

## Modelo conceptual de datos

La aplicación gestiona usuarios, viajes publicados, solicitudes de reservación y documentación de registro.

El siguiente diagrama ilustra las relaciones conceptuales entre las principales entidades del dominio.

```mermaid
erDiagram
    USER ||--o{ RIDE : publica
    USER ||--o{ RESERVATION : solicita
    RIDE ||--o{ RESERVATION : recibe
    USER ||--o{ DOCUMENT : envía
```

| Entidad | Información principal |
| :--- | :--- |
| Usuario | Información de cuenta, datos de contacto y rol asignado. |
| Viaje | Conductor, origen, destino, horario de salida, duración, costo y capacidad disponible. |
| Reservación | Pasajero, viaje asociado y estado de la solicitud. |
| Documento | Documentación de registro enviada y asociada a un usuario. |

Este modelo representa las relaciones lógicas del dominio de la aplicación, que utiliza persistencia clave-valor basada en Redis en lugar de un esquema físico de base de datos relacional.

## Infraestructura de despliegue

Uver fue desplegado anteriormente mediante Vercel, utilizando servicios asociados de almacenamiento clave-valor basados en Redis para la persistencia de datos de la aplicación.

| Componente | Tecnología | Entorno |
| :--- | :--- | :--- |
| Interfaces de la aplicación | Flutter | Móvil y web |
| Panel administrativo | Interfaz web | Despliegue en Vercel |
| Servicios backend | Node.js | Vercel |
| Persistencia de datos | Redis / Vercel KV | Almacenamiento en la nube |
| Funcionalidad geográfica | Flutter Map y Geolocator | Integración en la aplicación |

```mermaid
flowchart TD
    MOBILE["Aplicación Flutter"]
    ADMIN["Panel administrativo web"]

    subgraph CLOUD["Infraestructura en la nube de Vercel"]
        HOSTING["Alojamiento de la aplicación web"]
        FUNCTIONS["Servicios API de Node.js"]
    end

    KV[("Almacenamiento clave-valor Redis")]

    MOBILE --> FUNCTIONS
    ADMIN --> HOSTING
    HOSTING --> FUNCTIONS

    FUNCTIONS <--> KV
```

**Estado del despliegue:** Anteriormente desplegado — Actualmente inactivo.

El código fuente de la aplicación se conserva en su repositorio de GitHub.

## Créditos de desarrollo y del proyecto

| Colaborador | Responsabilidad |
| :--- | :--- |
| **Ramón Torres Barajas** | Desarrollo completo del software y autoría técnica. |

## Validación del proyecto

La presentación académica original del proyecto documenta demostraciones de los siguientes flujos móviles y administrativos:

- Registro de conductores y pasajeros.
- Autenticación de usuarios.
- Consulta de viajes disponibles.
- Filtrado de viajes y exploración de mapas.
- Publicación de viajes.
- Solicitudes de reservación de asientos.
- Aceptación de solicitudes de pasajeros por parte del conductor.
- Visualización de pasajeros confirmados.
- Autenticación administrativa.
- Gestión de conductores y pasajeros.
- Consulta de viajes activos.

En este portafolio no se afirma la realización de pruebas formales de rendimiento, auditorías independientes de seguridad ni pruebas a escala de producción.

## Limitaciones actuales y desarrollo futuro

Uver representa una implementación académica de una plataforma de movilidad compartida.

Las posibles áreas de desarrollo futuro incluyen:

- Reactivación del despliegue en producción.
- Mejora de la verificación de identidad y documentación.
- Mejora de los controles de privacidad y protección de datos personales.
- Algoritmos avanzados de emparejamiento de viajes.
- Optimización de rutas.
- Procesamiento integrado de pagos.
- Sistemas de valoración de pasajeros y conductores.
- Ampliación de pruebas de escalabilidad y confiabilidad.
- Validación con usuarios externos.
- Mecanismos adicionales de seguridad y cumplimiento normativo en materia de transporte.

Estas características representan posibles mejoras futuras y no se presentan como funcionalidades implementadas.

## Código fuente

El código fuente de Uver se mantiene en el siguiente repositorio público de GitHub:

| Repositorio | Descripción |
| :--- | :--- |
| [Uver (RouteMate)](https://github.com/Torresszz/uver) | Aplicación Flutter, servicios API backend y configuración de despliegue. |

El repositorio conserva el nombre original del proyecto Uver, mientras que las interfaces de la aplicación utilizan la marca RouteMate.

## Evidencia de contribuciones en GitHub

La siguiente evidencia documenta mis contribuciones individuales
mediante el historial de commits del proyecto en GitHub.

<details>
<summary><strong>Ver historial de contribuciones en GitHub</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" width="900"/>
  <img src="./assets/contributions/02-commit-history.png" width="900"/>
  <img src="./assets/contributions/03-commit-history.png" width="900"/>
</p>

</details>

- [Consultar historial individual de commits](https://github.com/Torresszz/uver/commits/main/?author=Torresszz)

## Participación académica

Uver fue desarrollado entre mayo y junio de 2026 como un proyecto académico de desarrollo de software enfocado en los desafíos de movilidad en Colima, México.

La presentación académica original documenta la solución propuesta y las interfaces implementadas, constituyendo la base de las evidencias visuales y funcionales presentadas en este portafolio.


## Documentación y evidencias del proyecto

La siguiente documentación respalda el desarrollo técnico
y la participación académica de Uver (RouteMate).

### Evidencias disponibles

- Identidad visual del proyecto.
- [Capturas de la aplicación](#capturas-de-la-aplicación).
- [Evidencia de contribuciones en GitHub](#evidencia-de-contribuciones-en-github).
- [Participación académica](#participación-académica).
- [Validación del proyecto](#validación-del-proyecto).
- [Arquitectura del sistema](#arquitectura-del-sistema).
- [Flujo de funcionamiento de la aplicación](#flujo-de-funcionamiento-de-la-aplicación).
- [Modelo conceptual de datos](#modelo-conceptual-de-datos).
- [Infraestructura de despliegue](#infraestructura-de-despliegue).
- [Repositorio público de código fuente](#código-fuente).

### Nota sobre la identidad visual

El logotipo presentado en este portafolio fue creado con
asistencia de inteligencia artificial después del periodo original
de desarrollo, como una nueva propuesta de identidad visual para Uver (RouteMate).

Las capturas de la aplicación conservan el diseño
original de las interfaces.

## Propiedad intelectual y privacidad

Uver es un proyecto académico de software desarrollado individualmente.

Los documentos de identificación personal, la información privada de los usuarios, las credenciales y los datos sensibles de registro no se reproducen en este portafolio.

La aplicación se presenta como una solución académica de movilidad compartida y no como un servicio de transporte certificado o de operación comercial.

---

<div align="center">

**Uver (RouteMate) · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
