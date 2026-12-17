
<div align="center">

<img src="./assets/logo.png" alt="Uver RouteMate Logo" width="220"/>

# Uver (RouteMate)

### Shared Mobility & Ride-Sharing Platform

![Status](https://img.shields.io/badge/Status-Functional-2EA44F?style=flat-square)
![Type](https://img.shields.io/badge/Project-Individual-2563EB?style=flat-square)
![Year](https://img.shields.io/badge/Year-2026-64748B?style=flat-square)
![Category](https://img.shields.io/badge/Category-MobilityTech-0891B2?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Currently_Offline-64748B?style=flat-square)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

Uver (RouteMate) is a shared mobility platform designed to connect drivers who have available seats in their vehicles with passengers traveling to similar destinations.

The application was developed to address mobility challenges in the Mexican state of Colima by providing an alternative approach to traditional transportation services through coordinated shared rides.

The platform integrates geolocation, interactive maps, ride publication, passenger requests, seat reservation management and an administrative dashboard.

The project combines concepts from ride-sharing platforms and driver-oriented transportation services within a unified digital ecosystem.

Uver was developed between May and June 2026 as an academic software development project. Its application interface uses the RouteMate brand, while the source code repository retains the original Uver project name.

## Project Information

| Field | Details |
| :--- | :--- |
| Project name | Uver (RouteMate) |
| Project type | Individual academic project |
| Category | MobilityTech / Ride-Sharing |
| Development period | May – June 2026 |
| Primary role | Full Stack & Mobile Developer |
| Software development | Individual |
| Development status | Functional application |
| Deployment status | Previously deployed, currently offline |
| Target region | Colima, Mexico |
| User roles | Driver, Passenger and Administrator |
| Frontend | Flutter and Dart |
| Backend | Node.js |
| Data persistence | Redis-based key-value storage |
| Cloud infrastructure | Vercel |
| Repository ownership | Personal |

## Problem & Proposed Solution

Many individuals who own private vehicles travel daily with available passenger seats, while other people need transportation to similar destinations and face high transportation costs or limited mobility alternatives.

These circumstances create an opportunity to improve vehicle occupancy and facilitate transportation coordination.

Uver addresses this problem through a digital platform that enables drivers to publish available rides and passengers to discover transportation opportunities based on their travel needs.

The proposed solution aims to:

- Connect drivers and passengers with similar travel destinations.
- Facilitate ride discovery through geolocation and interactive maps.
- Enable the sharing of transportation expenses.
- Improve the utilization of available vehicle capacity.
- Simplify coordination between drivers and passengers.
- Provide administrative tools for platform management.

The platform was conceived as a shared mobility alternative rather than a conventional on-demand taxi service.

Potential reductions in transportation costs, traffic and environmental impact represent intended benefits of the proposed solution and were not independently measured.

## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack & Mobile Developer**

I was responsible for the complete software development of Uver, including application architecture, frontend development, backend implementation, data persistence, geolocation integration, administrative functionality and cloud deployment.

### Individual Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Architecture | Design and organization of the application and its supporting services. |
| Mobile Development | Development of the Flutter application using Dart. |
| Web Development | Implementation of the web-based administrative dashboard. |
| Backend Development | Development and integration of Node.js API services. |
| Data Persistence | Integration of Redis-based key-value storage. |
| User Management | Implementation of driver and passenger registration and account management. |
| Authentication | Development of user login and session management functionality. |
| Role-Based Functionality | Implementation of differentiated workflows for drivers, passengers and administrators. |
| Geolocation | Integration of geographic positioning and coordinate management. |
| Map Integration | Implementation of interactive map-based ride exploration. |
| Ride Management | Development of ride publication, discovery and management features. |
| Reservation Workflow | Implementation of passenger requests and driver acceptance or rejection workflows. |
| Document Management | Implementation of document submission interfaces for account registration. |
| Administration | Development of user management, driver management, passenger management and active ride monitoring. |
| Cloud Deployment | Configuration and deployment of the application through Vercel and its associated data services. |
| Version Control | Source code management using Git and GitHub. |

All software development was completed individually.

## Main Features

### Authentication & Account Management

- User registration and login.
- Driver and passenger account registration.
- Role selection during registration.
- Personal information management.
- Session management.
- User profile navigation.
- Administrative login.

### Passenger Application

The passenger interface allows users to discover available transportation opportunities and request seats in published rides.

Main capabilities include:

- Available ride discovery.
- Ride filtering by departure location and destination.
- Interactive map exploration.
- Ride information visualization.
- Departure time consultation.
- Available seat consultation.
- Estimated ride duration visualization.
- Transportation cost consultation.
- Seat reservation requests.
- Passenger request management.

### Driver Application

The driver interface enables vehicle owners to publish rides and manage passenger requests.

Main capabilities include:

- Driver account registration.
- Required document submission.
- Ride publication.
- Departure location selection.
- Map-based pickup point selection.
- Destination configuration.
- Departure time configuration.
- Estimated ride duration configuration.
- Transportation contribution configuration.
- Vehicle capacity configuration.
- Published ride management.
- Passenger request consultation.
- Acceptance or rejection of passenger requests.
- Confirmed passenger tracking.

### Ride Reservation Workflow

The platform provides a coordinated reservation process between passengers and drivers.

1. A driver publishes a ride with its destination, departure time, cost and available seats.
2. A passenger discovers the ride through the available ride list or interactive map.
3. The passenger submits a seat reservation request.
4. The driver reviews the pending request.
5. The driver accepts or rejects the request.
6. The reservation status is updated.
7. Confirmed passengers are reflected in the driver's ride management interface.

The reservation workflow does not include an integrated electronic payment processing system in the documented version.

### Geolocation & Interactive Maps

- Geographic location management.
- Interactive map visualization.
- Geographic coordinate handling.
- Map-based ride exploration.
- Selection of departure and meeting locations.
- Visualization of ride information through map markers.

### Registration Documents

The application includes document submission interfaces according to the selected user role.

| Document | Passenger | Driver |
| :--- | :---: | :---: |
| Identification document (INE) | Required | Required |
| Vehicle registration documentation | — | Required |
| Driver's license | — | Required |

These interfaces support the collection of registration documentation.

The documented functionality does not establish independent identity verification, automated document validation or regulatory certification.

### Administrative Dashboard

The administrative dashboard provides centralized access to platform management functionality.

Main capabilities include:

- Administrative authentication.
- Platform overview.
- Registered driver statistics.
- Registered passenger statistics.
- Registered user consultation.
- Driver management.
- Passenger management.
- Access to submitted documentation.
- User removal controls.
- Active ride monitoring.
- Ride origin, destination and capacity visualization.

## User Roles & Responsibilities

| Role | Main Capabilities |
| :--- | :--- |
| Passenger | Discover rides, explore maps, submit reservation requests and manage personal information. |
| Driver | Publish rides, configure transportation details, manage passengers and process reservation requests. |
| Administrator | Manage registered users, consult documentation and monitor active rides. |

The platform provides differentiated interfaces and workflows according to the responsibilities associated with each user role.


## Application Screenshots

The following screenshots showcase the original application
interfaces and implemented functionality of Uver (RouteMate)
during its academic development.

### Authentication & Registration

| Login | Passenger Registration | Driver Registration |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/01-login.png" width="220"/> | <img src="./assets/screenshots/02-passenger-register.png" width="220"/> | <img src="./assets/screenshots/03-driver-register.png" width="220"/> |

### Passenger Application

| Home Screen | Available Rides | Ride Search |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-home.png" width="220"/> | <img src="./assets/screenshots/05-available-rides.png" width="220"/> | <img src="./assets/screenshots/06-ride-search.png" width="220"/> |

| Interactive Map | Seat Reservation |
| :---: | :---: |
| <img src="./assets/screenshots/07-map-exploration.png" width="220"/> | <img src="./assets/screenshots/08-seat-reservation.png" width="220"/> |

### Driver Application

| Ride Publication | Passenger Request Management |
| :---: | :---: |
| <img src="./assets/screenshots/09-publish-ride.png" width="220"/> | <img src="./assets/screenshots/10-ride-requests.png" width="220"/> |

### Administrative Dashboard

#### Administrative Login

<p align="center">
  <img src="./assets/screenshots/11-admin-login.png" width="800"/>
</p>

#### Platform Overview

<p align="center">
  <img src="./assets/screenshots/12-admin-dashboard.png" width="800"/>
</p>

#### Driver Management

<p align="center">
  <img src="./assets/screenshots/13-driver-management.png" width="800"/>
</p>

#### Passenger Management

<p align="center">
  <img src="./assets/screenshots/14-passenger-management.png" width="800"/>
</p>

#### Active Ride Monitoring

<p align="center">
  <img src="./assets/screenshots/15-active-rides.png" width="800"/>
</p>

The screenshots were extracted from the original academic
project presentation. Visible personal information has
been redacted to protect user privacy.

## Technical Stack

### Frontend & Mobile Development

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![REST API](https://img.shields.io/badge/REST_API-2563EB?style=flat-square)

### Database & Persistence

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Vercel KV](https://img.shields.io/badge/Vercel_KV-000000?style=flat-square&logo=vercel&logoColor=white)
![Shared Preferences](https://img.shields.io/badge/Shared_Preferences-02569B?style=flat-square)

### Geolocation & Maps

![Flutter Map](https://img.shields.io/badge/Flutter_Map-02569B?style=flat-square)
![Geolocator](https://img.shields.io/badge/Geolocator-0891B2?style=flat-square)
![LatLong2](https://img.shields.io/badge/LatLong2-0891B2?style=flat-square)

### Supporting Libraries

| Library | Purpose |
| :--- | :--- |
| HTTP | Communication with backend services. |
| Shared Preferences | Local application data persistence. |
| Flutter Map | Interactive geographic map visualization. |
| Geolocator | Device geolocation functionality. |
| LatLong2 | Geographic coordinate representation and processing. |
| Image Picker | Image selection for document submission interfaces. |
| URL Launcher | Opening external URLs and supported services. |

### Cloud Infrastructure & Development Tools

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## System Architecture

Uver follows a client-server architecture that separates application interfaces, backend services and cloud-based data persistence.

The platform provides differentiated interfaces for passengers, drivers and administrators while integrating shared backend functionality.

The following diagram represents the conceptual architecture of the deployed system.

```mermaid
flowchart TD
    PASSENGER[Passenger]
    DRIVER[Driver]
    ADMIN[Administrator]

    PAPP["Passenger Interface - Flutter"]
    DAPP["Driver Interface - Flutter"]
    DASHBOARD["Web Administrative Dashboard"]

    MAPS["Interactive Maps and Geolocation"]
    API["Node.js API Services"]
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

## Application Workflow

The application coordinates three complementary workflows: ride publication, ride reservation and administrative supervision.

```mermaid
flowchart TD
    START[User Registration and Login]
    ROLE{User Role}

    DRIVER[Driver Interface]
    PASSENGER[Passenger Interface]
    ADMIN[Administrative Interface]

    PUBLISH[Publish Ride]
    AVAILABLE[Available Rides]
    SEARCH[Search and Explore Rides]
    REQUEST[Request Seat]

    REVIEW[Driver Reviews Request]
    DECISION{Accept Request?}

    CONFIRMED[Confirmed Reservation]
    REJECTED[Rejected Reservation]

    MANAGE[Manage Users and Monitor Rides]

    START --> ROLE

    ROLE -->|Driver| DRIVER
    ROLE -->|Passenger| PASSENGER
    ROLE -->|Administrator| ADMIN

    DRIVER --> PUBLISH
    PUBLISH --> AVAILABLE

    PASSENGER --> SEARCH
    AVAILABLE --> SEARCH
    SEARCH --> REQUEST

    REQUEST --> REVIEW
    REVIEW --> DECISION

    DECISION -->|Yes| CONFIRMED
    DECISION -->|No| REJECTED

    ADMIN --> MANAGE
```

## Conceptual Data Model

The application manages users, published rides, reservation requests and registration documentation.

The following diagram illustrates the conceptual relationships between the main business entities.

```mermaid
erDiagram
    USER ||--o{ RIDE : publishes
    USER ||--o{ RESERVATION : requests
    RIDE ||--o{ RESERVATION : receives
    USER ||--o{ DOCUMENT : submits
```

| Entity | Main Information |
| :--- | :--- |
| User | Account information, contact details and assigned role. |
| Ride | Driver, origin, destination, departure time, duration, cost and available capacity. |
| Reservation | Passenger, associated ride and request status. |
| Document | Submitted registration documentation associated with a user. |

This model represents the logical business relationships of the application rather than a physical relational database schema.

The application uses Redis-based key-value persistence.

## Deployment Infrastructure

Uver was previously deployed through Vercel, using associated Redis-based key-value services for application data persistence.

| Component | Technology | Environment |
| :--- | :--- | :--- |
| Application interfaces | Flutter | Mobile and web |
| Administrative dashboard | Web interface | Vercel deployment |
| Backend services | Node.js | Vercel |
| Data persistence | Redis / Vercel KV | Cloud-based storage |
| Geographic functionality | Flutter Map and Geolocator | Application integration |

```mermaid
flowchart TD
    MOBILE["Flutter Application"]
    ADMIN["Administrative Web Dashboard"]

    subgraph CLOUD["Vercel Cloud Infrastructure"]
        HOSTING["Web Application Hosting"]
        FUNCTIONS["Node.js API Services"]
    end

    KV[("Redis Key-Value Storage")]

    MOBILE --> FUNCTIONS
    ADMIN --> HOSTING
    HOSTING --> FUNCTIONS

    FUNCTIONS <--> KV
```

**Deployment status:** Previously deployed — Currently offline.

The original online deployment is currently inactive. The application source code remains preserved in its GitHub repository.

## Development & Project Credits

| Contributor | Responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Complete software development, system architecture, mobile application, web administration, backend services, geolocation integration, data persistence and cloud deployment. |

The software implementation was developed individually as part of an academic project.

## Project Validation

The application functionality was demonstrated through mobile and administrative interfaces during its academic development.

The available project presentation documents the following workflows:

- Driver and passenger registration.
- User authentication.
- Available ride consultation.
- Ride filtering and map exploration.
- Ride publication.
- Seat reservation requests.
- Driver acceptance of passenger requests.
- Confirmed passenger visualization.
- Administrative authentication.
- Driver and passenger management.
- Active ride consultation.

These demonstrations provide evidence of the implemented application workflows.

No formal performance benchmarks, independent security audits or production-scale testing results are claimed in this portfolio.

## Current Limitations & Future Development

Uver represents an academic implementation of a shared mobility platform.

Potential areas for further development include:

- Production deployment reactivation.
- Enhanced identity and documentation verification.
- Improved privacy and personal data protection controls.
- Advanced ride matching algorithms.
- Route optimization.
- Integrated payment processing.
- Passenger and driver rating systems.
- Expanded scalability and reliability testing.
- Validation with external users.
- Additional safety and transportation compliance mechanisms.

These features represent potential future improvements and are not presented as implemented capabilities.

## Source Code

The source code of Uver is maintained in the following public GitHub repository:

| Repository | Description |
| :--- | :--- |
| [Uver (RouteMate)](https://github.com/Torresszz/uver) | Flutter application, backend API services and deployment configuration. |

The repository retains the original Uver project name, while the application interfaces use the RouteMate brand.

## GitHub Contribution Evidence

The complete software implementation of Uver (RouteMate)
was developed individually by Ramón Torres Barajas.

The following evidence documents my individual contributions
through the GitHub commit history of the project.

<details>
<summary><strong>View GitHub contribution history</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" width="900"/>
  <img src="./assets/contributions/02-commit-history.png" width="900"/>
  <img src="./assets/contributions/03-commit-history.png" width="900"/>
</p>

</details>

The original repository is publicly available for source
code and contribution history consultation.

- [View source code repository](https://github.com/Torresszz/uver)
- [View individual commit history](https://github.com/Torresszz/uver/commits/main/?author=Torresszz)

## Academic Participation

Uver was developed between May and June 2026 as an academic software development project focused on mobility challenges in Colima, Mexico.

The project integrates mobile development, geolocation, cloud infrastructure and administrative management within a functional shared mobility application.

Available academic presentation materials document the proposed solution and implemented interfaces.

## Project Documentation & Evidence

This portfolio entry documents the application architecture,
implemented functionality, technological infrastructure
and individual technical contributions associated with
Uver (RouteMate).

### Available Evidence

- Project visual identity.
- [Application screenshots](#application-screenshots).
- [GitHub contribution evidence](#github-contribution-evidence).
- [Project validation](#project-validation).
- System architecture and application workflow diagrams.
- Conceptual data model.
- Cloud deployment architecture.
- Public source code repository.

### Visual Identity Note

The logo displayed in this portfolio was created with
AI assistance after the original development period,
as a new visual identity proposal for Uver (RouteMate).

The application screenshots preserve the original
interface design.

## Intellectual Property & Privacy

Uver was developed through individual software engineering work as part of an academic project.

This portfolio entry documents my technical contributions and the implemented functionality of the application.

Personal identification documents, private user information, credentials and sensitive registration data are not reproduced in this portfolio.

The application is presented as an academic shared mobility solution rather than a certified or commercially operated transportation service.

---

<div align="center">

**Uver (RouteMate) · 2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
