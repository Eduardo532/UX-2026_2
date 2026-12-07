# ReunitApp
>

**Course:** Diseño de Experiencia de Usuario e Interacción Humano Computador — UXD-HCI 2026  
**Department:** Departamento de Cs. Computación e Informática  
**University:** Universidad de La Frontera (UFRO), Temuco, Chile

---

## Index
1. [Introduction](#1-introduction)
   - [1.1. The Problem](#11-the-problem)
2. [Team & Roles](#2-team--roles)
3. [Strategy](#3-strategy)
   - [3.1 Value Proposition Canvas](#31-value-proposition-canvas)
   - [3.2 UX Personas](#32-ux-personas)
   - [3.3 Benchmark Analysis](#33-benchmark-analysis)
   - [3.4 Customer Journey Map](#34-customer-journey-map)
4. [Scope](#4-scope)
   - [4.1. Functional Requirements](#41-functional-requirements)
   - [4.2. Restrictions](#42-restrictions)
   - [4.3. Navigation Patterns](#43-navigation-patterns-adopted-from-benchmark)
5. [Structure](#5-structure)
   - [5.1. Navigation Flow](#51-navigation-flow)
6. [Skeleton](#6-skeleton)
   - [6.1. Low-Fi Wireframes](#61-low-fi-wireframes)
7. [Surface](#7-surface)
   - [7.1. Interface Evolution](#71-interface-evolution)
   - [7.2. High Definition Interfaces](#72-high-definition-interfaces)
8. [Annex](#8-annex)
   - [8.1. AI Usage Log](#81-ai-usage-log)
- [Repository Contents](#repository-contents)
  - [Folder Breakdown](#folder-breakdown)
---

## 1. Introduction
### 1.1. The Problem
After a fire or flood, shelters register people in notebooks. There are separated families, sensitive data—health information, details about minors—and several agencies operating in parallel. The system must function under pressure, with untrained volunteer staff, and resolve an explicit tension between visibility, which facilitates reunification, and data protection, which avoids exposing people at risk.
> *"As a volunteer in charge of registering at a shelter, I need to quickly register arriving families and be able to respond if a person is here, without publishing information that exposes minors or people at risk."*

---

## 2. Team & Roles
| Name | Role |
|---|---|
| **Eduardo Gómez** | Project Lead & Designer |
| **Maximiliano Rivas** | Designer |
| **José Rivera** | Designer |

---

## 3. Strategy
> *The strategy defines why the product exists and who it serves. After a fire or flood, shelters still register people in paper notebooks, while separated families, sensitive data (health, minors) and several agencies working in parallel make reunification slow and risky. Our strategy answers one explicit tension: visibility helps families find each other, while data protection keeps minors and people at risk from being exposed.*

**Product objective:** let shelter volunteers quickly register arriving families and answer "is this person here?", without publishing information that exposes minors or people at risk.

**Design constraints:** it must work under pressure, with untrained volunteer staff, and across several organizations.

**Who it serves and what they need**
- **Volunteers (Camila):** fast registration, with little or no training, even when the line is long or the internet goes down.
- **Concerned relatives (Elena):** offline access to emergency plans, communication across shelters, and safe handling of her family's data.
- **Evacuated people (Mauricio):** an instant, trustworthy answer to "is my family here?"

**Strategic principles**
1. **Visibility with protection:** answer "possible match" or "no match", never a public list; release only the minimum needed.
2. **Two actions up front:** "Register person" and "Search person".
3. **Works when the network doesn't:** register offline and synchronize later.
4. **People stay in the loop:** the system suggests candidates with a confidence level; volunteers verify and the family consents.
5. **One record across agencies:** shelters and organizations share a coordinated, role-based view instead of separate notebooks.
6. **Close the loop:** mark people as "reunified" and define retention rules once the emergency ends.

**Differentiation:** the benchmark found no tool that combines registration, cross-shelter search, a shelter map, transfer history, matching tolerant of incomplete data, and offline operation. That combination is our opportunity.

### 3.1 Value Proposition Canvas

📄 [Value Proposition Canvas](Tareas/Value-Proposition-Canvas/%20Value_Proposition_Canvas_EN.pdf)

<img width="1999" height="1438" alt="image" src="https://github.com/user-attachments/assets/7a347868-1491-465f-9c6a-74bd8836635f" />

---

### 3.2. UX Personas

Three personas were identified based on field context and the user story provided for the project scenario. Each persona represents a distinct user type with unique needs, frustrations, and technology usage patterns.

#### 👤 Camila Soto — Shelter Volunteer
> *"I need to register families really fast, the line is huge, people arrive super distressed, and sometimes the school's internet goes down."*

- 24 years old · Chile · University (in progress), Student / Volunteer
- **Key need:** Speed up the shelter's admission line so evacuated families can rest and receive assistance as soon as possible.
- **Main frustration:** The inability to find loved ones using paper records and the exposure of unwanted data via public lists.

#### 👤 Elena Castro — Concerned Mother
> *"Living in an earthquake-prone country, [I am] driven to teach [my] children how to respond during a disaster so [I] can protect them and keep them safe."*

- 27 years old · Chile · University, Marketing
- **Key need:** Offline access to emergency plans and centralized cross-shelter communication.
- **Main frustration:** The risk of sensitive family data becoming compromised or inaccessible during network outages across facilities.

#### 👤 Mauricio Tapia — Evacuated Father
> *"Please, just tell me if my wife and little boy are registered here or if I should go look at the shelter in the next municipality."*

- 41 years old · Chile · High School, Construction Worker
- **Key need:** Confirm if his family is safe in any local facility by getting reliable information instantly.
- **Main frustration:** The sheer inability to find his loved ones using paper registration methods and the exposure of unwanted data if lists are left hanging on a wall in plain sight.

![Camila Soto](Tareas/UX-personas/camila-soto.png)
![Elena Castro](Tareas/UX-personas/elena-castro.png)
![Mauricio Tapia](Tareas/UX-personas/mauricio-tapia.png)

---

### 3.3 Benchmark Analysis

The competitive benchmark identifies domain standards, experience gaps, and differentiation opportunities for a solution that lets people be registered in shelters, searched across multiple locations, and safely reconnected with relatives during emergencies. It follows the 2026 UXD-HCI benchmarking guideline and was completed in October 2026.

📄 [Competitive Benchmark – Shelter Registration & Family Reunification (PDF, 15 pages)](Tareas/Benchmatk/Benchmark_Competitive_Shelter_Reunification_EN.pdf)

[![Cover of the Competitive Benchmark report](Tareas/Benchmatk/benchmark-cover.png)](Tareas/Benchmatk/Benchmark_Competitive_Shelter_Reunification_EN.pdf)

#### Tool Selection & Justification

Six tools were analyzed. The guideline recommends 3–5 tools, but all six are retained because each covers a distinct part of the problem space: status registration, family tracing, institutional case management, privacy, and shelter discovery.

| # | Tool | Category | Justification |
|---|---|---|---|
| 1 | **Safe & Well** — American Red Cross (USA) | Direct competitor | Disaster status registration and family lookup; closest match to the "I am safe / find someone" flow. |
| 2 | **RedSafe** — ICRC | Analog competitor / design reference | Secure services, messaging, maps, and partial offline use; valuable for privacy and progressive-access patterns. |
| 3 | **Register.Find.Reunite** — Australian Red Cross | Direct competitor | Combines registration, search, and permission-based reunification during declared emergencies. |
| 4 | **RAIS** — UNHCR | Analog competitor / institutional reference | Shows how humanitarian organizations structure case management, assistance, referrals, and reporting across multiple actors. |
| 5 | **Restoring Family Links** — ICRC / Family Links Network | Direct humanitarian service | Focuses on tracing missing relatives, confidentiality, consent, and human mediation. |
| 6 | **American Red Cross Shelter Map** | Design reference | Direct geographic pattern for discovering shelters and disaster services without signing in. |

#### Analysis Dimensions

Every tool is evaluated against ten base dimensions from the guideline — identification, target user profile, value proposition, main features, onboarding flow, navigation patterns, visual design and consistency, observable accessibility, notable strengths, and areas for improvement — plus four domain-specific dimensions:

- **Low-connectivity operation:** offline use, downloadable content, or alternative channels when the Internet fails.
- **Time to critical action:** how many conceptual steps separate the user from "register," "search," or "find a shelter."
- **Privacy and consent:** who can see data, what is shared, and how a person-to-person connection is authorized.
- **Coordination across shelters / institutions:** ability to consult, transfer, or coordinate information between sites, organizations, or teams.

#### Key Findings

- **Cross-cutting finding:** the strongest references separate the immediate action (register, search, or locate a service) from sensitive processes such as identity verification, consent, case management, and inter-institutional coordination.
- **Main differentiation opportunity:** no observed solution combines, in one public-and-operational experience, shelter registration, cross-shelter search, shelter mapping, transfer history, matching tolerant of incomplete data, and offline operation.
- **Priority opportunities:** (1) unify registration, search, and shelter map; (2) maintain transfer history without exposing sensitive locations; (3) match across multiple attributes with human verification; (4) support offline-first workflows for shelter staff.

#### Design Decisions

| Decision | Adopt / Reject | Rationale |
|---|---|---|
| Two visible critical actions ("Register person" / "Search person") | ✅ Adopt | From Safe & Well and Register.Find.Reunite: reduces cognitive load under stress. |
| Progressive access | ✅ Adopt | From RedSafe: basic public functions without an account; sensitive operations require authentication or a role. |
| Consent before sharing location/contact | ✅ Adopt | From Register.Find.Reunite and Restoring Family Links: a match must not automatically expose sensitive details. |
| Human mediation for uncertain cases | ✅ Adopt | From Restoring Family Links: complex or high-risk matches are escalated to authorized staff. |
| Shelter map + list | ✅ Adopt | From the Shelter Map: find services by proximity and type, with a list alternative. |
| Modular management and roles | ✅ Adopt with simplification | From RAIS: separate cases, shelters, search, and reports without building an overly dense administrative console. |
| Exclusive dependence on Internet | ❌ Reject | Disaster conditions require local registration and later synchronization. |
| Public directory of people | ❌ Reject | Creates privacy, violence, stalking, and misuse risks; search must be scoped and auditable. |
| Automatic definitive match | ❌ Reject | The system should suggest candidates; human verification and consent complete the reunification. |

#### Limitations

- RAIS requires credentials, so its internal screens could only be analyzed through public modules and official documentation.
- Register.Find.Reunite operates only during declared emergencies, so its operational flow depends on official material.
- Accessibility observations are "observable" only and do not replace a technical WCAG audit.

The full report also includes the comparative feature map, a synthetic comparison table against the group proposal, the proposed functional scope, two additional journey maps (a relative searching for a person and a shelter staff member), and the list of sources.

---

### 3.4 Customer Journey Map

The Customer Journey Map follows **Mauricio Tapia**, the evacuated father from the [UX personas](#32-ux-personas). After being evacuated because of mudslide risk, he reaches a shelter without his wife and little boy and needs to know, quickly, whether they are there. His goal is to confirm instantly and reliably whether his family is safe in a nearby facility.

📄 [Customer Journey Map – Mauricio (PDF)](Tareas/customer-journey-map/Customer%20Journey%20Map%20%E2%80%93%20Mauricio.pdf)

[![Customer Journey Map – Mauricio Tapia](Tareas/customer-journey-map/customer-journey-map.png)](Tareas/customer-journey-map/Customer%20Journey%20Map%20%E2%80%93%20Mauricio.pdf)

#### Stages, Actions & Emotions

The journey has four stages and eleven actions, each paired with an emotion on a satisfaction/frustration curve.

| Stage | Actions & activities | Emotions |
|---|---|---|
| **Arrival & Registration** | 1. Arrives at the shelter<br>2. Waits to register in a paper notebook<br>3. Gives family data to a volunteer | Anxious → Impatient → Wary |
| **Searching for Family** | 4. Asks if his family is here<br>5. Searches notebooks and wall lists<br>6. Weighs going to the next municipality | Desperate → Frustrated → Uncertain |
| **Match & Confirmation** | 7. Volunteer runs People Search<br>8. Verifies family link securely<br>9. Receives match confirmation | Hopeful → Cautious → Relieved |
| **Reunion & Follow-up** | 10. Meets his wife and son<br>11. Record updated, data protected | Joyful → Reassured |

**Key moment:** action 9, receiving the match confirmation, is where frustration turns into relief; satisfaction peaks at action 10, when he meets his wife and son.

#### Value, Barriers & Opportunities

| Stage | Value | Barriers | Opportunities |
|---|---|---|---|
| **Arrival & Registration** | A quick, calm check-in; a plain-language explanation of who can see his family's information; he can register himself and flag that he is looking for his wife and son. | Paper notebooks and a long line slow everything down; untrained volunteers capture data inconsistently; unclear who will read his family's details; family members arrive at different times or shelters. | Fast guided intake with minimum fields; a "looking for family" flag at check-in; privacy notice and consent in one short visual step; register family groups together from day one. |
| **Searching for Family** | A direct answer to "are they here?" without reading pages of names; volunteers can look people up in seconds. | Finding a name means flipping through handwritten pages; lists on walls expose names in plain sight; spelling variations hide real matches; each agency keeps separate records. | People Search for volunteers (name plus approximate age, tolerant of typos); replace wall lists with a private, volunteer-only lookup; answer "possible match" or "no match," never a public list; show search status across shelters. |
| **Match & Confirmation** | Reliable, instant status of where his family is across shelters; confidence that matching never publishes names, minors, or health data; a clear next step. | Records fragmented across municipalities and organizations; fear of a false match or of sharing the wrong person's data; proving a family link without revealing minors' or health information; no protocol for sensitive disclosures. | Cross-Shelter ID Hashing to match records without exposing data; match confidence level plus a simple verification only family would pass; release only the minimum (shelter location and safe status); notify the other party so they can consent before contact. |
| **Reunion & Follow-up** | Certainty that his wife and son are safe and where to meet them; records show "reunited" so nobody keeps searching; trust that the data stays protected. | Travel and coordination between municipalities under stress; outdated records keep listing reunited people as missing; leftover paper copies keep data exposed; no way to confirm the data was removed or restricted. | Mark "reunited" across all shelters to close the search; share directions and a safe meeting point; retention and deletion rules once the emergency ends; a feedback loop so volunteers can flag errors. |

> **Design tension to resolve:** visibility helps families find each other, while data protection keeps people at risk from being exposed. Every opportunity above aims to deliver both, under pressure and with untrained volunteers.

---

---|
| Visibility with protection | Search answers "possible match" or "no match" and never shows a list of people (04, 05) |
| Two actions up front | "Register person or family" and "Search person" on the home screen (01) |
| Works when the network doesn't | Offline notice with records saved on the phone, waiting to be sent (01, 02, 03) |
| People stay in the loop | Confidence level, volunteer verification and a question only the family can answer (05, 06) |
| One record across agencies | Search across all shelters and transfers between them (04, 07, 07A–07C) |
| Close the loop | "Mark as reunited" action and "Reunited" tab (06, 06B, 06C) |

## 4. Scope

> *The scope states what the product does and what it does not. Everything below serves one goal.*

**Main goal:** people who are separated, or who are looking for their relatives, can **be reunited**.

**Scope delimitation.** The project has one main flow, **Register**, and three secondary flows: **Search person**, **Reunification** and **Shelters**. Register is the main flow because every other flow depends on it: without a registered person there is nobody to search for, verify, reunite or transfer. The secondary flows are chained to it, and none can be removed without breaking the path to reunification. Offline operation is not a separate flow: it is the Register flow running with no network, so its screens belong to the main flow.

| Flow | Role | Goal | Hi-Fi screens |
|---|---|---|---|
| **Register** | Main flow | Sign in and register a person or family group in two steps, with consent and protection of minors, online or offline. | 00, 01 (online and offline), 02 (online and offline), 03 (online and offline) |
| **Search person** | Secondary flow | Find out privately whether a person is in a shelter and start the verification. | 04, 05, 05A |
| **Reunification** | Secondary flow | Verify possible matches with human mediation, follow cases in contact and mark people as reunited. | 06, 06B, 06C |
| **Shelters** | Secondary flow | See shelters with their occupancy and register the transfer of a person to another shelter. | 07, 07A, 07B, 07C |

### 4.1. Functional Requirements

#### Main flow: Register

| # | Requirement | Screens |
|---|---|---|
| FR-01 | Sign in with username and password to access the shelter team space. | 00 |
| FR-02 | Home screen with two critical actions up front: "Register person or family" and "Search person", plus today's figures and pending shift tasks. | 01 |
| FR-03 | Guided registration of a family group in two steps (basic data; privacy and consent), with minimum fields and a "looking for a relative" flag. | 02, 03 |
| FR-04 | Minors are protected by default: their data is never searchable or shown in results. | 02, 03 |
| FR-05 | Plain-language consent that sets who can find the person (searchable or not) and protects health data. | 03 |
| FR-06 | Registration keeps working with no network: a "no connection" status, a notice with the records saved on the phone, and a "Save record" last step that queues the record to be sent when the network returns. | 01, 02, 03 (offline) |

#### Secondary flow: Search person

| # | Requirement | Screens |
|---|---|---|
| FR-07 | Private search by partial name and approximate age, in this shelter or in all of them; it never shows a list of people. | 04 |
| FR-08 | Result as "possible match" or "no match" with a confidence level, releasing only the shelter and the status. | 05 |
| FR-09 | Accompanied verification: a question only the family knows and consent from both parties before sharing data. | 05A |

#### Secondary flow: Reunification

| # | Requirement | Screens |
|---|---|---|
| FR-10 | Case inbox with human mediation, split into "To verify", "In contact" and "Reunited". | 06, 06B, 06C |
| FR-11 | Mark a case as "reunited" and update the counters of every tab. | 06B, 06C |

#### Secondary flow: Shelters

| # | Requirement | Screens |
|---|---|---|
| FR-12 | Map and list of shelters with occupancy and availability. | 07 |
| FR-13 | Register a transfer: person to transfer, list of available destination shelters (full ones cannot be chosen) and confirmation that stays "pending" until the destination confirms arrival. | 07A, 07B, 07C |

The interfaces for each screen are in [section 6.1](#61-low-fi-wireframes) (wireframes) and in the [Figma file](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (Hi-Fi).

### 4.2. Restrictions

- **No public directory of people.** Search answers "possible match" or "no match" and never lists names.
- **The system suggests, a person verifies.** There is no automatic definitive match; contact and sensitive location are shared only after both parties consent.
- **Minors and health data are protected** and never appear in results.
- **Pressure and low training.** Volunteers use it standing, in a queue and with little training, so each task must take few steps and few fields.
- **Unreliable network.** Registration cannot depend on an Internet connection.
- **Several organizations.** Information is shared across shelters under role-based access, not in separate notebooks.
- **Mobile first.** The interface is designed for a phone and written in Spanish, the language of its users.

### 4.3. Navigation Patterns (adopted from benchmark)

| Pattern | Origin | Where it appears |
|---|---|---|
| Two visible critical actions | Safe & Well, Register.Find.Reunite | Home (01) |
| Progressive access | RedSafe | Sign-in (00); sensitive steps only after verification |
| Consent before sharing data | Register.Find.Reunite, Restoring Family Links | Registration (03), verification (05A) |
| Human mediation for uncertain cases | Restoring Family Links | Reunifications (06) |
| Shelter map + list | American Red Cross Shelter Map | Shelters (07) |
| Persistent bottom navigation with five sections | Mobile standard, adapted | Inicio, Registrar, Buscar, Reencuentros, Albergues |

---

## 5. Structure

> *The structure defines how the screens connect and how people move through them.*

### 5.1. Navigation Flow

The flow covers every feature in the [scope](#4-scope): one main flow, **Register**, and three secondary flows, **Search person**, **Reunification** and **Shelters**. After signing in, Home (01) is the hub; the bottom menu (Inicio, Registrar, Buscar, Reencuentros, Albergues) gives access to every section from any screen.

```mermaid
flowchart LR
    L["00 Log in"] --> H["01 Home"]

    subgraph REG["Main flow: Register"]
        direction LR
        H -->|Register| R1["02 Basic data"]
        R1 --> R2["03 Privacy and consent"]
        R2 -->|Finish| H
        R1 -.->|No network| O1["02 Basic data (offline)"]
        O1 --> O2["03 Save record (offline)"]
        O2 -.->|Network returns| Q["Queue sent"]
    end

    subgraph SEA["Secondary flow: Search person"]
        direction LR
        H -->|Search| S1["04 Search person"]
        S1 --> S2["05 Result"]
        S2 --> S3["05A Start verification"]
        S3 -->|Back| S2
        S2 -->|Back| S1
    end

    subgraph REU["Secondary flow: Reunification"]
        direction LR
        H -->|Reunifications| C1["06 To verify"]
        C1 --> C2["06B In contact"]
        C2 -->|Mark as reunited| C3["06C Reunited"]
    end

    subgraph SHE["Secondary flow: Shelters"]
        direction LR
        H -->|Shelters| A1["07 Shelters"]
        A1 -->|Register transfer| A2["07A Register transfer"]
        A2 --> A3["07B Destination chosen"]
        A3 -->|Confirm| A4["07C Transfer registered"]
        A4 -->|Back to Shelters| A1
    end
```

Offline operation is part of the Register flow: the offline screens (01, 02 and 03) replace the online ones when there is no network, and the saved records are sent when the network returns.

The diagram is also in the [Figma file](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538), section "Flujo de navegación · Structure".

---

## 6. Skeleton

> *The skeleton defines the layout of each screen: where every element goes, before color and typography.*

### 6.1. Low-Fi Wireframes

#### Paper sketches

The first Low-Fi step was done by hand on paper: three sketches, one per core task. They were digitized in a single document: 📄 [Paper sketches (PDF)](Tareas/low-fi-sketches/lofi%20albergues.pdf).

| Sketch | What it shows | Preview |
|---|---|---|
| **Person search** | Search form (name, family code, optional phone) and the result with a possible match and a "request contact" action. | <a href="Tareas/low-fi-sketches/lofi-1-busqueda-de-persona.png"><img src="Tareas/low-fi-sketches/lofi-1-busqueda-de-persona.png" alt="Person search paper sketch" width="260"></a> |
| **Family arrival registration** | Register a family (name, number of members, adults and minors) and the confirmation with the family code and a note to assign a shelter. | <a href="Tareas/low-fi-sketches/lofi-2-registro-llegada-familia.png"><img src="Tareas/low-fi-sketches/lofi-2-registro-llegada-familia.png" alt="Family arrival registration paper sketch" width="260"></a> |
| **Update family record** | Choose what to update (members, status, general info) and edit each member of the family. | <a href="Tareas/low-fi-sketches/lofi-3-actualizar-ficha-familiar.png"><img src="Tareas/low-fi-sketches/lofi-3-actualizar-ficha-familiar.png" alt="Update family record paper sketch" width="260"></a> |

The sketches already show the idea that the Hi-Fi keeps: a short form with minimum fields, a confirmation with a code, and a search that answers without listing people. The digital wireframes below refine them and add the flows that came later (verification, reunification, transfers and offline operation).

#### Digital wireframes

The wireframes were designed in Figma and translate the strategy into seventeen mobile screens (including offline and flow variants) for shelter volunteers, in black and white and aligned with the Hi-Fi interfaces. The interface is written in Spanish, the language of its users.

🔗 [Wireframes in Figma](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (section "Wireframes" of the Avances page) · [First version](https://www.figma.com/design/Dz2on0puOLTvwFHMIQcPQh/Wireframes-%E2%80%93-Registro-y-reencuentro-en-albergues?node-id=5-372&t=MwqZnuO3vGndo0zM-0)

#### Screens

Select an image to open it at full size.

| # | Screen | Purpose | Preview |
|---|---|---|---|
| 00 | **Log in** | Username and password sign-in for the shelter team; a single action. | <a href="Tareas/wireframes/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png"><img src="Tareas/wireframes/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png" alt="Log in wireframe" width="220"></a> |
| 01 | **Home (offline)** | Shelter dashboard with the two critical actions on top, an offline notice, today's figures and pending shift tasks. | <a href="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png" alt="Home (offline) wireframe" width="220"></a> |
| 01 | **Home (online)** | Same dashboard with a connection: no offline notice. | <a href="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png"><img src="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png" alt="Home (online) wireframe" width="220"></a> |
| 02 | **Register: basic data** | Step 1 of 2: guided family-group intake with minimum fields and a "looking for a relative" flag; minors are protected by default. | <a href="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png"><img src="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png" alt="Register: basic data wireframe" width="220"></a> |
| 02 | **Register: basic data (offline)** | Same step with a notice: the record is saved on the phone and sent when the network returns. | <a href="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png" alt="Register: basic data (offline) wireframe" width="220"></a> |
| 03 | **Register: privacy and consent** | Step 2 of 2: plain-language consent, visibility choice (searchable or not) and protection of health data and minors. | <a href="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png"><img src="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png" alt="Register: privacy and consent wireframe" width="220"></a> |
| 03 | **Register: privacy and consent (offline)** | Same step offline: the record is stored locally and synced later. | <a href="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png" alt="Register: privacy and consent (offline) wireframe" width="220"></a> |
| 04 | **Search person** | Private search by partial name and approximate age, in this shelter or in all of them. | <a href="Tareas/wireframes/04%20%C2%B7%20Buscar%20persona.png"><img src="Tareas/wireframes/04%20%C2%B7%20Buscar%20persona.png" alt="Search person wireframe" width="220"></a> |
| 05 | **Search result** | "Possible match" with a confidence level; only the minimum is released until both parties consent. | <a href="Tareas/wireframes/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png"><img src="Tareas/wireframes/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png" alt="Search result wireframe" width="220"></a> |
| 05A | **Start verification** | Accompanied verification: a question only the family knows, then consent from both parties. | <a href="Tareas/wireframes/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png"><img src="Tareas/wireframes/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png" alt="Start verification wireframe" width="220"></a> |
| 06 | **Reunifications: to verify** | Case inbox with human mediation: verification question and consent. | <a href="Tareas/wireframes/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png"><img src="Tareas/wireframes/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png" alt="Reunifications: to verify wireframe" width="220"></a> |
| 06B | **Reunifications: in contact** | Case with an agreed meeting point and the "Mark as reunited" action. | <a href="Tareas/wireframes/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png"><img src="Tareas/wireframes/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png" alt="Reunifications: in contact wireframe" width="220"></a> |
| 06C | **Reunifications: reunited** | Final stage: reunited cases, including the one just closed, with updated counters. | <a href="Tareas/wireframes/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png"><img src="Tareas/wireframes/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png" alt="Reunifications: reunited wireframe" width="220"></a> |
| 07 | **Shelters** | Map and list of shelters with occupancy; entry point to register a transfer. | <a href="Tareas/wireframes/07%20%C2%B7%20Albergues.png"><img src="Tareas/wireframes/07%20%C2%B7%20Albergues.png" alt="Shelters wireframe" width="220"></a> |
| 07A | **Register transfer** | Person to transfer and the list of destination shelters; full shelters cannot be chosen. | <a href="Tareas/wireframes/07A%20%C2%B7%20Registrar%20traslado.png"><img src="Tareas/wireframes/07A%20%C2%B7%20Registrar%20traslado.png" alt="Register transfer wireframe" width="220"></a> |
| 07B | **Register transfer: destination chosen** | Once a destination is selected, "Confirm transfer" is enabled. | <a href="Tareas/wireframes/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png"><img src="Tareas/wireframes/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png" alt="Register transfer: destination chosen wireframe" width="220"></a> |
| 07C | **Transfer registered** | Confirmation with a summary; the destination shelter still has to confirm arrival. | <a href="Tareas/wireframes/07C%20%C2%B7%20Traslado%20registrado.png"><img src="Tareas/wireframes/07C%20%C2%B7%20Traslado%20registrado.png" alt="Transfer registered wireframe" width="220"></a> |

#### From Strategy to Screens

| Strategic principle | Where it appears |
|---|

---

## 7. Surface

> *The surface is the visual layer: color, typography and the final look of every screen.*

### 7.1. Interface Evolution

The interface went through three stages: paper sketches, digital wireframes and high-definition (Hi-Fi) screens. The table lists the key changes and why they were made.

| Stage | Change | Reason |
|---|---|---|
| Paper → wireframe | The search asked for family name, family code and phone; the wireframe searches by **partial name and approximate age**. | A person under stress may not remember a code or a phone number, and the benchmark recommends tolerant search that never shows a list of people. |
| Paper → wireframe | The family registration (name, number of members, adults and minors) became a **group with a holder, members and protected minors**, plus a consent step. | Minors and health data must not be searchable; consent has to be explicit and in plain language. |
| Paper → wireframe | "Update family record" was **not carried to the screens**. | The scope prioritizes registering, searching, reuniting and transferring people; editing a record can come later. |
| Wireframe → Hi-Fi | A **log-in screen** with username and password was added (00). | Access is limited to the shelter team, and it keeps sensitive data away from the public. |
| Wireframe → Hi-Fi | Registration went from **three steps to two** (basic data; privacy and consent). | Fewer steps shorten intake when there is a queue and volunteers have little training. |
| Wireframe → Hi-Fi | **Offline versions** of Home, basic data and privacy were drawn, with a notice about records saved on the phone and a "Save record" action. | The network may fail during an emergency, and registration cannot depend on it. |
| Wireframe → Hi-Fi | The search result gained **a verification screen** (05A); "Back" replaced the action to notify another shelter. | The system suggests and a person verifies. Notifying another shelter would add a process that is out of scope. |
| Wireframe → Hi-Fi | Reunification was split into **"to verify", "in contact" and "reunited"** screens, with counters that update. | It shows the full life of a case and closes the loop when people are reunited. |
| Wireframe → Hi-Fi | A **transfer flow** was added to Shelters (person, available destinations, confirmation). | Transfers between shelters are part of reunification when people move, and a full shelter cannot be chosen. |
| Wireframe → Hi-Fi | Black and white gave way to a **blue palette** with green and amber for states, and the **Atkinson Hyperlegible Next** typeface. | Clear states under pressure and a typeface designed for legibility. |

### 7.2. High Definition Interfaces

The Hi-Fi screens were designed in Figma and exported as images. They are grouped by flow, matching the [scope](#4-scope). The interface is in Spanish, the language of its users. Select an image to open it at full size.

🔗 [Hi-Fi in Figma](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538)

#### Main flow: Register

| # | Screen | Preview |
|---|---|---|
| 00 | **Log in** | <a href="Tareas/hi-fi/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png"><img src="Tareas/hi-fi/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png" alt="Log in Hi-Fi" width="200"></a> |
| 01 | **Home (online)** | <a href="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png"><img src="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png" alt="Home (online) Hi-Fi" width="200"></a> |
| 01 | **Home (offline)** | <a href="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png" alt="Home (offline) Hi-Fi" width="200"></a> |
| 02 | **Basic data** | <a href="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png"><img src="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png" alt="Basic data Hi-Fi" width="200"></a> |
| 02 | **Basic data (offline)** | <a href="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png" alt="Basic data (offline) Hi-Fi" width="200"></a> |
| 03 | **Privacy and consent** | <a href="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png"><img src="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png" alt="Privacy and consent Hi-Fi" width="200"></a> |
| 03 | **Privacy and consent (offline)** | <a href="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png" alt="Privacy and consent (offline) Hi-Fi" width="200"></a> |

#### Secondary flow: Search person

| # | Screen | Preview |
|---|---|---|
| 04 | **Search person** | <a href="Tareas/hi-fi/04%20%C2%B7%20Buscar%20persona.png"><img src="Tareas/hi-fi/04%20%C2%B7%20Buscar%20persona.png" alt="Search person Hi-Fi" width="200"></a> |
| 05 | **Search result** | <a href="Tareas/hi-fi/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png"><img src="Tareas/hi-fi/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png" alt="Search result Hi-Fi" width="200"></a> |
| 05A | **Start verification** | <a href="Tareas/hi-fi/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png"><img src="Tareas/hi-fi/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png" alt="Start verification Hi-Fi" width="200"></a> |

#### Secondary flow: Reunification

| # | Screen | Preview |
|---|---|---|
| 06 | **To verify** | <a href="Tareas/hi-fi/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png"><img src="Tareas/hi-fi/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png" alt="To verify Hi-Fi" width="200"></a> |
| 06B | **In contact** | <a href="Tareas/hi-fi/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png"><img src="Tareas/hi-fi/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png" alt="In contact Hi-Fi" width="200"></a> |
| 06C | **Reunited** | <a href="Tareas/hi-fi/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png"><img src="Tareas/hi-fi/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png" alt="Reunited Hi-Fi" width="200"></a> |

#### Secondary flow: Shelters

| # | Screen | Preview |
|---|---|---|
| 07 | **Shelters** | <a href="Tareas/hi-fi/07%20%C2%B7%20Albergues.png"><img src="Tareas/hi-fi/07%20%C2%B7%20Albergues.png" alt="Shelters Hi-Fi" width="200"></a> |
| 07A | **Register transfer** | <a href="Tareas/hi-fi/07A%20%C2%B7%20Registrar%20traslado.png"><img src="Tareas/hi-fi/07A%20%C2%B7%20Registrar%20traslado.png" alt="Register transfer Hi-Fi" width="200"></a> |
| 07B | **Destination chosen** | <a href="Tareas/hi-fi/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png"><img src="Tareas/hi-fi/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png" alt="Destination chosen Hi-Fi" width="200"></a> |
| 07C | **Transfer registered** | <a href="Tareas/hi-fi/07C%20%C2%B7%20Traslado%20registrado.png"><img src="Tareas/hi-fi/07C%20%C2%B7%20Traslado%20registrado.png" alt="Transfer registered Hi-Fi" width="200"></a> |

---

## 8. Annex

### 8.1. AI Usage Log

This log records how generative AI was used in the project, what it produced and what the team decided. The team is responsible for every decision and every deliverable.

#### Tools

| Tool | Provider | Use |
|---|---|---|
| Claude (with the Figma connector) | Anthropic | Palette and typography suggestion, wireframes, Hi-Fi edits.|
| Figma Make | Figma | First version of the Hi-Fi screens, later edited in Figma. |

#### Log

| # | Date | Task | What the AI produced | What the team did and decided | Where it is used |
|---|---|---|---|---|---|
| 1 | Dec 2026 | Choose a color palette and typography for the Hi-Fi | A board in Figma comparing palettes, button usage and fonts, with a suggestion. | The team **selected the light-blue palette** and the **Atkinson Hyperlegible Next** typeface suggested. | Hi-Fi (section 7) |
| 2 | Dec 2026 | Low-Fi design | Nothing: the **Low-Fi sketches were drawn by hand by the team**. | The team designed the three paper sketches and digitized them. | Paper sketches (section 6.1) |
| 3 | Dec 2026 | Digital wireframes | Black-and-white wireframes built in Figma from the paper sketches and the Hi-Fi screens, with a title and a description each. | The team reviewed them, asked for corrections (for example, removing the "notify another shelter" action) and exported the images. | Wireframes (section 6.1) |
| 4 | Dec 2026 | High-definition interfaces | Edits and new screens in Figma on top of the first Hi-Fi: a username and password log-in, online and offline versions of Home and registration, a transfer flow, and fixes to the reunification screens and counters. | The team defined every change, checked the result and exported the final images. | Hi-Fi (section 7) |

#### What the team did without AI
- Readme redaction
- The problem definition, the value proposition, the personas, the benchmark and the customer journey map.
- The decision to leave out features, such as updating the family record and notifying another shelter, and the definition of the main and secondary flows.
- The hand-drawn Low-Fi sketches.
- The final review of every deliverable before it was committed.

#### Verification

The AI output was compared with the Figma file and with the repository before use. The text of the interface is in Spanish, and the documentation is in English, as the course requires. The reasons in section 7.1 were drafted by the AI from the project constraints, and the team reviews them.

---

## Repository Contents

```text
.
├── README.md
└── Tareas/
    ├── Value-Proposition-Canvas/
    │   └──  Value_Proposition_Canvas_EN.pdf
    ├── UX-personas/
    │   ├── UX Person.pdf
    │   ├── camila-soto.png
    │   ├── elena-castro.png
    │   └── mauricio-tapia.png
    ├── Benchmatk/
    │   ├── Benchmark_Competitive_Shelter_Reunification_EN.pdf
    │   └── benchmark-cover.png
    ├── customer-journey-map/
    │   ├── Customer Journey Map – Mauricio.pdf
    │   └── customer-journey-map.png
    ├── hi-fi/
    │   └── 00 … 07C PNG screens (17 files)
    ├── low-fi-sketches/
    │   ├── lofi albergues.pdf
    │   ├── lofi-1-busqueda-de-persona.png
    │   ├── lofi-2-registro-llegada-familia.png
    │   └── lofi-3-actualizar-ficha-familiar.png
    └── wireframes/
        ├── 00 · Iniciar sesión.png
        ├── 01 · Inicio (sin conexión).png
        ├── 01 · Inicio (en línea).png
        ├── 02 · Registrar · Datos básicos.png
        ├── 02 · Registrar · Datos básicos (sin conexión).png
        ├── 03 · Registrar · Privacidad.png
        ├── 03 · Registrar · Privacidad (sin conexión).png
        ├── 04 · Buscar persona.png
        ├── 05 · Buscar · Resultado.png
        ├── 05A · Buscar · Iniciar verificación.png
        ├── 06 · Reencuentros · Por verificar.png
        ├── 06B · Reencuentros · En contacto.png
        ├── 06C · Reencuentros · Reunidos.png
        ├── 07 · Albergues.png
        ├── 07A · Registrar traslado.png
        ├── 07B · Registrar traslado · Destino elegido.png
        ├── 07C · Traslado registrado.png
        └── figma.md
```

### Folder Breakdown

| Path | What it contains | Description |
|---|---|---|
| `README.md` | Project documentation | Project overview: the problem, team, and every completed strategy activity (sections 1–3). |
| `Tareas/` | Course deliverables | Parent folder with one subfolder per completed activity of the UXD-HCI course. |
| `Tareas/Value-Proposition-Canvas/` | `Value_Proposition_Canvas_EN.pdf` | One-page Value Proposition Canvas ([section 3.1](#31-value-proposition-canvas)). |
| `Tareas/UX-personas/` | `UX Person.pdf`, `camila-soto.png`, `elena-castro.png`, `mauricio-tapia.png` | The three UX personas ([section 3.2](#32-ux-personas)): a three-page PDF with one sheet per persona, plus one PNG image for each. |
| `Tareas/Benchmatk/` | `Benchmark_Competitive_Shelter_Reunification_EN.pdf`, `benchmark-cover.png` | The 15-page Competitive Benchmark report ([section 3.3](#33-benchmark-analysis)) and a preview image of its cover. |
| `Tareas/customer-journey-map/` | `Customer Journey Map – Mauricio.pdf`, `customer-journey-map.png` | Customer Journey Map for Mauricio Tapia ([section 3.4](#34-customer-journey-map)) and a PNG preview that displays directly on GitHub. |
| `Tareas/hi-fi/` | `00`–`07C` PNG screens | The 17 high-definition interfaces exported from Figma ([section 7.2](#72-high-definition-interfaces)). |
| `Tareas/low-fi-sketches/` | `lofi albergues.pdf`, three PNG previews | Digitized paper sketches of the first Low-Fi step ([section 6.1](#61-low-fi-wireframes)): person search, family arrival registration and update of the family record. |
| `Tareas/wireframes/` | `00`–`07C` PNG screens, `figma.md` | Seventeen black-and-white wireframes exported from Figma ([section 6.1](#61-low-fi-wireframes)) and the links to the Figma files. |

> New activities should be added as a new subfolder inside `Tareas/`, and this section updated to match.




