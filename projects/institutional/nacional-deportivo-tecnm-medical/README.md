
<div align="center">

# Nacional Deportivo TecNM 2026

### Medical Incident Management System

![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)
![Type](https://img.shields.io/badge/Project-Collaborative-2563EB?style=flat-square)
![Year](https://img.shields.io/badge/Year-2026-64748B?style=flat-square)
![Category](https://img.shields.io/badge/Category-HealthTech-DC2626?style=flat-square)
![Institution](https://img.shields.io/badge/Institution-TecNM-1B396A?style=flat-square)
![PWA](https://img.shields.io/badge/Application-PWA-5A0FC8?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Event_Concluded-64748B?style=flat-square)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

The Nacional Deportivo TecNM 2026 Medical Incident Management System is an institutional web platform developed to support the registration, monitoring, statistical analysis and operational coordination of medical incidents occurring during the national sports event hosted in Colima, Mexico.

The platform centralizes medical incident information across participating institutions, sports disciplines and event venues.

It integrates administrative dashboards, emergency reporting, hospital transfer follow-up, personnel coordination, shift management, medical resource inventory control, interactive hospital maps and automated PDF report generation.

The application provides five differentiated user roles and incorporates Progressive Web App (PWA) technologies, including Service Workers and offline functionality, to facilitate access from mobile devices.

The platform also integrates WebSocket-based real-time communication and SMTP email services to support operational notifications and user onboarding through the distribution of role-specific manuals and access information.

The complete software implementation was developed collaboratively by Ramón Torres Barajas and Mariana Alejandra Anguiano Tirado.

Development took place between June 4 and October 16, 2026.

## Project Information

| Field | Details |
| :--- | :--- |
| Project name | Nacional Deportivo TecNM — Medical Incident Management System |
| Institutional classification | Institutional and academic project |
| Development type | Collaborative |
| Category | HealthTech / EventTech |
| Institution | Tecnológico Nacional de México |
| Host location | Colima, Mexico |
| Development start | June 4, 2026 |
| Development completion | October 16, 2026 |
| Primary role | Full Stack & PWA Developer |
| Application type | Web Application / Progressive Web App |
| User roles | 5 |
| Frontend | Next.js |
| Backend | NestJS |
| Database | MongoDB |
| PWA technologies | Service Workers |
| Offline functionality | Supported |
| Real-time communication | WebSockets |
| Email communication | SMTP |
| User onboarding | Role-specific manuals and access information distribution |
| Mapping technologies | Leaflet and OpenStreetMap |
| Security technologies | bcrypt and Crypto |
| Infrastructure | TecNM Colima institutional server |
| Development status | Completed |
| Deployment status | Previously deployed, inactive following the event |

## Problem & Proposed Solution

The organization of a national sports event requires effective coordination between medical personnel, emergency response teams, venue coordinators and representatives of participating institutions.

Medical incidents may occur across multiple sports venues or outside designated event facilities, creating a need for centralized reporting and structured follow-up.

The project addressed these operational requirements through a unified digital platform designed to:

- Centralize medical incident records.
- Associate incidents with venues, sports disciplines and participating institutions.
- Facilitate emergency reporting.
- Monitor incidents requiring hospital transfers.
- Maintain chronological medical follow-up records.
- Coordinate emergency response personnel.
- Manage venue equipment and medical supplies.
- Provide geographic information about registered hospitals.
- Generate operational reports and statistical indicators.
- Facilitate mobile access through Progressive Web App technologies.

The platform supports medical incident information management and operational coordination. It is not presented as an automated medical diagnosis or clinical decision-making system.

## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack & PWA Developer**

I participated in the complete collaborative development of the institutional platform alongside Mariana Alejandra Anguiano Tirado.

The project involved frontend development, backend services, database integration, differentiated user interfaces, operational workflows, geographic services and institutional deployment.

### Collaborative Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Architecture | Collaborative design and organization of the institutional platform. |
| Frontend Development | Development of role-specific web interfaces using Next.js. |
| Backend Development | Development of application services using NestJS. |
| Database Integration | Integration of MongoDB for application data persistence. |
| Authentication | Implementation of credential-based authentication functionality. |
| User Roles | Development of differentiated functionality for five user roles. |
| Emergency Reporting | Implementation of structured medical incident registration workflows. |
| Incident Management | Development of incident consultation, filtering and editing functionality. |
| Approval Workflows | Implementation of incident correction request management. |
| Medical Follow-up | Development of hospital transfer follow-up and chronological case history functionality. |
| Business Rules | Implementation of operational restrictions, validation rules and case closure requirements. |
| Statistical Dashboards | Development of incident indicators and statistical visualizations. |
| Personnel Coordination | Development of venue personnel assignment and consultation functionality. |
| Shift Management | Implementation of shift status and lifecycle management. |
| Inventory Management | Development of daily opening and closing inventory workflows. |
| Geographic Services | Integration of interactive hospital maps using Leaflet and OpenStreetMap. |
| Progressive Web App | Integration of PWA technologies, Service Workers and offline functionality. |
| Real-Time Communication | Integration of WebSocket-based communication for real-time operational updates. |
| Email Services | Integration and configuration of SMTP email services. |
| PDF Generation | Development of administrative and operational report generation functionality. |
| Institutional Deployment | Participation in deployment within institutional infrastructure. |
| Version Control | Collaborative source code management using Git and GitHub. |

All project modules were developed collaboratively.

No exclusive individual authorship of specific modules is claimed in this portfolio.

Individual GitHub contributions may be presented as evidence of my participation in the collaborative development process.

### Additional Responsibilities — Email Services & User Onboarding

As part of my responsibilities within the collaborative project, I also worked on the configuration and use of SMTP email services and the management of user communications.

These responsibilities included:

- SMTP email service configuration and integration.
- Management of email communications for authorized users.
- Distribution of role-specific user manuals.
- Distribution of application access information.
- Coordination of email recipients according to their assigned operational roles.
- Support for institutional user onboarding.

These activities complemented the collaborative software development process and supported the operational adoption of the platform during the national sports event.

## Main Features

### Authentication & Account Management

- Credential-based user authentication.
- Five differentiated user roles.
- Role-specific application interfaces.
- Administrative user registration.
- User profile consultation.
- Password modification.
- Account activation and deactivation.
- Session termination.

### General Administrator

The administrative module provides centralized supervision of medical incidents, personnel, venues, hospitals and emergency protocols.

#### Statistical Dashboard

The administrative dashboard includes indicators for:

- Total registered incidents.
- Critical incidents.
- Incidents under follow-up.
- Closed incidents.
- Reports submitted by brigade members.
- Reports submitted by delegation coordinators.
- Incident distribution by sports discipline.
- Incident distribution by participating institution.

The dashboard also includes recent incident records and an in-application real-time alert panel.

#### Incident Management

- General incident consultation.
- Manual incident registration.
- Detailed incident visualization.
- Incident information editing.
- Filtering by incident identifier.
- Filtering by venue.
- Filtering by date.
- Filtering by emergency type.
- Filtering by severity.
- Filtering by incident status.
- Filtering by reporting role.
- Filtering by pending correction requests.
- Approval or rejection of incident correction requests.

#### Personnel Management

- Registration of authorized users.
- Consultation of registered personnel.
- Filtering by user role.
- User information modification.
- Account activation and deactivation.
- Administrative password modification.
- User removal.
- Assignment of operational responsibilities.

#### Venue Management

- Sports venue registration.
- Venue information consultation.
- Venue information modification.
- Assignment of venue coordinators.
- Assignment of brigade members.
- Registration of paramedics and other healthcare personnel.
- Registration of ambulance identification information.
- Venue removal.

#### Hospital Management

- Registration of reference hospitals.
- Public and private hospital classification.
- Hospital contact information management.
- Geographic coordinate registration.
- External map link registration.
- Hospital information modification.
- Hospital activation and deactivation.

#### Emergency Protocol Management

- Registration of emergency protocol images.
- Protocol title and description management.
- Protocol visualization.
- Protocol modification.
- Protocol removal.
- Distribution of available protocols to brigade member interfaces.

### Doctor Module

The Doctor role provides a dedicated interface for consulting medical incidents.

The role is intended for medical personnel involved in the event.

Detailed role-specific permissions are not enumerated in this portfolio because a dedicated Doctor user manual was not included in the available documentation.

### Emergency Response Brigade Member

The brigade member module supports emergency reporting and operational activities at assigned sports venues.

Main capabilities include:

- Registration of medical emergencies.
- Structured emergency classification.
- Incident severity registration.
- Initial assistance registration.
- Automatic generation of unique incident identifiers.
- Consultation of individually submitted reports.
- Submission of incident correction requests.
- Consultation of incident status.
- Shift initiation.
- Shift suspension.
- Shift resumption.
- Shift completion.
- Automatic shift expiration.
- Consultation of venue announcements.
- Real-time updates of active venue announcements.
- Consultation of emergency protocols.
- Personal profile and password management.

Brigade members cannot directly modify previously registered incidents.

Corrections are submitted through a dedicated request workflow for administrative review.

### Venue Coordinator

The venue coordinator module supports operational supervision and resource management at assigned sports venues.

Main capabilities include:

- Registration of medical emergencies.
- Consultation of venue-specific incidents.
- Consultation of assigned brigade personnel.
- Monitoring of personnel activity status.
- Registration of daily opening inventory.
- Registration of daily closing inventory.
- Management of equipment and medical supply quantities.
- Registration of inventory observations.
- Creation of venue announcements.
- Announcement priority classification.
- Announcement activation and deactivation.
- Announcement removal.
- Consultation of daily operational summaries.
- Generation of daily closure PDF reports.

### Delegation Coordinator

The delegation coordinator module supports representatives of participating technological institutions.

Main capabilities include:

- Consultation of incidents associated with the assigned delegation.
- Filtering of delegation incidents and individually submitted reports.
- Registration of emergencies outside sports venues.
- Consultation of registered hospitals through interactive maps.
- Geographic location consultation.
- Identification of nearby registered hospitals.
- Opening hospital directions in external mapping applications.
- Monitoring of incidents requiring hospital transfers.
- Registration of medical diagnosis updates provided by healthcare professionals.
- Registration of prescribed treatment information.
- Registration of medical discharge information.
- Registration of medical incapacity information.
- Attachment of photographic discharge documentation.
- Consultation of chronological case history.

The delegation coordinator cannot directly close a medical case.

Final case closure is performed through the administrative review workflow.

## User Roles & Responsibilities

| Role | Main Capabilities |
| :--- | :--- |
| General Administrator | Global supervision, statistics, incident management, personnel administration and case closure. |
| Doctor | Consultation of medical incidents through a dedicated interface. |
| Venue Coordinator | Venue emergency registration, personnel consultation, inventory management, announcements and daily closure reporting. |
| Delegation Coordinator | Delegation incident consultation, off-venue emergency registration, hospital maps and hospital transfer follow-up. |
| Emergency Response Brigade Member | Emergency reporting, correction requests, shift management and operational information consultation. |

The platform provides differentiated functionality according to the operational responsibilities of each user role.

## Medical Incident Management

### Structured Emergency Registration

The platform provides structured forms for registering medical incidents.

The information model includes:

- Sports venue or off-venue context.
- Participating institution or delegation.
- Sports discipline.
- Responsible coach information.
- Affected participant information.
- State of consciousness.
- Emergency classification.
- Specific emergency category.
- Optional emergency description.
- Severity level.
- Initial assistance performed.

Available emergency options are dynamically presented according to the selected emergency classification.

A unique incident identifier is generated following successful registration.

### Emergency Classification

| Classification | Description |
| :--- | :--- |
| Medical | Incidents classified within the medical emergency category. |
| Traumatic | Incidents associated with traumatic injuries. |
| Critical | Incidents registered within the critical emergency category. |

### Severity Levels

The application supports four severity levels:

- Critical.
- Severe.
- Moderate.
- Mild.

These values are selected by authorized users during incident registration.

The platform does not independently determine medical severity or generate diagnoses.

### Incident Status Management

The documented application interfaces include the following incident states:

| Status | General Meaning |
| :--- | :--- |
| Active | Incident displayed as active within the corresponding operational interface. |
| Pending | Registered incident pending further processing. |
| Under Follow-up | Incident undergoing documented follow-up activities. |
| Closed | Incident whose documented case workflow has been completed. |

Status availability may depend on the corresponding module and operational workflow.

### Incident Correction Workflow

Brigade members can submit correction requests when inaccurate information has been entered in an incident record.

```mermaid
flowchart TD
    REPORT["Registered Incident"]
    REQUEST["Brigade Member Requests Correction"]
    REVIEW["Administrator Reviews Request"]
    DECISION{"Approve Correction?"}
    UPDATE["Apply Authorized Changes"]
    REJECT["Reject Request"]

    REPORT --> REQUEST
    REQUEST --> REVIEW
    REVIEW --> DECISION
    DECISION -->|Yes| UPDATE
    DECISION -->|No| REJECT
```

The correction workflow separates incident reporting responsibilities from administrative modification capabilities.

## Medical Follow-up & Case Lifecycle

Medical incidents requiring hospital transfers are included in a dedicated follow-up workflow.

Delegation coordinators can register multiple updates associated with the same incident.

Supported update categories include:

| Update Type | Purpose |
| :--- | :--- |
| Medical Diagnosis | Record diagnosis information provided by healthcare professionals. |
| Medical Treatment | Record treatment information provided by healthcare professionals. |
| Medical Discharge | Record discharge information and supporting documentation. |
| Medical Incapacity | Record whether medical incapacity was indicated. |
| Supporting Evidence | Attach photographic documentation associated with medical discharge. |

The system provides a chronological timeline of case updates.

### Case Closure Business Rules

The documented case closure workflow requires:

- Medical discharge information.
- Supporting photographic discharge documentation.
- Administrative review.
- Explicit confirmation of case closure.

Delegation coordinators do not have direct case closure functionality.

Once a case is closed, the documented workflow does not allow it to be reopened or receive additional follow-up updates.

### Medical Follow-up Workflow

```mermaid
flowchart TD
    START["Medical Incident Registration"]
    FOLIO["Generate Unique Incident Identifier"]
    TRANSFER{"Hospital Transfer?"}

    LOCAL["Record Initial Assistance"]
    FOLLOW["Incident Under Follow-up"]

    DELEGATION["Delegation Coordinator"]
    UPDATES["Record Diagnosis, Treatment and Discharge"]
    TIMELINE["Chronological Case History"]

    REVIEW["Administrative Review"]
    EVIDENCE{"Discharge Information and Evidence Available?"}
    CLOSED["Close Medical Case"]

    START --> FOLIO
    FOLIO --> TRANSFER

    TRANSFER -->|No| LOCAL
    TRANSFER -->|Yes| FOLLOW

    FOLLOW --> DELEGATION
    DELEGATION --> UPDATES
    UPDATES --> TIMELINE

    TIMELINE --> REVIEW
    REVIEW --> EVIDENCE

    EVIDENCE -->|Yes| CLOSED
    EVIDENCE -->|No| FOLLOW
```

The diagram represents the conceptual hospital transfer follow-up workflow.

## Shift Management

The brigade member module incorporates an operational shift lifecycle.

Supported shift states include:

- Not started.
- Active.
- Paused.
- Completed.

The documented workflow includes:

- Morning and afternoon shift assignments.
- Shift start registration.
- Temporary shift suspension.
- Shift resumption.
- Shift completion.
- Automatic expiration eight hours after initiation.
- Restrictions on simultaneous active shifts.
- Confirmation before definitive shift completion.

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Active: Start shift
    Active --> Paused: Pause shift
    Paused --> Active: Resume shift
    Active --> Completed: Complete shift
    Paused --> Completed: Complete shift
    Active --> Completed: Automatic expiration
    Paused --> Completed: Automatic expiration
    Completed --> [*]
```

The state diagram represents the documented shift lifecycle at a conceptual level.

## Inventory & Resource Management

The venue coordinator module provides daily inventory management for operational and healthcare-related resources.

### Resource Categories

| Category | Description |
| :--- | :--- |
| Operational Equipment | Equipment and resources required at sports venues. |
| Medical Supplies | Materials used for medical assistance activities. |
| Medication Supplies | Medication inventory quantities available at the venue. |

### Inventory Workflow

- Registration of initial resource quantities.
- Validation of non-negative integer quantities.
- Optional opening observations.
- Restriction to one inventory opening per operational day.
- Locking of opening inventory information after submission.
- Registration of remaining resource quantities.
- Optional closing observations.
- Confirmation of inventory closure.
- Prevention of modification following inventory closure.

The documented operational day begins at 6:00 AM, using Mexico City local time.

```mermaid
flowchart TD
    START["Operational Day"]
    OPEN["Register Opening Inventory"]
    VALIDATE{"Valid Resource Quantities?"}
    LOCK["Save and Lock Opening Inventory"]
    ACTIVITY["Venue Operations"]
    CLOSE["Register Closing Quantities"]
    CONFIRM["Confirm Inventory Closure"]
    FINAL["Closed Inventory"]
    REPORT["Daily Closure Report"]

    START --> OPEN
    OPEN --> VALIDATE
    VALIDATE -->|No| OPEN
    VALIDATE -->|Yes| LOCK
    LOCK --> ACTIVITY
    ACTIVITY --> CLOSE
    CLOSE --> CONFIRM
    CONFIRM --> FINAL
    FINAL --> REPORT
```

The closed inventory becomes part of the venue's daily operational reporting information.

## Real-Time Operational Communication

The platform integrates WebSocket-based real-time communication to support dynamic information updates between operational and administrative interfaces.

This functionality facilitates communication between venue coordinators, brigade members and administrative personnel without requiring manual page refresh.

### Venue Announcements

Venue coordinators can create announcements containing:

- Title.
- Description.
- Priority level.
- Active or inactive status.

Supported priority levels include:

- Normal.
- Important.
- Urgent.

Active announcements are displayed in the corresponding brigade member interfaces.

The user manual documents real-time updates without requiring manual page refresh.

### Administrative Alerts

The administrative dashboard includes an in-application real-time alert panel for newly registered incidents.

Real-time communication is implemented using WebSockets, enabling dynamic updates within the application interfaces.

### Real-Time Communication Architecture

```mermaid
flowchart LR
    ADMIN["Administrator"]
    COORD["Venue Coordinator"]
    BRIGADE["Brigade Member"]

    FRONT["Next.js Interfaces"]
    WS["WebSocket Communication"]
    BACK["NestJS Backend"]

    ADMIN <--> FRONT
    COORD <--> FRONT
    BRIGADE <--> FRONT

    FRONT <--> WS
    WS <--> BACK
```

The diagram represents the conceptual bidirectional communication architecture used to support real-time application updates.

## Geographic Information & Hospital Mapping

The platform integrates geographic information services using Leaflet and OpenStreetMap.

The hospital mapping module supports:

- Visualization of registered reference hospitals.
- Geographic coordinate processing.
- Interactive hospital markers.
- Hospital information consultation.
- User location requests when nearby hospital information is needed.
- Identification of nearby registered hospitals.
- Opening hospital directions in external map applications.

Hospital information is maintained through the administrative module.

The platform is not presented as an automated emergency dispatch or ambulance routing system.

## Progressive Web Application

The application incorporates Progressive Web App (PWA) technologies and Service Workers to provide an installable mobile web experience with offline functionality.

The documented installation process supports:

| Platform | Browser |
| :--- | :--- |
| Android | Google Chrome |
| Android / iOS | Brave, as documented for the installation workflow |
| iOS | Safari |

The installation documentation explains how users can access the web application through a home screen application icon.

### Offline Functionality

The Progressive Web App supports offline operation, allowing users to access supported application functionality when internet connectivity is unavailable.

This capability is particularly relevant in distributed sports venues where network connectivity may be limited or intermittent.

The application combines traditional web accessibility with installable mobile functionality and offline support.

## Email Services & User Onboarding

The project incorporated SMTP email services to support institutional communications and the onboarding of authorized application users.

Email communication was used to distribute the information required for users to access and operate the platform according to their assigned responsibilities.

### Email Management

- SMTP service configuration.
- Email service integration.
- Management of authorized recipients.
- Distribution of role-specific user manuals.
- Distribution of application access information.
- User communication management.

### Role-Specific Documentation Distribution

The email distribution process considered the five operational roles of the platform:

- General Administrator.
- Doctor.
- Venue Coordinator.
- Delegation Coordinator.
- Emergency Response Brigade Member.

The corresponding documentation and access information were distributed to authorized recipients according to their assigned roles.

### Conceptual Email Distribution Workflow

```mermaid
flowchart TD
    USERS["Authorized Users"]
    ROLES["Assigned User Roles"]
    DOCS["Role-Specific User Manuals"]
    ACCESS["Application Access Information"]

    EMAIL["Email Management"]
    SMTP["SMTP Email Service"]
    RECIPIENT["Authorized Recipients"]

    USERS --> ROLES
    ROLES --> DOCS
    USERS --> ACCESS

    DOCS --> EMAIL
    ACCESS --> EMAIL

    EMAIL --> SMTP
    SMTP --> RECIPIENT
```

The diagram represents the conceptual user communication and documentation distribution workflow.

SMTP credentials, private email addresses and individual access information are intentionally excluded from this portfolio.

## Reporting & Statistical Analysis

The platform includes administrative and venue-specific PDF report generation functionality.

### Administrative Reports

- Daily medical incident reports.
- Reports for selected date ranges.
- Total incident statistics.
- Critical and severe incident indicators.
- Incident percentages.
- Severity distribution.
- Incident status distribution.
- Incident record tables.

### Daily Venue Closure Reports

Venue coordinators can generate operational reports containing:

- Venue information.
- Opening inventory quantities.
- Closing inventory quantities, when available.
- Inventory observations.
- Daily registered incidents.
- Incident status indicators.
- Coordinator observations.

A registered inventory is required before generating the daily venue closure PDF.

If inventory closure remains pending, the generated document indicates that condition.

## Technical Stack

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

### Database

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

### Progressive Web App Technologies

![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Service Workers](https://img.shields.io/badge/Service_Workers-2563EB?style=flat-square)
![Offline Support](https://img.shields.io/badge/Offline_Support-2EA44F?style=flat-square)

### Geographic Technologies

![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)
![Geolocation](https://img.shields.io/badge/Geolocation-0891B2?style=flat-square)

### Authentication & Security Technologies

![bcrypt](https://img.shields.io/badge/bcrypt-475569?style=flat-square)
![Crypto](https://img.shields.io/badge/Crypto-475569?style=flat-square)

### Real-Time Communication

![WebSockets](https://img.shields.io/badge/WebSockets-2563EB?style=flat-square)
![Real Time](https://img.shields.io/badge/Communication-Real_Time-0891B2?style=flat-square)

### Email Services

![SMTP](https://img.shields.io/badge/SMTP-475569?style=flat-square)
![Email Services](https://img.shields.io/badge/Email_Services-EA580C?style=flat-square)
![User Onboarding](https://img.shields.io/badge/User_Onboarding-2563EB?style=flat-square)

### Reporting

![PDF Reports](https://img.shields.io/badge/PDF_Reports-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-2563EB?style=flat-square)

### Infrastructure & Development Tools

![Institutional Server](https://img.shields.io/badge/Institutional_Server-TecNM_Colima-1B396A?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## System Architecture

The platform follows a conceptual client-server architecture that integrates role-specific application interfaces, backend services, data persistence and geographic services.

```mermaid
flowchart TD
    ADMIN["General Administrator"]
    DOCTOR["Doctor"]
    VENUE["Venue Coordinator"]
    DELEGATION["Delegation Coordinator"]
    BRIGADE["Emergency Response Brigade Member"]

    FRONT["Next.js Web Application"]
    PWA["PWA and Service Workers"]
    OFFLINE["Offline Functionality"]

    BACK["NestJS Backend"]
    DATABASE[("MongoDB")]
    WS["WebSockets"]

    MAP["Leaflet"]
    OSM["OpenStreetMap"]

    EMAIL["Email Management"]
    SMTP["SMTP Email Service"]
    RECIPIENT["Authorized Recipients"]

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

This diagram represents a high-level architectural overview based on the documented project technologies.

Internal endpoints, database configurations and institutional infrastructure details are intentionally excluded.

## Conceptual Data Model

The application manages operational and informational entities associated with medical incident registration, personnel coordination and venue management.

```mermaid
erDiagram
    INSTITUTION ||--o{ USER : associates
    INSTITUTION ||--o{ INCIDENT : groups

    VENUE ||--o{ INCIDENT : contextualizes
    VENUE ||--o{ INVENTORY : maintains
    VENUE ||--o{ ANNOUNCEMENT : publishes

    USER ||--o{ INCIDENT : reports
    USER ||--o{ SHIFT : manages

    INCIDENT ||--o{ FOLLOW_UP_UPDATE : contains
    INCIDENT ||--o{ CORRECTION_REQUEST : receives

    INVENTORY ||--o{ INVENTORY_ITEM : contains
```

| Entity | General Responsibility |
| :--- | :--- |
| User | Authorized account and operational role information. |
| Institution | Participating technological institution or delegation. |
| Venue | Sports venue and operational context. |
| Incident | Registered medical emergency information. |
| Follow-up Update | Chronological information associated with a medical case. |
| Correction Request | Requested modification of previously registered information. |
| Shift | Operational activity status of brigade personnel. |
| Inventory | Daily venue resource registration. |
| Inventory Item | Opening and closing quantities of individual resources. |
| Announcement | Operational communication associated with a venue. |
| Hospital | Reference hospital information and geographic coordinates. |
| Protocol | Emergency protocol content and supporting visual documentation. |

The diagram represents conceptual business relationships rather than the physical MongoDB collection structure.

## Deployment Infrastructure

The application was deployed using institutional infrastructure provided by TecNM Colima.

| Component | Technology |
| :--- | :--- |
| Web frontend | Next.js |
| Progressive web capabilities | PWA / Service Workers |
| Backend services | NestJS |
| Database | MongoDB |
| Geographic visualization | Leaflet |
| Geographic data | OpenStreetMap |
| Hosting infrastructure | TecNM Colima institutional server |
| Offline functionality | PWA / Service Workers |
| Real-time communication | WebSockets |
| Email communication | SMTP |

```mermaid
flowchart TD
    USER["Authorized Web and Mobile Users"]

    subgraph INSTITUTION["TecNM Colima Institutional Infrastructure"]
        WEB["Next.js Web Application"]
        BACK["NestJS Backend Services"]
        DB[("MongoDB")]
    end

    MAP["External Mapping Services"]

    USER --> WEB
    WEB <--> BACK
    BACK <--> DB
    WEB --> MAP
```

**Deployment status:** Previously deployed — Event concluded.

The institutional deployment is currently inactive following the conclusion of the national sports event.

Private infrastructure addresses, network configurations, database credentials and institutional access details are intentionally excluded from this documentation.

## Development & Project Credits

| Contributor | Responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Collaborative full stack development of the institutional medical incident management platform. |
| Mariana Alejandra Anguiano Tirado | Collaborative full stack development of the institutional medical incident management platform. |

The entire software implementation represents collaborative development work.

Individual contribution evidence documents personal participation without attributing exclusive authorship of shared modules.

## Source Code

The original source code repositories are maintained within the TecNM Colima GitHub organization.

| Repository | Description |
| :--- | :--- |
| [Institutional Frontend](https://github.com/tecnm-colima/www-deportivo-salud-front) | Next.js frontend and Progressive Web App functionality. |
| [Institutional Backend](https://github.com/tecnm-colima/www-deportivo-salud-back) | NestJS backend services and application functionality. |

Repository ownership and access permissions are managed by the institution.

This portfolio does not reproduce or redistribute institutional source code.

## GitHub Contribution Evidence

The following evidence documents my individual technical contributions
to the collaborative development of the Nacional Deportivo TecNM 2026
Medical Incident Management System.

### Frontend Contributions — Next.js

<details>
<summary><strong>View frontend contribution history</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-frontend-commits.png" width="900"/>
  <img src="./assets/contributions/02-frontend-commits.png" width="900"/>
  <img src="./assets/contributions/03-frontend-commits.png" width="900"/>
</p>

</details>

[View frontend commit history](https://github.com/tecnm-colima/www-deportivo-salud-front/commits?author=Torresszz)

### Backend Contributions — NestJS

<details>
<summary><strong>View backend contribution history</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-backend-commits.png" width="900"/>
  <img src="./assets/contributions/02-backend-commits.png" width="900"/>
  <img src="./assets/contributions/03-backend-commits.png" width="900"/>
</p>

</details>

[View backend commit history](https://github.com/tecnm-colima/www-deportivo-salud-back/commits?author=Torresszz)

### Evidence Scope & Institutional Access

The contribution history documents my individual participation
in the collaborative software development process.

The complete platform was developed jointly by Ramón Torres Barajas
and Mariana Alejandra Anguiano Tirado.

These contributions do not imply exclusive authorship of shared
modules or ownership of the institutional software.

Access to the original repositories is subject to institutional
permissions.

No confidential source code, medical records, personal information
or private system configurations are reproduced in this section.

## Project Validation & User Documentation

The application functionality was documented through institutional user manuals prepared during the development period.

The available documentation reviewed for this portfolio includes:

| Document | Version | Date | Pages |
| :--- | :---: | :---: | :---: |
| General Administrator User Manual | 1.0 | October 7, 2026 | 34 |
| Emergency Response Brigade Member User Manual | 1.0 | October 7, 2026 | 20 |
| Venue Coordinator User Manual | 1.0 | October 7, 2026 | 24 |
| Delegation Coordinator User Manual | 1.0 | October 7, 2026 | 15 |
| Application Installation Manual | 1.0 | October 9, 2026 | 11 |
| **Total** | | | **104** |

The available documentation describes application workflows, user interfaces, operational restrictions, reporting functionality and role-specific responsibilities.

The installation manual uses transportation tracking application images to illustrate the equivalent installation procedure for the health module.

A dedicated Doctor user manual was not included in the documentation reviewed for this portfolio.

The documentation is used to support the technical description of the implemented functionality.

No formal performance benchmarks, independent security audits or clinical validation results are claimed.

## Institutional & Academic Participation

The project was developed within an institutional and academic context to support medical incident management during the Nacional Deportivo TecNM 2026 hosted in Colima, Mexico.

The project provided practical experience in:

- Collaborative software engineering.
- Institutional software development.
- Healthcare-related information management.
- Role-based application workflows.
- Operational coordination systems.
- Progressive Web App development.
- Geographic information integration.
- Statistical dashboards.
- Automated document generation.
- Institutional infrastructure deployment.
- Offline-capable web application development.
- WebSocket-based real-time communication.
- SMTP email service integration.
- Institutional email management.
- User onboarding and role-specific documentation distribution.

Formal institutional recognition is pending and may be incorporated into the portfolio when available.

## Project Documentation & Evidence

This portfolio entry documents the general scope, functional
architecture, technology stack and collaborative development of
the institutional medical incident management platform.

### Available Evidence

- [GitHub contribution evidence](#github-contribution-evidence).
- Three frontend contribution history screenshots.
- Three backend contribution history screenshots.
- [System architecture](#system-architecture).
- [Conceptual data model](#conceptual-data-model).
- Application workflow diagrams.
- [Project validation and user documentation](#project-validation--user-documentation).
- Original institutional source code repository references.

### Institutional User Documentation

Five institutional documents comprising 104 pages were consulted
to prepare the functional description of the system.

The original user manuals and application screenshots are
intentionally excluded from this portfolio to respect institutional
confidentiality and collaborative authorship.

### Institutional Recognition

Formal institutional recognition is pending and may be incorporated
into this portfolio when available.

### Evidence Scope

The published GitHub contribution evidence documents my individual
participation in the collaborative development of the platform.

No confidential institutional information or medical records are
reproduced in this portfolio.

## Intellectual Property & Institutional Confidentiality

The Nacional Deportivo TecNM Medical Incident Management System was developed as a collaborative institutional and academic project.

This portfolio entry acknowledges the contributions of Ramón Torres Barajas and Mariana Alejandra Anguiano Tirado.

The original source code repositories remain subject to institutional ownership and access conditions.

Medical records, participant information, discharge documentation, personal data, credentials, confidential source code and private institutional infrastructure configurations are not reproduced in this portfolio.

The documentation does not claim independent clinical certification, regulatory compliance certification or medical decision-making capabilities.

The purpose of this portfolio entry is to document professional software development experience without compromising institutional confidentiality or the privacy of individuals.

---

<div align="center">

**Nacional Deportivo TecNM · Medical Incident Management System · 2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
