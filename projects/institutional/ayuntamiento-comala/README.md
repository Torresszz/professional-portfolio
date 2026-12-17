
<div align="center">

# H. Ayuntamiento de Comala

### Municipal Government Website — Full Stack Redevelopment

![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)
![Project](https://img.shields.io/badge/Project-Collaborative-2563EB?style=flat-square)
![Period](https://img.shields.io/badge/Period-2025--2026-64748B?style=flat-square)
![Category](https://img.shields.io/badge/Category-GovTech-1B396A?style=flat-square)
![Development](https://img.shields.io/badge/Development-From_Scratch-0891B2?style=flat-square)
![Institution](https://img.shields.io/badge/Sector-Municipal_Government-475569?style=flat-square)
![Institutional Recognition](https://img.shields.io/badge/Institutional_Recognition-Received-2EA44F?style=flat-square)
![Performance](https://img.shields.io/badge/Performance-Excellent-D4AF37?style=flat-square)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

The Comala Municipal Government Website is an institutional
web development project focused on the complete redevelopment
and visual modernization of the official website of the
H. Ayuntamiento de Comala, located in Colima, Mexico.

The platform was developed from scratch through collaborative
software engineering, incorporating a new MySQL database
and a dedicated administrative content management interface.

The website integrates public municipal information,
tourism-related content, historical information, electoral
register information, institutional news, announcements,
events and redirection to external payment services.

The platform also provides administrative content management,
dynamic visual customization and application security
mechanisms.

## Project Information

| Field | Details |
| :--- | :--- |
| Official project name | Página Web del H. Ayuntamiento de Comala |
| English project name | Comala Municipal Government Website |
| Institutional classification | Municipal government project |
| Development type | Collaborative |
| Category | GovTech / Web Development |
| Institution | H. Ayuntamiento de Comala |
| Location | Comala, Colima, Mexico |
| Development start | August 25, 2025 |
| Development completion | February 25, 2026 |
| Development duration | 6 months |
| Primary role | Full Stack Web Developer |
| Application type | Institutional website and administrative platform |
| Frontend | React, JavaScript and CSS |
| Backend | PHP |
| Database | MySQL |
| Security technologies | bcrypt and Crypto |
| Additional security | Anti-spam mechanisms and IP-based access attempt detection |
| Hosting infrastructure | Municipal government server hosted through GoDaddy |
| Development status | Completed |
| Deployment status | Previously deployed, developed version no longer active |
| Source code | Not publicly distributed |
| Institutional recognition | Municipal and academic recognition |
| Performance evaluation | Excellent |
| Evaluation basis | Institutional assessment of activity reports |
| Institutional website | [comala.gob.mx](http://www.comala.gob.mx/) |

## Problem & Proposed Solution

### Problem

The municipal government website had previously experienced
a database failure, resulting in the need to establish
a new database infrastructure.

The institution also required visual modernization of its
website and administrative functionality for managing
public information and institutional content.

The development team was not provided with the original
source code of the previous platform.

### Proposed Solution

The project addressed these requirements through the complete
development of a new municipal website implementation.

The proposed solution included:

- Development of a new software implementation from scratch.
- Establishment of a MySQL database.
- Visual modernization of the institutional website.
- Development of public information sections.
- Implementation of an administrative content management panel.
- Management of municipal news, announcements and events.
- Dynamic customization of website colors.
- Integration of authentication-related security technologies.
- Implementation of anti-spam mechanisms.
- Detection of access attempts associated with IP addresses.
- Redirection to external municipal payment services.

## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack Web Developer**

I participated in the collaborative full-stack development
of the municipal government website alongside Gabriela
Huezo Vargas, Liliana Vargas Higareda and Adán Cortés
Contreras, contributing to the redevelopment and modernization
of the institutional platform.

### Collaborative Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Development | Collaborative redevelopment of the municipal website from scratch. |
| Frontend Development | Development of public and administrative interfaces using React, JavaScript and CSS. |
| Backend Development | Development of application functionality using PHP. |
| Database Integration | Establishment and integration of a MySQL database. |
| Visual Modernization | Renewal of the institutional website appearance. |
| Content Management | Development of administrative functionality for news, announcements and events. |
| Dynamic Customization | Development of website color management functionality. |
| Authentication | Implementation of administrative access functionality. |
| Application Security | Integration of bcrypt and Crypto technologies. |
| Anti-Spam Protection | Implementation of anti-spam mechanisms. |
| Access Monitoring | Implementation of IP-based access attempt detection. |
| External Services | Integration of redirection to external payment services. |
| Institutional Development | Collaborative software development within a municipal government context. |

All software modules were developed collaboratively,
without claiming exclusive individual authorship of
shared components.

## Main Features

### Public Municipal Website

The public website provides access to the following
institutional information and municipal services:

- Municipal government information.
- Historical information.
- Tourism-related information.
- Electoral register information.
- Municipal news.
- Institutional announcements.
- Municipal events.
- Redirection to external payment services.

### Administrative Management Panel

The administrative panel provides authorized personnel
with functionality for managing selected institutional
website content and visual settings.

#### News Management

- Management of municipal news displayed on the public website.

#### Announcement Management

- Management of institutional announcements displayed on the public website.

#### Event Management

- Management of municipal event information displayed on the public website.

#### Website Appearance Management

- Administrative management of website colors.
- Dynamic configuration of selected visual properties.
- Customization of the institutional website appearance without requiring direct modification of the frontend source code.

## User Roles & Access

The platform separates public access from authenticated
administrative functionality.

| Access Type | Responsibilities |
| :--- | :--- |
| Public Visitor | Consultation of institutional information, tourism content, historical information, news, announcements, events and external payment links. |
| Administrator | Management of institutional news, announcements, events and website color settings. |

Public visitors are not considered an authenticated
administrative role.

## Content Management System

The platform incorporates a content management system
that allows authorized personnel to maintain selected
categories of institutional website content.

### Managed Content

| Content Category | Purpose |
| :--- | :--- |
| News | Communication of municipal news and institutional activities. |
| Announcements | Distribution of institutional notices. |
| Events | Publication of municipal event information. |
| Website Appearance | Management of configurable website colors. |

### Conceptual Content Management Workflow

```mermaid
flowchart TD
    ADMIN["Authorized Administrator"]
    PANEL["Administrative Panel"]
    NEWS["News Management"]
    EVENTS["Event Management"]
    ANNOUNCEMENTS["Announcement Management"]
    APPEARANCE["Website Color Management"]
    BACKEND["PHP Backend"]
    DB[("MySQL Database")]
    WEBSITE["Public Municipal Website"]

    ADMIN --> PANEL

    PANEL --> NEWS
    PANEL --> EVENTS
    PANEL --> ANNOUNCEMENTS
    PANEL --> APPEARANCE

    NEWS --> BACKEND
    EVENTS --> BACKEND
    ANNOUNCEMENTS --> BACKEND
    APPEARANCE --> BACKEND

    BACKEND <--> DB
    BACKEND --> WEBSITE
```

The diagram represents a conceptual content management
workflow rather than the exact internal implementation.

## Visual Modernization & Dynamic Customization

The municipal website was visually modernized through
a renewed frontend implementation using React,
JavaScript and CSS.

The platform integrates configurable website colors
within its institutional content management environment,
allowing authorized administrators to customize selected
visual properties without modifying the frontend source code.

## Database Development

A new MySQL database was established and integrated
into the application to support the persistence requirements
of the public municipal website and its administrative
functionality.

### Conceptual Information Model

The platform manages information associated with the
following business domains:

| Domain | General Responsibility |
| :--- | :--- |
| Administrative Users | Authorized administrative account information. |
| News | Municipal news content. |
| Announcements | Institutional announcement content. |
| Events | Municipal event information. |
| Website Settings | Configurable website appearance information. |

These domains represent a conceptual information model
rather than a reproduction of the actual MySQL database
schema, table structure or internal institutional data.

## Authentication & Application Security

The project incorporated security-related technologies
and mechanisms to support administrative access protection
and reduce unwanted application activity.

### Security Technologies

| Technology | General Purpose |
| :--- | :--- |
| bcrypt | Password hashing technology. |
| Crypto | Cryptographic functionality. |
| Anti-Spam Mechanisms | Prevention or mitigation of unwanted automated activity. |
| IP-Based Access Attempt Detection | Detection of access attempts associated with IP addresses. |

### Conceptual Security Architecture

```mermaid
flowchart TD
    USER["Administrative Access Request"]
    ACCESS["Authentication Interface"]
    SECURITY["Application Security Mechanisms"]

    BCRYPT["bcrypt"]
    CRYPTO["Crypto"]
    ANTISPAM["Anti-Spam Protection"]
    IP["IP-Based Access Attempt Detection"]

    ADMIN["Administrative Functionality"]

    USER --> ACCESS
    ACCESS --> SECURITY

    SECURITY --- BCRYPT
    SECURITY --- CRYPTO
    SECURITY --- ANTISPAM
    SECURITY --- IP

    SECURITY --> ADMIN
```

The diagram represents the security-related components
used within the project at a conceptual level.

Specific cryptographic algorithms, access attempt
thresholds, blocking rules and internal security
configurations are not disclosed.

No independent security audit or formal security
certification is claimed.

## External Payment Service Integration

The public municipal website facilitates access to external
payment services through institutional navigation links.

```mermaid
flowchart LR
    CITIZEN["Public Website Visitor"]
    WEBSITE["Municipal Website"]
    PAYMENTS["Payment Service Links"]
    EXTERNAL["External Payment Platform"]

    CITIZEN --> WEBSITE
    WEBSITE --> PAYMENTS
    PAYMENTS --> EXTERNAL
```

The documented functionality is limited to external
payment service redirection and does not include direct
financial transaction processing, payment card information
storage or an independent payment gateway.

## Technical Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)

### Backend

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

### Database

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### Authentication & Security

![bcrypt](https://img.shields.io/badge/bcrypt-475569?style=flat-square)
![Crypto](https://img.shields.io/badge/Crypto-475569?style=flat-square)
![Anti-Spam](https://img.shields.io/badge/Anti--Spam-2EA44F?style=flat-square)
![IP Monitoring](https://img.shields.io/badge/IP_Access_Monitoring-DC2626?style=flat-square)

### Content Management

![CMS](https://img.shields.io/badge/Content_Management-2563EB?style=flat-square)
![Dynamic Content](https://img.shields.io/badge/Dynamic_Content-0891B2?style=flat-square)
![Theme Management](https://img.shields.io/badge/Theme_Management-9333EA?style=flat-square)

### Infrastructure

![GoDaddy](https://img.shields.io/badge/GoDaddy-1BDBDB?style=flat-square&logo=godaddy&logoColor=black)
![Municipal Server](https://img.shields.io/badge/Infrastructure-Municipal_Server-1B396A?style=flat-square)

## System Architecture

The platform follows a conceptual client-server architecture
integrating a public municipal website, an administrative
interface, PHP application functionality and MySQL data
persistence.

```mermaid
flowchart TD
    PUBLIC["Public Website Visitors"]
    ADMIN["Authorized Administrator"]

    WEBSITE["Public Municipal Website"]
    PANEL["Administrative Management Panel"]

    FRONT["React, JavaScript and CSS"]
    BACK["PHP Backend"]
    SECURITY["Security Mechanisms"]
    DATABASE[("MySQL")]

    EXTERNAL["External Payment Services"]

    PUBLIC --> WEBSITE
    ADMIN --> PANEL

    WEBSITE --> FRONT
    PANEL --> FRONT

    FRONT <--> BACK
    BACK <--> DATABASE
    BACK --- SECURITY

    WEBSITE --> EXTERNAL
```

This conceptual diagram represents the documented system
architecture without exposing internal endpoints, source
code, database configurations or private infrastructure
details.

## Deployment Infrastructure

The completed municipal website was deployed using
institutional hosting infrastructure associated
with the H. Ayuntamiento de Comala and GoDaddy.

| Component | Technology |
| :--- | :--- |
| Frontend | React, JavaScript and CSS |
| Backend | PHP |
| Database | MySQL |
| Hosting provider | GoDaddy |
| Infrastructure administration | Municipal government |

```mermaid
flowchart TD
    VISITOR["Public Website Visitors"]
    ADMIN["Authorized Administrator"]

    subgraph HOSTING["Municipal Hosting Infrastructure - GoDaddy"]
        FRONT["Municipal Web Application"]
        BACK["PHP Backend"]
        DB[("MySQL Database")]
    end

    PAYMENTS["External Payment Services"]

    VISITOR --> FRONT
    ADMIN --> FRONT

    FRONT <--> BACK
    BACK <--> DB
    FRONT --> PAYMENTS
```

### Deployment Status

**Development status:** Completed.

**Deployment status:** Previously deployed — The version developed by the team is no longer active, according to the available project information.

### Institutional Website

[Visit the official Comala municipal website](http://www.comala.gob.mx/)

This link is provided exclusively as an institutional
reference and does not represent a live demonstration
of the software version developed by the project team.

## Development & Project Credits

| Contributor | Responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Collaborative full-stack development of the municipal government website. |
| Gabriela Huezo Vargas | Collaborative software development. |
| Liliana Vargas Higareda | Collaborative software development. |
| Adán Cortés Contreras | Collaborative software development. |

## Source Code

The original source code remains available as part of
the completed development work. No GitHub repositories
were created for this project; therefore, no public
GitHub contribution history is available.

The source code is not publicly distributed through
this portfolio. Any publication or redistribution
remains subject to applicable institutional authorization
and intellectual property conditions.

## Institutional & Professional Participation

Participation in the municipal website redevelopment
project provided practical experience in collaborative
software engineering, full-stack web development and
government-oriented institutional systems.

The project strengthened my experience in developing
software from scratch, integrating relational databases,
implementing content management functionality and
modernizing institutional web platforms within a
municipal government environment.

## Institutional Recognition & Performance Evaluation

My participation in the municipal website redevelopment
project is supported by two official institutional documents
issued by the municipal government and my educational
institution.

### Municipal Government Recognition

**Issuing institution:** H. Ayuntamiento de Comala.

This document provides formal recognition of my
participation in the municipal government website
redevelopment project.

<details>
<summary><strong>View Municipal Government Recognition</strong></summary>

<br>

<p align="center">
  <img src="./assets/documentation/municipal-government-recognition.jpeg" alt="Municipal Government Recognition" width="800"/>
</p>

</details>

[![View Certificate](https://img.shields.io/badge/View_Certificate-PDF-1B396A?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./assets/documentation/municipal-government-recognition.pdf)

### Academic Recognition & Performance Evaluation

**Issuing institution:** My educational institution.

**Performance evaluation:** Excellent.

![Performance](https://img.shields.io/badge/Performance-Excellent-D4AF37?style=flat-square)

My performance during the project was formally evaluated
by my educational institution based on the assessment
of my activity reports, resulting in an Excellent
performance evaluation.

This evaluation does not constitute an independent
technical certification of the software.

<details>
<summary><strong>View Academic Performance Recognition</strong></summary>

<br>

<p align="center">
  <img src="./assets/documentation/academic-performance-recognition.jpeg" alt="Academic Performance Recognition - Excellent" width="800"/>
</p>

</details>

[![View Certificate](https://img.shields.io/badge/View_Certificate-PDF-1B396A?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./assets/documentation/academic-performance-recognition.pdf)

## Project Documentation & Evidence

The following documentation supports my technical contributions
and institutional participation in the municipal government
website redevelopment project.

### Available Evidence

- [System architecture](#system-architecture).
- [Content management system](#content-management-system).
- [Visual modernization and dynamic customization](#visual-modernization--dynamic-customization).
- [Database development](#database-development).
- [Authentication and application security](#authentication--application-security).
- [External payment service integration](#external-payment-service-integration).
- [Deployment infrastructure](#deployment-infrastructure).
- [Institutional and professional participation](#institutional--professional-participation).
- [Municipal government recognition](#municipal-government-recognition).
- [Academic recognition and performance evaluation](#academic-recognition--performance-evaluation).
- [Source code availability](#source-code).
- [Official municipal website reference](#institutional-website).

### Institutional Recognition Documents

| Document | Access |
| :--- | :---: |
| Municipal Government Recognition | [View PDF](./assets/documentation/municipal-government-recognition.pdf) |
| Academic Performance Recognition — Excellent | [View PDF](./assets/documentation/academic-performance-recognition.pdf) |

Both documents are also available for visual consultation
in the [Institutional Recognition & Performance Evaluation](#institutional-recognition--performance-evaluation)
section.

### Source Code Evidence

The original source code remains outside the public
portfolio.

No public GitHub contribution history is available
because the project did not use GitHub repositories.

The absence of public repositories does not alter
the completed development status of the project.

## Intellectual Property & Institutional Confidentiality

The Comala Municipal Government Website is a collaborative
institutional software project developed by Ramón Torres
Barajas, Gabriela Huezo Vargas, Liliana Vargas Higareda
and Adán Cortés Contreras.

This portfolio documents individual technical participation
without claiming exclusive authorship of shared components
or unrestricted ownership of institutional software assets.

Confidential source code, personal information,
administrative credentials, database contents,
private infrastructure details and internal security
configurations are intentionally excluded.

All published materials remain subject to applicable
institutional ownership, confidentiality requirements
and corresponding publication authorizations.

---

<div align="center">

**H. Ayuntamiento de Comala · Municipal Government Website · 2025–2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
