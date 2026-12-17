
<div align="center">

<img src="./assets/logo.png" alt="DoseTrack Logo" width="350"/>

# DoseTrack

### Digital Medication Management & Treatment Adherence Platform

![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)
![Type](https://img.shields.io/badge/Project-Individual-2563EB?style=flat-square)
![Year](https://img.shields.io/badge/Year-2026-64748B?style=flat-square)
![Category](https://img.shields.io/badge/Category-HealthTech-0891B2?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Currently_Offline-64748B?style=flat-square)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

DoseTrack is a digital healthcare platform designed to simplify medication management, digital prescriptions and treatment adherence monitoring.

The system connects healthcare professionals and patients through two complementary applications: a web portal for physicians and a mobile application for patients.

DoseTrack was developed between February and June 2026 as part of the InnovaTec academic innovation initiative and was presented during the event.

## Project Information

| Field | Details |
| :--- | :--- |
| Project type | Individual software development |
| Category | HealthTech |
| Development period | February – June 2026 |
| Academic initiative | InnovaTec 2026 |
| Development status | Completed |
| Deployment status | Previously deployed, currently offline |
| Primary role | Full Stack & Mobile Developer |
| Platforms | Web and mobile |
| Frontend hosting | Vercel |
| Backend hosting | Render |
| Cloud database | MongoDB Atlas |
| Repository ownership | Personal |

## Problem & Proposed Solution

Managing medical prescriptions and medication schedules can be challenging for patients, particularly when treatments involve multiple medications and different administration times.

Healthcare professionals may also face difficulties monitoring whether patients follow their prescribed treatments.

DoseTrack addresses these challenges by providing a connected digital ecosystem that allows physicians to manage prescriptions and patients to organize their treatments through a mobile application.

The platform integrates QR-based digital prescriptions, medication reminders, adherence records and a virtual assistant to support treatment management.

## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack & Mobile Developer**

I was responsible for the complete software development lifecycle of DoseTrack, including system architecture, frontend development, backend development, mobile development, component integration and cloud deployment.

### Individual Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Architecture | Design and organization of the complete system architecture. |
| Web Development | Development of the physician portal using Next.js and TypeScript. |
| Mobile Development | Development of the patient application using Flutter and Dart. |
| Backend Development | Design and implementation of the REST API using NestJS. |
| Database | Design and integration of MongoDB data models. |
| Digital Prescriptions | Implementation of prescription generation and QR-based data exchange. |
| Medication Management | Development of medication scheduling, reminders and treatment tracking. |
| Treatment Adherence | Implementation of medication confirmation and adherence history. |
| Virtual Assistant | Development of the Dosy virtual assistant and prescription-based responses. |
| System Integration | Integration of the web portal, mobile application and backend services. |
| Cloud Deployment | Configuration and deployment using Vercel, Render and MongoDB Atlas. |
| Version Control | Source code management using Git and GitHub. |

All software components were developed individually. Visual identity and logo design were provided by a collaborator, credited in the Development & Design Credits section.

## Main Features

### Physician Web Portal

- Patient registration and management.
- Patient medical history.
- Digital prescription generation.
- Medication dosage and frequency configuration.
- Medication schedule management.
- QR code generation for digital prescriptions.
- Treatment adherence monitoring.
- Laboratory results management.
- Treatment completion tracking.

### Patient Mobile Application

- Digital prescription scanning through QR codes.
- Active treatment management.
- Medication schedule visualization.
- Local medication reminders and notifications.
- Medication intake confirmation.
- Taken and missed medication records.
- Treatment adherence history.
- Treatment completion notifications.

### Dosy — Virtual Assistant

Dosy is the virtual assistant integrated into the DoseTrack mobile application.

Its purpose is to help patients access information about their registered prescriptions and medication schedules.

Main capabilities include:

- Personalized patient interaction.
- Prescription-based information.
- Medication schedule assistance.
- Treatment-related guidance based on registered data.

Dosy is designed as an informational support tool and does not replace professional medical advice.

## Technical Stack

### Web Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Mobile Development

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Database

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)

### Cloud Infrastructure & Development Tools

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## System Architecture

DoseTrack follows a modular client-server architecture that separates the presentation layer, application logic and data persistence.

The system consists of three independently organized software components: the physician web portal, the patient mobile application and the backend REST API.

```mermaid
flowchart TD
    DOCTOR[Healthcare Professional]
    PATIENT[Patient]

    WEB[Physician Portal - Next.js]
    MOBILE[Patient App - Flutter]

    QR[Digital Prescription QR]
    API[REST API - NestJS]
    DB[(MongoDB Atlas)]

    NOTIFICATIONS[Local Notifications]
    STORAGE[Local Mobile Storage]
    DOSY[Dosy Virtual Assistant]

    DOCTOR --> WEB
    PATIENT --> MOBILE

    WEB --> API
    API --> DB

    WEB --> QR
    QR --> MOBILE

    MOBILE --> API
    MOBILE --> NOTIFICATIONS
    MOBILE --> STORAGE
    MOBILE --> DOSY
```

## Application Workflow

1. The physician registers and manages a patient through the web portal.
2. A digital prescription is created with medication information and treatment schedules.
3. The system generates a QR code containing prescription information.
4. The patient scans the QR code using the mobile application.
5. The application processes the prescription and schedules medication reminders.
6. The patient records medication intake or missed doses.
7. Adherence information supports treatment monitoring and history consultation.

## Mobile Application Architecture

The Flutter application is organized into independent modules to separate presentation, data models, notifications, services and local persistence.

```text
lib/
├── app_navigator.dart
├── main.dart
├── models/
├── notifications/
├── screens/
├── services/
└── storage/
```

This structure supports maintainability and separation of responsibilities within the mobile application.

## Development & Design Credits

| Contributor | Responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Complete software development, system architecture, web frontend, backend, mobile application, system integration and cloud deployment. |
| Gabriela Huezo Vargas | DoseTrack logo and Dosy virtual assistant logo design. |

## Deployment Infrastructure

DoseTrack was previously deployed using cloud-based infrastructure with independent hosting services for the web portal, backend API and database.

| Component | Hosting Platform |
| :--- | :--- |
| Physician Web Portal | Vercel |
| Backend REST API | Render |
| Cloud Database | MongoDB Atlas |
| Patient Mobile Application | Flutter mobile application |

```mermaid
flowchart TD
    WEB[Vercel - Web Portal]
    MOBILE[Flutter - Mobile Application]
    API[Render - NestJS REST API]
    DB[(MongoDB Atlas)]

    WEB --> API
    MOBILE --> API
    API --> DB
```

**Deployment status:** Previously deployed — Currently offline.

The original online deployment is no longer active. The source code remains preserved in its respective GitHub repositories.

## Source Code

DoseTrack is organized into three independent repositories.

| Repository | Description |
| :--- | :--- |
| [DoseTrack Frontend](https://github.com/Torresszz/dosetrack-frontend) | Physician web portal developed with Next.js and TypeScript. |
| [DoseTrack Backend](https://github.com/Torresszz/dosetrack-backend) | REST API developed with NestJS and MongoDB. |
| [DoseTrack Mobile](https://github.com/Torresszz/dosetrack-mobile) | Patient mobile application developed with Flutter and Dart. |

Repository access is managed by the project developer.

## GitHub Contribution Evidence

The following evidence documents my individual software
development contributions across the DoseTrack web,
backend and mobile repositories.

<details>
<summary><strong>View GitHub contribution history</strong></summary>

<br>

### Web Frontend

<p align="center">
  <img src="./assets/contributions/01-frontend-commits.png" width="900"/>
</p>

### Backend REST API

<p align="center">
  <img src="./assets/contributions/02-backend-commits.png" width="900"/>
</p>

### Mobile Application

<p align="center">
  <img src="./assets/contributions/03-mobile-commits.png" width="900"/>
</p>

The mobile application was originally developed locally
between February and June 2026 and subsequently uploaded
to GitHub for source code preservation.

</details>

## Academic Participation & Recognition

DoseTrack was developed and presented as part of the InnovaTec 2026 academic innovation initiative.

The project received a recognition documenting its academic participation.

<details>
<summary><strong>View InnovaTec 2026 recognition</strong></summary>

<br>

<p align="center">
  <img src="./assets/documentation/innovatec-2026-recognition.jpeg" alt="InnovaTec 2026 Recognition" width="800"/>
</p>

</details>

[View recognition in full resolution](./assets/documentation/innovatec-2026-recognition.jpeg)

## Project Documentation & Evidence

This portfolio entry documents the software architecture,
implemented functionality, technological infrastructure
and individual technical contributions associated with
DoseTrack.

### Available Evidence

- Official DoseTrack logo.
- [GitHub contribution history](#github-contribution-evidence).
- [InnovaTec 2026 recognition](#academic-participation--recognition).
- Software architecture and deployment diagrams.
- Source code repositories.

### Pending Evidence

- Physician web portal screenshots.
- Patient mobile application screenshots.

Application screenshots are currently unavailable because
the original deployment infrastructure is inactive.

## Intellectual Property

DoseTrack was developed through individual software engineering work, with external collaboration in visual identity design.

This portfolio entry documents my technical contributions while acknowledging the original authorship of the project logos.

Confidential information, credentials and sensitive patient information are not reproduced in this portfolio.

DoseTrack is a software project intended to support medication management and does not constitute a certified medical device or a replacement for professional healthcare services.

---

<div align="center">

**DoseTrack · 2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
