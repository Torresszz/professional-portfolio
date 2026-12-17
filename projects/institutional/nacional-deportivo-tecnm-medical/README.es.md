
<div align="center">

# Nacional Deportivo TecNM 2026

### Sistema de Gestión de Incidencias Médicas

![Estado](https://img.shields.io/badge/Estado-Finalizado-2EA44F?style=flat-square)
![Tipo](https://img.shields.io/badge/Proyecto-Colaborativo-2563EB?style=flat-square)
![Año](https://img.shields.io/badge/Año-2026-64748B?style=flat-square)
![Categoría](https://img.shields.io/badge/Categoría-HealthTech-DC2626?style=flat-square)
![Institución](https://img.shields.io/badge/Institución-TecNM-1B396A?style=flat-square)
![PWA](https://img.shields.io/badge/Aplicación-PWA-5A0FC8?style=flat-square)
![Despliegue](https://img.shields.io/badge/Despliegue-Evento_finalizado-64748B?style=flat-square)

[English](./README.md) | **Español**

[Volver al portafolio](../../../README.es.md)

</div>

---

## Descripción general del proyecto

El Sistema de Gestión de Incidencias Médicas del Nacional Deportivo TecNM 2026 es una plataforma web institucional desarrollada para facilitar el registro, seguimiento, análisis estadístico y coordinación operativa de las incidencias médicas ocurridas durante el evento deportivo nacional realizado en Colima, México.

La plataforma centraliza la información de incidencias médicas de las instituciones participantes, disciplinas deportivas y sedes del evento.

Integra paneles administrativos, registro de emergencias, seguimiento de traslados hospitalarios, coordinación de personal, gestión de turnos, control de inventarios de recursos médicos, mapas interactivos de hospitales y generación automatizada de reportes PDF.

La aplicación proporciona cinco roles de usuario diferenciados e incorpora tecnologías de aplicaciones web progresivas (PWA), incluyendo Service Workers y funcionamiento sin conexión, para facilitar su utilización desde dispositivos móviles.

También incorpora comunicación en tiempo real mediante WebSockets y servicios de correo electrónico mediante SMTP, utilizados para apoyar la comunicación institucional y la incorporación de usuarios mediante la distribución de manuales específicos e información de acceso.

La implementación completa del software fue desarrollada de manera colaborativa por Ramón Torres Barajas y Mariana Alejandra Anguiano Tirado.

El desarrollo se realizó entre el 4 de junio y el 16 de octubre de 2026.

## Información del proyecto

| Campo | Detalles |
| :--- | :--- |
| Nombre del proyecto | Nacional Deportivo TecNM — Gestión de Incidencias Médicas |
| Clasificación institucional | Proyecto institucional y académico |
| Tipo de desarrollo | Colaborativo |
| Categoría | HealthTech / EventTech |
| Institución | Tecnológico Nacional de México |
| Sede | Colima, México |
| Inicio del desarrollo | 4 de junio de 2026 |
| Finalización del desarrollo | 16 de octubre de 2026 |
| Rol principal | Desarrollador Full Stack y PWA |
| Tipo de aplicación | Aplicación web / Aplicación web progresiva |
| Roles de usuario | 5 |
| Frontend | Next.js |
| Backend | NestJS |
| Base de datos | MongoDB |
| Tecnologías PWA | Service Workers |
| Funcionamiento sin conexión | Disponible |
| Comunicación en tiempo real | WebSockets |
| Comunicación por correo electrónico | SMTP |
| Incorporación de usuarios | Distribución de manuales e información de acceso según el rol |
| Tecnologías cartográficas | Leaflet y OpenStreetMap |
| Tecnologías de seguridad | bcrypt y Crypto |
| Infraestructura | Servidor institucional del TecNM Colima |
| Estado del desarrollo | Finalizado |
| Estado del despliegue | Anteriormente desplegado, actualmente inactivo tras la conclusión del evento |

## Problemática y solución propuesta

La organización de un evento deportivo de alcance nacional requiere una coordinación efectiva entre el personal médico, las brigadas de atención de emergencias, los coordinadores de sede y los representantes de las instituciones participantes.

Las incidencias médicas pueden ocurrir en múltiples sedes deportivas o fuera de las instalaciones designadas para el evento, lo que genera la necesidad de centralizar su registro y proporcionar mecanismos estructurados de seguimiento.

El proyecto atendió estas necesidades operativas mediante una plataforma digital unificada diseñada para:

- Centralizar los registros de incidencias médicas.
- Asociar las incidencias con sedes, disciplinas deportivas e instituciones participantes.
- Facilitar el registro de emergencias.
- Monitorear incidencias que requieran traslados hospitalarios.
- Mantener historiales cronológicos de seguimiento médico.
- Coordinar al personal de atención de emergencias.
- Gestionar equipamiento e insumos médicos de las sedes.
- Proporcionar información geográfica sobre hospitales registrados.
- Generar reportes operativos e indicadores estadísticos.
- Facilitar el acceso móvil mediante tecnologías PWA.
- Proporcionar capacidades de funcionamiento sin conexión.
- Facilitar la actualización de información en tiempo real.
- Apoyar la incorporación de usuarios mediante servicios de correo electrónico.

La plataforma facilita la gestión de información sobre incidencias médicas y la coordinación operativa. No se presenta como un sistema automatizado de diagnóstico médico ni de toma de decisiones clínicas.

## Mi rol y responsabilidades

**Ramón Torres Barajas — Desarrollador Full Stack y PWA**

Participé en el desarrollo colaborativo completo de la plataforma institucional junto con Mariana Alejandra Anguiano Tirado.

El proyecto involucró desarrollo frontend, servicios backend, integración de bases de datos, interfaces diferenciadas por roles, flujos operativos, servicios geográficos, comunicación en tiempo real y despliegue institucional.

### Contribuciones técnicas colaborativas

| Área | Contribuciones |
| :--- | :--- |
| Arquitectura de software | Diseño y organización colaborativa de la plataforma institucional. |
| Desarrollo frontend | Desarrollo de interfaces web específicas para cada rol mediante Next.js. |
| Desarrollo backend | Desarrollo de servicios de aplicación mediante NestJS. |
| Integración de base de datos | Integración de MongoDB para la persistencia de datos. |
| Autenticación | Implementación de funcionalidades de autenticación mediante credenciales. |
| Roles de usuario | Desarrollo de funcionalidades diferenciadas para cinco roles. |
| Registro de emergencias | Implementación de flujos estructurados de registro de incidencias médicas. |
| Gestión de incidencias | Desarrollo de funcionalidades de consulta, filtrado y edición de incidencias. |
| Flujos de aprobación | Implementación de la gestión de solicitudes de corrección de incidencias. |
| Seguimiento médico | Desarrollo del seguimiento de traslados hospitalarios e historial cronológico de expedientes. |
| Reglas de negocio | Implementación de restricciones operativas, validaciones y requisitos para el cierre de expedientes. |
| Paneles estadísticos | Desarrollo de indicadores y visualizaciones estadísticas de incidencias. |
| Coordinación de personal | Desarrollo de funcionalidades de asignación y consulta de personal de las sedes. |
| Gestión de turnos | Implementación del ciclo de vida y estados de los turnos. |
| Gestión de inventarios | Desarrollo de flujos diarios de apertura y cierre de inventarios. |
| Servicios geográficos | Integración de mapas interactivos de hospitales mediante Leaflet y OpenStreetMap. |
| Aplicación web progresiva | Integración de tecnologías PWA, Service Workers y funcionamiento sin conexión. |
| Comunicación en tiempo real | Integración de comunicación mediante WebSockets para actualizaciones operativas en tiempo real. |
| Servicios de correo electrónico | Integración y configuración de servicios SMTP. |
| Generación de PDF | Desarrollo de funcionalidades de generación de reportes administrativos y operativos. |
| Despliegue institucional | Participación en el despliegue mediante infraestructura institucional. |
| Control de versiones | Gestión colaborativa del código fuente mediante Git y GitHub. |

Todos los módulos del proyecto fueron desarrollados de manera colaborativa.

En este portafolio no se atribuye autoría individual exclusiva sobre módulos específicos.

Las contribuciones individuales en GitHub podrán presentarse como evidencia de mi participación en el proceso de desarrollo colaborativo.

### Responsabilidades adicionales — Servicios SMTP e incorporación de usuarios

Como parte de mis responsabilidades dentro del proyecto colaborativo, también participé en la configuración y utilización de servicios de correo electrónico mediante SMTP, así como en la gestión de las comunicaciones con los usuarios.

Estas responsabilidades incluyeron:

- Configuración e integración de servicios SMTP.
- Gestión de comunicaciones por correo electrónico para usuarios autorizados.
- Distribución de manuales de usuario específicos para cada rol.
- Distribución de información de acceso a la aplicación.
- Coordinación de destinatarios según sus responsabilidades operativas.
- Apoyo al proceso de incorporación de usuarios institucionales.

Estas actividades complementaron el desarrollo colaborativo del software y facilitaron la incorporación operativa de los usuarios a la plataforma durante el evento deportivo nacional.

## Funcionalidades principales

### Autenticación y gestión de cuentas

- Autenticación de usuarios mediante credenciales.
- Cinco roles de usuario diferenciados.
- Interfaces específicas para cada rol.
- Registro administrativo de usuarios.
- Consulta de perfiles de usuario.
- Modificación de contraseñas.
- Activación y desactivación de cuentas.
- Cierre de sesión.

### Administrador general

El módulo administrativo proporciona una supervisión centralizada de las incidencias médicas, el personal, las sedes, los hospitales y los protocolos de emergencia.

#### Panel estadístico

El panel administrativo incluye indicadores de:

- Total de incidencias registradas.
- Incidencias críticas.
- Incidencias en seguimiento.
- Incidencias cerradas.
- Reportes registrados por brigadistas.
- Reportes registrados por responsables de delegación.
- Distribución de incidencias por disciplina deportiva.
- Distribución de incidencias por institución participante.

El panel también incorpora un listado de incidencias recientes y una sección de alertas en tiempo real dentro de la aplicación.

#### Gestión de incidencias

- Consulta general de incidencias.
- Registro manual de incidencias.
- Visualización detallada de incidencias.
- Edición de información registrada.
- Filtrado por folio de incidencia.
- Filtrado por sede.
- Filtrado por fecha.
- Filtrado por tipo de emergencia.
- Filtrado por gravedad.
- Filtrado por estado.
- Filtrado por rol del usuario que registró la incidencia.
- Filtrado por solicitudes de corrección pendientes.
- Aprobación o rechazo de solicitudes de corrección.

#### Gestión de personal

- Registro de usuarios autorizados.
- Consulta de personal registrado.
- Filtrado por rol de usuario.
- Modificación de información de usuarios.
- Activación y desactivación de cuentas.
- Modificación administrativa de contraseñas.
- Eliminación de usuarios.
- Asignación de responsabilidades operativas.

#### Gestión de sedes

- Registro de sedes deportivas.
- Consulta de información de sedes.
- Modificación de información de sedes.
- Asignación de coordinadores de sede.
- Asignación de brigadistas.
- Registro de paramédicos y otros profesionales de atención médica.
- Registro de información de identificación de ambulancias.
- Eliminación de sedes.

#### Gestión de hospitales

- Registro de hospitales de referencia.
- Clasificación de hospitales públicos y privados.
- Gestión de información de contacto.
- Registro de coordenadas geográficas.
- Registro de enlaces a aplicaciones cartográficas externas.
- Modificación de información de hospitales.
- Activación y desactivación de hospitales.

#### Gestión de protocolos de emergencia

- Registro de imágenes de protocolos de emergencia.
- Gestión de títulos y descripciones de protocolos.
- Visualización de protocolos.
- Modificación de protocolos.
- Eliminación de protocolos.
- Distribución de protocolos disponibles a las interfaces de los brigadistas.

### Módulo del doctor

El rol Doctor proporciona una interfaz especializada para la consulta de incidencias médicas.

Este rol está destinado al personal médico involucrado en el evento.

Los permisos específicos de este rol no se enumeran detalladamente en el portafolio, debido a que no se contó con un manual de usuario exclusivo del doctor dentro de la documentación revisada.

### Brigadista

El módulo de brigadistas facilita el registro de emergencias y las actividades operativas en las sedes deportivas asignadas.

Sus principales capacidades incluyen:

- Registro de emergencias médicas.
- Clasificación estructurada de emergencias.
- Registro del nivel de gravedad.
- Registro de la atención inicial realizada.
- Generación automática de folios únicos.
- Consulta de reportes registrados individualmente.
- Envío de solicitudes de corrección de incidencias.
- Consulta del estado de incidencias.
- Inicio de turno.
- Pausa temporal de turno.
- Reanudación de turno.
- Finalización de turno.
- Vencimiento automático de turnos.
- Consulta de avisos de sede.
- Actualización en tiempo real de avisos activos.
- Consulta de protocolos de emergencia.
- Gestión del perfil personal y contraseña.

Los brigadistas no pueden modificar directamente las incidencias registradas previamente.

Las correcciones se solicitan mediante un flujo específico de revisión administrativa.

### Coordinador de sede

El módulo de coordinadores de sede facilita la supervisión operativa y la gestión de recursos de las sedes deportivas asignadas.

Sus principales capacidades incluyen:

- Registro de emergencias médicas.
- Consulta de incidencias correspondientes a la sede.
- Consulta de brigadistas asignados.
- Monitoreo del estado de actividad del personal.
- Registro de inventarios diarios de apertura.
- Registro de inventarios diarios de cierre.
- Gestión de cantidades de equipamiento e insumos médicos.
- Registro de observaciones de inventario.
- Creación de avisos para la sede.
- Clasificación de avisos por nivel de prioridad.
- Activación y desactivación de avisos.
- Eliminación de avisos.
- Consulta de resúmenes operativos diarios.
- Generación de reportes PDF de cierre diario.

### Responsable de delegación

El módulo de responsables de delegación facilita las actividades de los representantes de las instituciones tecnológicas participantes.

Sus principales capacidades incluyen:

- Consulta de incidencias asociadas con la delegación asignada.
- Filtrado de incidencias de la delegación y reportes propios.
- Registro de emergencias fuera de las sedes deportivas.
- Consulta de hospitales registrados mediante mapas interactivos.
- Consulta de ubicación geográfica.
- Identificación de hospitales registrados cercanos.
- Apertura de rutas hacia hospitales en aplicaciones cartográficas externas.
- Seguimiento de incidencias que requirieron traslados hospitalarios.
- Registro de diagnósticos proporcionados por profesionales de la salud.
- Registro de información de tratamientos indicados.
- Registro de información de altas médicas.
- Registro de información sobre incapacidades médicas.
- Incorporación de evidencia fotográfica del alta médica.
- Consulta del historial cronológico del expediente.

El responsable de delegación no puede cerrar directamente un expediente médico.

El cierre definitivo se realiza mediante el flujo de revisión administrativa.

## Roles y responsabilidades de usuario

| Rol | Capacidades principales |
| :--- | :--- |
| Administrador general | Supervisión global, estadísticas, gestión de incidencias, administración de personal y cierre de expedientes. |
| Doctor | Consulta de incidencias médicas mediante una interfaz especializada. |
| Coordinador de sede | Registro de emergencias, consulta de personal, gestión de inventarios, avisos y reportes de cierre diario. |
| Responsable de delegación | Consulta de incidencias de su delegación, registro de emergencias fuera de sede, mapas de hospitales y seguimiento de traslados hospitalarios. |
| Brigadista | Registro de emergencias, solicitudes de corrección, gestión de turnos y consulta de información operativa. |

La plataforma proporciona funcionalidades diferenciadas según las responsabilidades operativas asociadas con cada rol de usuario.

## Gestión de incidencias médicas

### Registro estructurado de emergencias

La plataforma proporciona formularios estructurados para el registro de incidencias médicas.

El modelo de información incluye:

- Sede deportiva o contexto fuera de sede.
- Institución participante o delegación.
- Disciplina deportiva.
- Información del entrenador responsable.
- Información del participante afectado.
- Estado de conciencia.
- Clasificación de emergencia.
- Categoría específica de emergencia.
- Descripción opcional de la emergencia.
- Nivel de gravedad.
- Atención inicial realizada.

Las opciones de emergencia disponibles se presentan dinámicamente según la clasificación seleccionada.

Después de un registro exitoso, se genera un folio único de incidencia.

### Clasificación de emergencias

| Clasificación | Descripción |
| :--- | :--- |
| Médica | Incidencias clasificadas dentro de la categoría de emergencias médicas. |
| Traumática | Incidencias asociadas con lesiones traumáticas. |
| Crítica | Incidencias registradas dentro de la categoría de emergencias críticas. |

### Niveles de gravedad

La aplicación admite cuatro niveles de gravedad:

- Crítica.
- Grave.
- Moderada.
- Leve.

Estos valores son seleccionados por los usuarios autorizados durante el registro de incidencias.

La plataforma no determina de manera independiente la gravedad médica ni genera diagnósticos.

### Gestión del estado de incidencias

Las interfaces documentadas de la aplicación incluyen los siguientes estados:

| Estado | Significado general |
| :--- | :--- |
| Activa | Incidencia visualizada como activa dentro de la interfaz operativa correspondiente. |
| Pendiente | Incidencia registrada pendiente de procesamiento posterior. |
| En seguimiento | Incidencia que cuenta con actividades de seguimiento documentadas. |
| Cerrada | Incidencia cuyo flujo de gestión ha concluido. |

La disponibilidad de los estados puede depender del módulo correspondiente y del flujo operativo.

### Flujo de corrección de incidencias

Los brigadistas pueden enviar solicitudes de corrección cuando se ha registrado información incorrecta dentro de una incidencia.

```mermaid
flowchart TD
    REPORT["Incidencia registrada"]
    REQUEST["Brigadista solicita correccion"]
    REVIEW["Administrador revisa solicitud"]
    DECISION{"Aprobar correccion?"}
    UPDATE["Aplicar cambios autorizados"]
    REJECT["Rechazar solicitud"]

    REPORT --> REQUEST
    REQUEST --> REVIEW
    REVIEW --> DECISION
    DECISION -->|Si| UPDATE
    DECISION -->|No| REJECT
```

El flujo de corrección separa las responsabilidades de registro de incidencias de las capacidades administrativas de modificación.

## Seguimiento médico y ciclo de vida de expedientes

Las incidencias médicas que requieren traslados hospitalarios se incorporan a un flujo especializado de seguimiento.

Los responsables de delegación pueden registrar múltiples actualizaciones asociadas con una misma incidencia.

Las categorías de actualización admitidas incluyen:

| Tipo de actualización | Propósito |
| :--- | :--- |
| Diagnóstico médico | Registrar información de diagnósticos proporcionados por profesionales de la salud. |
| Tratamiento médico | Registrar información de tratamientos proporcionados por profesionales de la salud. |
| Alta médica | Registrar información del alta médica y documentación de respaldo. |
| Incapacidad médica | Registrar si se indicó una incapacidad médica. |
| Evidencia documental | Adjuntar evidencia fotográfica asociada con el alta médica. |

El sistema proporciona una línea de tiempo cronológica de las actualizaciones del expediente.

### Reglas de negocio para el cierre de expedientes

El flujo documentado de cierre de expedientes requiere:

- Información del alta médica.
- Evidencia fotográfica correspondiente al alta médica.
- Revisión administrativa.
- Confirmación explícita del cierre del expediente.

Los responsables de delegación no disponen de funcionalidades para cerrar directamente los expedientes.

Una vez cerrado un expediente, el flujo documentado no permite volver a abrirlo ni registrar actualizaciones adicionales de seguimiento.

### Flujo de seguimiento médico

```mermaid
flowchart TD
    START["Registro de incidencia medica"]
    FOLIO["Generar folio unico"]
    TRANSFER{"Traslado hospitalario?"}

    LOCAL["Registrar atencion inicial"]
    FOLLOW["Incidencia en seguimiento"]

    DELEGATION["Responsable de delegacion"]
    UPDATES["Registrar diagnostico, tratamiento y alta"]
    TIMELINE["Historial cronologico del expediente"]

    REVIEW["Revision administrativa"]
    EVIDENCE{"Alta medica y evidencia disponibles?"}
    CLOSED["Cerrar expediente medico"]

    START --> FOLIO
    FOLIO --> TRANSFER

    TRANSFER -->|No| LOCAL
    TRANSFER -->|Si| FOLLOW

    FOLLOW --> DELEGATION
    DELEGATION --> UPDATES
    UPDATES --> TIMELINE

    TIMELINE --> REVIEW
    REVIEW --> EVIDENCE

    EVIDENCE -->|Si| CLOSED
    EVIDENCE -->|No| FOLLOW
```

El diagrama representa conceptualmente el flujo de seguimiento de incidencias que requieren traslados hospitalarios.

## Gestión de turnos

El módulo de brigadistas incorpora un ciclo de vida operativo de turnos.

Los estados de turno admitidos incluyen:

- Sin iniciar.
- Activo.
- Pausado.
- Finalizado.

El flujo documentado incluye:

- Asignación de turnos matutinos y vespertinos.
- Registro de inicio de turno.
- Pausa temporal de turno.
- Reanudación de turno.
- Finalización de turno.
- Vencimiento automático ocho horas después de su inicio.
- Restricciones sobre turnos activos simultáneos.
- Confirmación previa a la finalización definitiva del turno.

```mermaid
stateDiagram-v2
    state "Sin iniciar" as SinIniciar
    state "Activo" as Activo
    state "Pausado" as Pausado
    state "Finalizado" as Finalizado

    [*] --> SinIniciar
    SinIniciar --> Activo: Iniciar turno
    Activo --> Pausado: Pausar turno
    Pausado --> Activo: Reanudar turno
    Activo --> Finalizado: Finalizar turno
    Pausado --> Finalizado: Finalizar turno
    Activo --> Finalizado: Vencimiento automatico
    Pausado --> Finalizado: Vencimiento automatico
    Finalizado --> [*]
```

El diagrama de estados representa conceptualmente el ciclo de vida documentado de los turnos.

## Gestión de inventarios y recursos

El módulo de coordinadores de sede proporciona funcionalidades de gestión diaria de inventarios de recursos operativos y relacionados con la atención médica.

### Categorías de recursos

| Categoría | Descripción |
| :--- | :--- |
| Equipamiento operativo | Equipamiento y recursos requeridos en las sedes deportivas. |
| Insumos médicos | Materiales utilizados durante las actividades de atención médica. |
| Medicamentos | Cantidades disponibles de medicamentos dentro de la sede. |

### Flujo de inventarios

- Registro de cantidades iniciales de recursos.
- Validación de cantidades enteras mayores o iguales a cero.
- Registro opcional de observaciones de apertura.
- Restricción de un inventario inicial por día operativo.
- Bloqueo de la información inicial después de su registro.
- Registro de cantidades restantes de recursos.
- Registro opcional de observaciones de cierre.
- Confirmación del cierre del inventario.
- Prevención de modificaciones después del cierre del inventario.

El día operativo documentado comienza a las 6:00 a. m., utilizando la hora local de la Ciudad de México.

```mermaid
flowchart TD
    START["Inicio del dia operativo"]
    OPEN["Registrar inventario inicial"]
    VALIDATE{"Cantidades validas?"}
    LOCK["Guardar y bloquear inventario inicial"]
    ACTIVITY["Operaciones de la sede"]
    CLOSE["Registrar cantidades de cierre"]
    CONFIRM["Confirmar cierre de inventario"]
    FINAL["Inventario cerrado"]
    REPORT["Reporte de cierre diario"]

    START --> OPEN
    OPEN --> VALIDATE
    VALIDATE -->|No| OPEN
    VALIDATE -->|Si| LOCK
    LOCK --> ACTIVITY
    ACTIVITY --> CLOSE
    CLOSE --> CONFIRM
    CONFIRM --> FINAL
    FINAL --> REPORT
```

El inventario cerrado forma parte de la información incluida en los reportes operativos diarios de la sede.

## Comunicación operativa en tiempo real

La plataforma integra comunicación en tiempo real mediante WebSockets para facilitar la actualización dinámica de información entre las interfaces operativas y administrativas.

Esta funcionalidad facilita la comunicación entre coordinadores de sede, brigadistas y personal administrativo sin requerir la recarga manual de las páginas.

### Avisos de sede

Los coordinadores de sede pueden crear avisos que contienen:

- Título.
- Descripción.
- Nivel de prioridad.
- Estado activo o inactivo.

Los niveles de prioridad admitidos incluyen:

- Normal.
- Importante.
- Urgente.

Los avisos activos se visualizan en las interfaces correspondientes de los brigadistas.

El manual de usuario documenta la actualización de los avisos en tiempo real sin necesidad de recargar manualmente la página.

### Alertas administrativas

El panel administrativo incorpora una sección de alertas en tiempo real dentro de la aplicación para las incidencias registradas recientemente.

La comunicación en tiempo real se implementa mediante WebSockets, permitiendo actualizaciones dinámicas en las interfaces de la aplicación.

### Arquitectura de comunicación en tiempo real

```mermaid
flowchart LR
    ADMIN["Administrador"]
    COORD["Coordinador de sede"]
    BRIGADE["Brigadista"]

    FRONT["Interfaces Next.js"]
    WS["Comunicacion WebSocket"]
    BACK["Backend NestJS"]

    ADMIN <--> FRONT
    COORD <--> FRONT
    BRIGADE <--> FRONT

    FRONT <--> WS
    WS <--> BACK
```

El diagrama representa conceptualmente la arquitectura de comunicación bidireccional utilizada para facilitar las actualizaciones en tiempo real de la aplicación.

## Información geográfica y mapas de hospitales

La plataforma integra servicios de información geográfica mediante Leaflet y OpenStreetMap.

El módulo de mapas de hospitales permite:

- Visualización de hospitales de referencia registrados.
- Procesamiento de coordenadas geográficas.
- Visualización de marcadores interactivos de hospitales.
- Consulta de información de hospitales.
- Solicitud de ubicación del usuario cuando requiere consultar hospitales cercanos.
- Identificación de hospitales registrados cercanos.
- Apertura de rutas hacia hospitales en aplicaciones cartográficas externas.

La información de los hospitales se administra mediante el módulo administrativo.

La plataforma no se presenta como un sistema automatizado de despacho de emergencias ni de asignación de rutas de ambulancias.

## Aplicación web progresiva

La aplicación incorpora tecnologías de aplicaciones web progresivas (PWA) y Service Workers para proporcionar una experiencia web móvil instalable con funcionamiento sin conexión.

El proceso de instalación documentado admite las siguientes opciones:

| Plataforma | Navegador |
| :--- | :--- |
| Android | Google Chrome |
| Android / iOS | Brave, como alternativa documentada para la instalación |
| iOS | Safari |

La documentación de instalación explica cómo los usuarios pueden acceder a la aplicación web mediante un icono instalado en la pantalla de inicio de sus dispositivos móviles.

### Funcionamiento sin conexión

La aplicación web progresiva admite funcionamiento sin conexión, permitiendo a los usuarios acceder a las funcionalidades compatibles cuando la conectividad a internet no se encuentra disponible.

Esta capacidad resulta especialmente relevante en sedes deportivas distribuidas, donde la conectividad de red puede ser limitada o intermitente.

La aplicación combina la accesibilidad web tradicional con funcionalidades móviles instalables y soporte de funcionamiento sin conexión.

El alcance específico de las operaciones disponibles sin conexión y sus mecanismos de sincronización no se detalla en este portafolio.

## Servicios de correo electrónico e incorporación de usuarios

El proyecto incorporó servicios de correo electrónico mediante SMTP para facilitar las comunicaciones institucionales y la incorporación de usuarios autorizados a la aplicación.

La comunicación por correo electrónico se utilizó para distribuir la información necesaria para acceder y operar la plataforma de acuerdo con las responsabilidades asignadas a cada usuario.

### Gestión de correos electrónicos

- Configuración de servicios SMTP.
- Integración de servicios de correo electrónico.
- Gestión de destinatarios autorizados.
- Distribución de manuales de usuario específicos para cada rol.
- Distribución de información de acceso a la aplicación.
- Gestión de comunicaciones con los usuarios.

### Distribución de documentación por roles

El proceso de distribución de correos electrónicos consideró los cinco roles operativos de la plataforma:

- Administrador general.
- Doctor.
- Coordinador de sede.
- Responsable de delegación.
- Brigadista.

La documentación correspondiente y la información de acceso fueron distribuidas a los destinatarios autorizados de acuerdo con sus roles asignados.

### Flujo conceptual de distribución de correos electrónicos

```mermaid
flowchart TD
    USERS["Usuarios autorizados"]
    ROLES["Roles de usuario asignados"]
    DOCS["Manuales especificos por rol"]
    ACCESS["Informacion de acceso a la aplicacion"]

    EMAIL["Gestion de correos electronicos"]
    SMTP["Servicio de correo SMTP"]
    RECIPIENT["Destinatarios autorizados"]

    USERS --> ROLES
    ROLES --> DOCS
    USERS --> ACCESS

    DOCS --> EMAIL
    ACCESS --> EMAIL

    EMAIL --> SMTP
    SMTP --> RECIPIENT
```

El diagrama representa conceptualmente el flujo de comunicación con los usuarios y distribución de documentación.

Las credenciales SMTP, direcciones privadas de correo electrónico e información individual de acceso se excluyen intencionalmente de este portafolio.

## Generación de reportes y análisis estadístico

La plataforma incluye funcionalidades administrativas y específicas por sede para la generación de reportes en formato PDF.

### Reportes administrativos

- Reportes diarios de incidencias médicas.
- Reportes correspondientes a intervalos de fechas seleccionados.
- Estadísticas del total de incidencias.
- Indicadores de incidencias críticas y graves.
- Porcentajes de incidencias.
- Distribución por nivel de gravedad.
- Distribución por estado de incidencias.
- Tablas de registros de incidencias.

### Reportes de cierre diario de sede

Los coordinadores de sede pueden generar reportes operativos que contienen:

- Información de la sede.
- Cantidades iniciales del inventario.
- Cantidades de cierre del inventario, cuando se encuentran disponibles.
- Observaciones de inventario.
- Incidencias registradas durante el día.
- Indicadores del estado de incidencias.
- Observaciones del coordinador.

Se requiere contar con un inventario registrado antes de generar el PDF de cierre diario de la sede.

Si el cierre del inventario permanece pendiente, el documento generado indica dicha condición.

## Tecnologías utilizadas

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

### Base de datos

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

### Tecnologías de aplicaciones web progresivas

![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Service Workers](https://img.shields.io/badge/Service_Workers-2563EB?style=flat-square)
![Offline Support](https://img.shields.io/badge/Funcionamiento-Offline-2EA44F?style=flat-square)

### Tecnologías geográficas

![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)
![Geolocalización](https://img.shields.io/badge/Geolocalización-0891B2?style=flat-square)

### Tecnologías de autenticación y seguridad

![bcrypt](https://img.shields.io/badge/bcrypt-475569?style=flat-square)
![Crypto](https://img.shields.io/badge/Crypto-475569?style=flat-square)

### Comunicación en tiempo real

![WebSockets](https://img.shields.io/badge/WebSockets-2563EB?style=flat-square)
![Tiempo real](https://img.shields.io/badge/Comunicación-Tiempo_Real-0891B2?style=flat-square)

### Servicios de correo electrónico

![SMTP](https://img.shields.io/badge/SMTP-475569?style=flat-square)
![Servicios de correo](https://img.shields.io/badge/Servicios_de_Correo-EA580C?style=flat-square)
![Incorporación de usuarios](https://img.shields.io/badge/User_Onboarding-2563EB?style=flat-square)

### Generación de reportes

![Reportes PDF](https://img.shields.io/badge/Reportes_PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Visualización de datos](https://img.shields.io/badge/Visualización_de_Datos-2563EB?style=flat-square)

### Infraestructura y herramientas de desarrollo

![Servidor institucional](https://img.shields.io/badge/Servidor_institucional-TecNM_Colima-1B396A?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Arquitectura del sistema

La plataforma sigue una arquitectura conceptual cliente-servidor que integra interfaces específicas por roles, servicios backend, persistencia de datos, tecnologías web progresivas, comunicación en tiempo real y servicios geográficos.

El proyecto también incorpora servicios de correo electrónico utilizados para la comunicación institucional y la distribución de información de acceso y documentación.

```mermaid
flowchart TD
    ADMIN["Administrador general"]
    DOCTOR["Doctor"]
    VENUE["Coordinador de sede"]
    DELEGATION["Responsable de delegacion"]
    BRIGADE["Brigadista"]

    FRONT["Aplicacion web Next.js"]
    PWA["PWA y Service Workers"]
    OFFLINE["Funcionamiento sin conexion"]

    BACK["Backend NestJS"]
    DATABASE[("MongoDB")]
    WS["WebSockets"]

    MAP["Leaflet"]
    OSM["OpenStreetMap"]

    EMAIL["Gestion de correos electronicos"]
    SMTP["Servicio de correo SMTP"]
    RECIPIENT["Destinatarios autorizados"]

    ADMIN --> FRONT
    DOCTOR --> FRONT
    VENUE --> FRONT
    DELEGATION --> FRONT
    BRIGADE --> FRONT

    FRONT --- PWA
    PWA --- OFFLINE

    FRONT <--> BACK
    BACK <--> DATABASE

    FRONT <--> WS
    WS <--> BACK

    FRONT --> MAP
    MAP --> OSM

    EMAIL --> SMTP
    SMTP --> RECIPIENT
```

Este diagrama representa una visión arquitectónica conceptual de alto nivel basada en las tecnologías utilizadas en el proyecto.

Los endpoints internos, configuraciones de bases de datos y detalles privados de infraestructura institucional se excluyen intencionalmente.

## Modelo conceptual de datos

La aplicación gestiona entidades operativas e informativas asociadas con el registro de incidencias médicas, la coordinación de personal y la administración de sedes.

```mermaid
erDiagram
    INSTITUCION ||--o{ USUARIO : vincula
    INSTITUCION ||--o{ INCIDENCIA : agrupa

    SEDE ||--o{ INCIDENCIA : contextualiza
    SEDE ||--o{ INVENTARIO : mantiene
    SEDE ||--o{ AVISO : publica

    USUARIO ||--o{ INCIDENCIA : reporta
    USUARIO ||--o{ TURNO : gestiona

    INCIDENCIA ||--o{ ACTUALIZACION_SEGUIMIENTO : contiene
    INCIDENCIA ||--o{ SOLICITUD_CORRECCION : recibe

    INVENTARIO ||--o{ RECURSO_INVENTARIO : contiene
```

| Entidad | Responsabilidad general |
| :--- | :--- |
| Usuario | Información de cuentas autorizadas y roles operativos. |
| Institución | Institución tecnológica participante o delegación. |
| Sede | Sede deportiva y contexto operativo. |
| Incidencia | Información registrada de emergencias médicas. |
| Actualización de seguimiento | Información cronológica asociada con un expediente médico. |
| Solicitud de corrección | Solicitud de modificación de información registrada previamente. |
| Turno | Estado de actividad operativa del personal brigadista. |
| Inventario | Registro diario de recursos de una sede. |
| Recurso de inventario | Cantidades de apertura y cierre de recursos individuales. |
| Aviso | Comunicación operativa asociada con una sede. |
| Hospital | Información de hospitales de referencia y coordenadas geográficas. |
| Protocolo | Contenido de protocolos de emergencia y documentación visual de respaldo. |

El diagrama representa relaciones conceptuales de negocio y no la estructura física de las colecciones de MongoDB.

## Infraestructura de despliegue

La aplicación fue desplegada utilizando infraestructura institucional proporcionada por el TecNM Colima.

| Componente | Tecnología |
| :--- | :--- |
| Frontend web | Next.js |
| Capacidades web progresivas | PWA / Service Workers |
| Funcionamiento sin conexión | PWA / Service Workers |
| Servicios backend | NestJS |
| Base de datos | MongoDB |
| Comunicación en tiempo real | WebSockets |
| Comunicación por correo electrónico | SMTP |
| Visualización geográfica | Leaflet |
| Información geográfica | OpenStreetMap |
| Infraestructura de alojamiento | Servidor institucional del TecNM Colima |

```mermaid
flowchart TD
    USER["Usuarios web y moviles autorizados"]

    subgraph INSTITUTION["Infraestructura institucional TecNM Colima"]
        WEB["Aplicacion web Next.js"]
        BACK["Servicios backend NestJS"]
        DB[("MongoDB")]
    end

    MAP["Servicios cartograficos externos"]

    USER --> WEB
    WEB <--> BACK
    BACK <--> DB
    WEB --> MAP
```

**Estado del despliegue:** Anteriormente desplegado — Evento finalizado.

El despliegue institucional se encuentra actualmente inactivo tras la conclusión del evento deportivo nacional.

Las direcciones privadas de infraestructura, configuraciones de red, credenciales de bases de datos y detalles de acceso institucional se excluyen intencionalmente de esta documentación.

## Créditos de desarrollo y del proyecto

| Colaborador | Responsabilidad |
| :--- | :--- |
| **Ramón Torres Barajas** | Desarrollo Full Stack colaborativo de la plataforma institucional de gestión de incidencias médicas, además de actividades de gestión de comunicaciones mediante servicios SMTP y distribución de documentación e información de acceso. |
| Mariana Alejandra Anguiano Tirado | Desarrollo Full Stack colaborativo de la plataforma institucional de gestión de incidencias médicas. |

La implementación completa del software representa un trabajo de desarrollo colaborativo.

Las evidencias de contribuciones individuales documentan la participación personal sin atribuir autoría exclusiva sobre los módulos compartidos.

## Código fuente

Los repositorios originales del código fuente se mantienen dentro de la organización de GitHub del TecNM Colima.

| Repositorio | Descripción |
| :--- | :--- |
| [Frontend institucional](https://github.com/tecnm-colima/www-deportivo-salud-front) | Frontend desarrollado mediante Next.js y funcionalidades de aplicación web progresiva. |
| [Backend institucional](https://github.com/tecnm-colima/www-deportivo-salud-back) | Servicios backend desarrollados mediante NestJS y funcionalidades de la aplicación. |

La propiedad de los repositorios y sus permisos de acceso son administrados por la institución.

Este portafolio no reproduce ni redistribuye el código fuente institucional.

## Evidencia de contribuciones en GitHub

Las siguientes evidencias documentan mis contribuciones técnicas
individuales al desarrollo colaborativo del Sistema de Gestión
de Incidencias Médicas del Nacional Deportivo TecNM 2026.

### Contribuciones frontend — Next.js

<details>
<summary><strong>Ver historial de contribuciones frontend</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-frontend-commits.png" width="900"/>
  <img src="./assets/contributions/02-frontend-commits.png" width="900"/>
  <img src="./assets/contributions/03-frontend-commits.png" width="900"/>
</p>

</details>

[Consultar historial de commits del frontend](https://github.com/tecnm-colima/www-deportivo-salud-front/commits?author=Torresszz)

### Contribuciones backend — NestJS

<details>
<summary><strong>Ver historial de contribuciones backend</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-backend-commits.png" width="900"/>
  <img src="./assets/contributions/02-backend-commits.png" width="900"/>
  <img src="./assets/contributions/03-backend-commits.png" width="900"/>
</p>

</details>

[Consultar historial de commits del backend](https://github.com/tecnm-colima/www-deportivo-salud-back/commits?author=Torresszz)

### Alcance de las evidencias y acceso institucional

El historial de contribuciones documenta mi participación individual
en el proceso de desarrollo colaborativo del software.

La plataforma completa fue desarrollada conjuntamente por Ramón
Torres Barajas y Mariana Alejandra Anguiano Tirado.

Estas contribuciones no implican autoría exclusiva sobre los módulos
compartidos ni propiedad sobre el software institucional.

El acceso a los repositorios originales está sujeto a los permisos
institucionales correspondientes.

En esta sección no se reproduce código fuente confidencial,
expedientes médicos, información personal ni configuraciones
privadas del sistema.

## Validación del proyecto y documentación de usuario

Las funcionalidades de la aplicación fueron documentadas mediante manuales de usuario institucionales preparados durante el periodo de desarrollo.

La documentación disponible revisada para este portafolio incluye:

| Documento | Versión | Fecha | Páginas |
| :--- | :---: | :---: | :---: |
| Manual de usuario del Administrador General | 1.0 | 7 de octubre de 2026 | 34 |
| Manual de usuario del Brigadista | 1.0 | 7 de octubre de 2026 | 20 |
| Manual de usuario del Coordinador de Sede | 1.0 | 7 de octubre de 2026 | 24 |
| Manual de usuario del Responsable de Delegación | 1.0 | 7 de octubre de 2026 | 15 |
| Manual de descarga e instalación de la aplicación | 1.0 | 9 de octubre de 2026 | 11 |
| **Total** | | | **104** |

La documentación disponible describe los flujos de funcionamiento de la aplicación, interfaces de usuario, restricciones operativas, funcionalidades de generación de reportes y responsabilidades específicas de cada rol.

El manual de instalación utiliza imágenes de la aplicación de rastreo de transporte para ilustrar el procedimiento equivalente de instalación del módulo de salud.

No se contó con un manual específico del rol Doctor dentro de la documentación revisada para este portafolio.

La documentación se utiliza para respaldar la descripción técnica de las funcionalidades implementadas.

No se afirman resultados de pruebas formales de rendimiento, auditorías independientes de seguridad ni validaciones clínicas.

## Participación institucional y académica

El proyecto fue desarrollado dentro de un contexto institucional y académico para apoyar la gestión de incidencias médicas durante el Nacional Deportivo TecNM 2026, realizado en Colima, México.

La participación en este proyecto proporcionó experiencia práctica en:

- Ingeniería de software colaborativa.
- Desarrollo de software institucional.
- Gestión de información relacionada con la atención médica.
- Flujos de aplicación basados en roles.
- Sistemas de coordinación operativa.
- Desarrollo de aplicaciones web progresivas.
- Desarrollo de aplicaciones web con funcionamiento sin conexión.
- Integración de comunicación en tiempo real mediante WebSockets.
- Integración de servicios de correo electrónico mediante SMTP.
- Gestión de comunicaciones institucionales por correo electrónico.
- Incorporación de usuarios y distribución de documentación específica por roles.
- Integración de información geográfica.
- Desarrollo de paneles estadísticos.
- Generación automatizada de documentos.
- Despliegue en infraestructura institucional.

El reconocimiento institucional formal se encuentra pendiente y podrá incorporarse al portafolio cuando esté disponible.

## Documentación y evidencias

Esta sección del portafolio documenta el alcance general, la
arquitectura funcional, las tecnologías utilizadas y el desarrollo
colaborativo de la plataforma institucional de gestión de
incidencias médicas.

### Evidencias disponibles

- [Evidencia de contribuciones en GitHub](#evidencia-de-contribuciones-en-github).
- Tres capturas del historial de contribuciones frontend.
- Tres capturas del historial de contribuciones backend.
- [Arquitectura del sistema](#arquitectura-del-sistema).
- [Modelo conceptual de datos](#modelo-conceptual-de-datos).
- Diagramas de flujos de funcionamiento.
- [Validación del proyecto y documentación de usuario](#validación-del-proyecto-y-documentación-de-usuario).
- Referencias a los repositorios institucionales originales.

### Documentación institucional de usuario

Se consultaron cinco documentos institucionales, que comprenden
104 páginas, para preparar la descripción funcional del sistema.

Los manuales de usuario originales y las capturas de las interfaces
de la aplicación se excluyen intencionalmente de este portafolio
para respetar la confidencialidad institucional y la coautoría.

### Reconocimiento institucional

El reconocimiento institucional formal se encuentra pendiente
y podrá incorporarse al portafolio cuando esté disponible.

### Alcance de las evidencias

Las evidencias publicadas del historial de contribuciones en
GitHub documentan mi participación individual en el desarrollo
colaborativo de la plataforma.

En este portafolio no se reproduce información institucional
confidencial ni expedientes médicos.

## Propiedad intelectual y confidencialidad institucional

El Sistema de Gestión de Incidencias Médicas del Nacional Deportivo TecNM fue desarrollado como un proyecto institucional y académico colaborativo.

Esta sección del portafolio reconoce las contribuciones de Ramón Torres Barajas y Mariana Alejandra Anguiano Tirado.

Los repositorios originales del código fuente permanecen sujetos a las condiciones institucionales de propiedad y acceso.

Los expedientes médicos, información de participantes, documentación de altas médicas, datos personales, credenciales, información privada de correos electrónicos, código fuente confidencial y configuraciones privadas de infraestructura institucional no se reproducen en este portafolio.

La documentación no afirma la existencia de certificaciones clínicas independientes, certificaciones de cumplimiento normativo ni capacidades automatizadas de toma de decisiones médicas.

El propósito de esta sección del portafolio es documentar la experiencia profesional de desarrollo de software sin comprometer la confidencialidad institucional ni la privacidad de las personas.

---

<div align="center">

**Nacional Deportivo TecNM · Gestión de Incidencias Médicas · 2026**

Documentado por Ramón Torres Barajas

[Portafolio profesional](../../../README.es.md)

</div>
