
<div align="center">

<img src="./assets/logo.webp" alt="MapsCar Logo" width="100"/>

# MapsCar

### Collaborative Fuel Performance & Smart Mobility Platform

![Status](https://img.shields.io/badge/Status-Deployed-2EA44F?style=flat-square)
![Type](https://img.shields.io/badge/Project-Collaborative-2563EB?style=flat-square)
![Year](https://img.shields.io/badge/Year-2026-64748B?style=flat-square)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

MapsCar is a collaborative software platform designed to help drivers in Colima, Mexico, make more informed decisions about where to refuel.

The platform combines geographic information, vehicle characteristics, community reviews and fuel consumption records to provide structured information about gas stations and reported fuel performance.

The project was developed as part of a Digital Innovation initiative at the Instituto Tecnológico de Colima, Tecnológico Nacional de México.

## Project Information

| Field | Details |
| :--- | :--- |
| Project type | Collaborative academic project |
| Development year | 2026 |
| Status | Deployed |
| Team size | 3 developers |
| Primary role | Full Stack Developer & Functional Architecture Lead |
| Frontend hosting | Railway |
| Backend hosting | Railway |
| Platforms | Web, Android and iOS packaging |
| Institution | Instituto Tecnológico de Colima |
| Repository ownership | Managed by a team member |

## Problem & Proposed Solution

Drivers frequently select gas stations based on location, advertised fuel prices or informal recommendations.

However, these factors do not necessarily provide enough information about actual fuel performance.

MapsCar addresses this problem by centralizing user-generated information and organizing it according to vehicle characteristics, fuel consumption records and gas station evaluations.


## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack Developer & Functional Architecture Lead**

I contributed to the design, development, integration, security and deployment of MapsCar, with primary responsibility for the functional architecture of the system.

### Individual Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Architecture | Functional architecture, component organization and module integration. |
| Authentication | Development and integration of user authentication and access control mechanisms. |
| Software Security | Implementation of security mechanisms to protect application services and data. |
| Database | Development and management of the relational database and its integration with the backend. |
| Frontend | Development and integration of functional user interfaces. |
| Deployment | Configuration and deployment of the frontend and backend on Railway. |

My responsibilities involved multiple layers of the application, from data persistence and business logic to user interfaces and deployment.

My assigned responsibility for the functional architecture is documented in section 3.4.3 of the official academic project report.

## Main Features

### Authentication & User Management

- User registration and authentication.
- Google sign-in.
- Two-factor authentication.
- Password recovery.
- Anti-bot verification.
- Role-based access control.

### Vehicle Management

- Vehicle registration, editing and deletion.
- Vehicle type, brand, model and year catalogs.
- Estimated fuel performance records.

### Gas Station Management

- Interactive geographic map.
- Gas station search and information.
- Station ratings and community reviews.
- Vehicle-associated evaluations.

### Fuel Consumption Management

- Fuel refill records.
- Monthly fuel expense tracking.
- Fuel performance analysis.
- Driver mode.
- Gas station ranking based on reported cost efficiency.

### Administration

- User management.
- Gas station management.
- Review moderation.
- Vehicle catalog administration.
- Administrator-only functionality.

## Application Screenshots

The following screenshots showcase the main interfaces
and functional capabilities of MapsCar.

### Authentication & User Management

<div align="center">

| Sign In | User Registration |
| :---: | :---: |
| <img src="./assets/screenshots/02-login.jpeg" width="220"/> | <img src="./assets/screenshots/03-register.jpeg" width="220"/> |

</div>

### Gas Station Discovery & Community Reviews

<div align="center">

| Interactive Map | Gas Station Details | Community Reviews |
| :---: | :---: | :---: |
| <img src="./assets/screenshots/04-gas-stations-map.jpeg" width="220"/> | <img src="./assets/screenshots/05-gas-station-details.jpeg" width="220"/> | <img src="./assets/screenshots/06-reviews.jpeg" width="220"/> |

</div>

### Vehicle & Fuel Performance Management

<div align="center">

| Vehicle Management | Fuel Efficiency |
| :---: | :---: |
| <img src="./assets/screenshots/07-vehicles.jpeg" width="220"/> | <img src="./assets/screenshots/08-fuel-efficiency.jpeg" width="220"/> |

</div>

### Administration & Virtual Assistant

<div align="center">

| Administration Panel | Bot Interface |
| :---: | :---: |
| <img src="./assets/screenshots/09-admin-dashboard.jpeg" width="220"/> | <img src="./assets/screenshots/10-bot-interface.jpeg" width="220"/> |

</div>

## Technical Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

### Database & ORM

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

### Security & Development Tools

![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Turnstile-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## System Architecture

The platform follows a modular client-server architecture with independent presentation, business logic and data persistence layers.

```mermaid
flowchart TD
    WEB[Web Application - React]
    MOBILE[Mobile Application - Capacitor]
    API[REST API - Node.js and Express]
    AUTH[Authentication and Authorization]
    MODULES[Business Logic Modules]
    ORM[Prisma ORM]
    DB[(MySQL Database)]
    MAPS[Leaflet / Map Tiles]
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

## Security Implementation

The system incorporates multiple security mechanisms:

- JWT-based authentication.
- Role-based authorization.
- Password hashing with bcrypt.
- Two-factor authentication.
- AES encryption for selected sensitive data.
- HMAC-based review integrity verification.
- HTTP security headers using Helmet.
- Cross-Origin Resource Sharing restrictions.
- Rate limiting for sensitive authentication endpoints.
- Cloudflare Turnstile anti-bot protection.
- Self-XSS awareness warning.

## Software Testing & Validation

The development process followed an iterative and incremental methodology.

Internal validation included:

- Functional testing.
- API integration testing.
- Database schema validation.
- Authentication and authorization testing.
- Security regression testing.
- End-to-end functional workflows.
- Mobile compatibility testing.

The documented development baseline includes 21 implemented functional requirements and a relational database consisting of 16 tables.

External user validation remains an area for further evaluation.

## Development Team

| Team member | Primary responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Functional architecture and system organization |
| Gabriela Huezo Vargas | Frontend, backend and interface integration |
| Liliana Vargas Higareda | Frontend, backend, UI/UX and field validation |


## Live Demo & Deployment

MapsCar is deployed and accessible online.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_MapsCar-2EA44F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mapscar.up.railway.app/)

### Deployment Infrastructure

| Component | Hosting Platform |
| :--- | :--- |
| Frontend | Railway |
| Backend REST API | Railway |

![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

**Production URL:** https://mapscar.up.railway.app/

## Source Code

- [MapsCar — Original Repository](https://github.com/LilianaVH/MapsCar)

The original repository contains the following application components:

- `mapscar-web`: Web and mobile client.
- `mapscar-api`: Backend REST API.

Repository access is managed by the original project team.

## Project Documentation & Evidence

My participation is documented in the official academic report:

**MapsCar — Proyecto Final (2026)**

Instituto Tecnológico de Colima.

The report contains the project definition, assigned team responsibilities, requirements, software architecture, implementation, testing and technical results.

Application screenshots are available in the [Application Screenshots](#application-screenshots) section. Additional authorized technical and documentary evidence will be included in this portfolio.

### GitHub Contribution Evidence

The following evidence documents my individual contributions
to MapsCar through the project's GitHub commit history.

These contributions include security improvements, mobile
compatibility, responsive design, deployment adjustments,
and collaborative code integration.

<details>
<summary><strong>View GitHub contribution history</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.webp" width="900"/>
  <img src="./assets/contributions/02-commit-history.webp" width="900"/>
  <img src="./assets/contributions/03-commit-history.webp" width="900"/>
</p>

</details>

### Academic Project Participation

MapsCar was developed as part of the Digital Innovation
Project course within the Computer Systems Engineering
program at Instituto Tecnológico de Colima (TecNM).

The following document contains selected excerpts from
the original academic project report, including the
institutional cover page, project abstract, and individual
development responsibilities.

- [View academic project participation evidence (PDF)](./assets/documentation/mapscar-project-participation.pdf)

The complete academic documentation remains private
to protect the intellectual property of the development team.

## Intellectual Property

MapsCar was developed collaboratively.

This portfolio entry documents my professional and technical participation without claiming exclusive ownership of the project or its source code.

Confidential information and restricted source code are not reproduced in this repository.

---

<div align="center">

**MapsCar · 2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
