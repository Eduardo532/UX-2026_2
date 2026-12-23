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
9. [Human-AI Layer (Milestone 2)](#9-human-ai-layer-milestone-2)
   - [9.1. Changes from feedback](#91-changes-from-feedback)
   - [9.2. The AI feature](#92-the-ai-feature)
   - [9.3. Autonomy contract](#93-autonomy-contract)
   - [9.4. Error and uncertainty design](#94-error-and-uncertainty-design)
   - [9.5. Human-AI guidelines self-audit](#95-human-ai-guidelines-self-audit-amershi-et-al)
   - [9.6. Heuristic and accessibility evaluation](#96-heuristic-and-accessibility-evaluation)
   - [9.7. AI behavior evaluation plan](#97-ai-behavior-evaluation-plan-wizard-of-oz)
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
| **Register** | Main flow | Sign in and register a person or family group in three steps (basic data, optional facial identifier, privacy and consent), with protection of minors, online or offline. | 00, 01 (online and offline), 02 (online and offline), 02A, 02B, 03 (online and offline), 03A |
| **Search person** | Secondary flow | Find out privately whether a person is in a shelter, by form or by photo, and start the verification. | 04, 04A, 04B, 04C, 05, 05C, 05D, 05A |
| **Reunification** | Secondary flow | Verify possible matches with human mediation, follow cases in contact and mark people as reunited. | 06, 06B, 06C |
| **Shelters** | Secondary flow | See shelters with their occupancy and register the transfer of a person to another shelter. | 07, 07A, 07B, 07C |

### 4.1. Functional Requirements

#### Main flow: Register

| # | Requirement | Screens |
|---|---|---|
| FR-01 | Sign in with username and password to access the shelter team space. | 00 |
| FR-02 | Home screen with two critical actions up front: "Register person or family" and "Search person", plus today's figures and pending shift tasks. | 01 |
| FR-03 | Guided registration of a family group in three steps (basic data; optional facial identifier; privacy and consent), with minimum fields and a "looking for a relative" flag. | 02, 02A, 02B, 03 |
| FR-04 | Minors are protected by default: their data is never searchable or shown in results. | 02, 03 |
| FR-05 | Plain-language consent that sets who can find the person (searchable or not) and protects health data. | 03 |
| FR-06 | Registration keeps working with no network: a "no connection" status, a notice with the records saved on the phone, and a "Save record" last step that queues the record to be sent when the network returns. Offline keeps two steps; the facial identifier is not offered. | 01, 02, 03 (offline) |
| FR-14 | Optional facial identifier for adults, created on the phone with consent. The photo is discarded; only a numeric code is kept. It can be skipped or deleted. | 02A, 02B |
| FR-15 | Every photo screen shows the message "We do not store photos". No facial identifier is created for minors. | 02A, 04A |
| FR-16 | The privacy consent links to the full privacy notice, so the volunteer can read it aloud. | 03, 03A |
| FR-17 | Group members can be edited or removed before finishing the registration. | 02 |

#### Secondary flow: Search person

| # | Requirement | Screens |
|---|---|---|
| FR-07 | Private search by partial name and approximate age, in this shelter or in all of them; it never shows a list of people. Manual search is always available. The recent searches can be cleared. | 04 |
| FR-18 | Search by photo (AI): the app makes a temporary identifier on the phone, compares it and returns a possible match with a confidence level. | 04A, 04B, 05C |
| FR-19 | Safety net for AI errors: an unreadable photo or a missing match always offers manual search or another photo; "no match" never says the person is not there. | 04C, 05D |
| FR-08 | Result as "possible match" or "no match" with a confidence level, releasing only the status. The shelter, contact and health data stay protected until both parties consent. | 05, 05C |
| FR-09 | Accompanied verification: the searching person answers a question only the family knows; the system compares it with the registered answer, which is never shown, and both parties must consent before sharing data. | 05A, 06 |

#### Secondary flow: Reunification

| # | Requirement | Screens |
|---|---|---|
| FR-10 | Case inbox with human mediation, split into "To verify", "In contact" and "Reunited"; each tab shows only its own cases, and reunited cases show a family alias and a date. | 06, 06B, 06C |
| FR-11 | Mark a case as "reunited" and update the counters of every tab. | 06B, 06C |

#### Secondary flow: Shelters

| # | Requirement | Screens |
|---|---|---|
| FR-12 | Map with labeled markers and list of shelters with occupancy and availability. | 07 |
| FR-13 | Register a transfer: group to transfer (with a clear note that the whole group moves and an option to change it), list of available destination shelters (full ones cannot be chosen) and confirmation that stays "pending" until the destination confirms arrival. | 07A, 07B, 07C |

The interfaces for each screen are in [section 6.1](#61-low-fi-wireframes) (wireframes) and in the [Figma file](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (Hi-Fi).

### 4.2. Restrictions

- **No public directory of people.** Search answers "possible match" or "no match" and never lists names.
- **The system suggests, a person verifies.** There is no automatic definitive match; the shelter, contact and sensitive location are shared only after both parties consent.
- **Photos are never stored.** Face recognition runs on the phone, only a numeric identifier is kept, minors are excluded, and manual search is always available.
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
| Consent before sharing data | Register.Find.Reunite, Restoring Family Links | Registration (03, 03A), photo screens (02A, 04A), verification (05A) |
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
        R1 --> RF["02A Facial identifier (optional)"]
        RF -->|Create| RF2["02B Identifier created"]
        RF2 --> R2["03 Privacy and consent"]
        RF -->|Skip| R2
        R2 -.->|Read notice| RN["03A Privacy notice"]
        RN -.-> R2
        R2 -->|Finish| H
        R1 -.->|No network| O1["02 Basic data (offline)"]
        O1 --> O2["03 Save record (offline)"]
        O2 -.->|Network returns| Q["Queue sent"]
    end

    subgraph SEA["Secondary flow: Search person"]
        direction LR
        H -->|Search| S1["04 Search person"]
        S1 -->|Search by form| S2["05 Result"]
        S1 -->|Search by photo| P1["04A By photo"]
        P1 --> P2["04B Analyzing"]
        P2 --> P3["05C Photo result"]
        P1 -->|Unreadable photo| P4["04C Photo not valid"]
        P3 -->|Not the person| P5["05D No match by photo"]
        P4 -->|Search manually| S1
        P5 -->|Search manually| S1
        P3 --> S3["05A Start verification"]
        S2 --> S3
        S3 -->|Back| S2
        S3 -->|Wrong answer| P6["05E Verification failed"]
        P6 -->|Try again| S3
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

Offline operation is part of the Register flow: the offline screens (01, 02 and 03) replace the online ones when there is no network, and the saved records are sent when the network returns. Offline keeps two registration steps and does not offer the facial identifier.

Photo search is a shortcut, not a replacement: the manual form stays available, and both error screens (04C and 05D) lead back to it.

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

The wireframes were designed in Figma and translate the strategy into twenty-nine mobile screens (including offline, AI and flow variants), all 390 × 1100 for shelter volunteers, in black and white and aligned with the Hi-Fi interfaces. The interface is written in Spanish, the language of its users.

🔗 [Wireframes in Figma](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (section "Wireframes" of the Avances page) · [First version](https://www.figma.com/design/Dz2on0puOLTvwFHMIQcPQh/Wireframes-%E2%80%93-Registro-y-reencuentro-en-albergues?node-id=5-372&t=MwqZnuO3vGndo0zM-0)

#### Screens

Select an image to open it at full size.

| # | Screen | Purpose | Preview |
|---|---|---|---|
| 00 | **Log in** | Username and password sign-in for the shelter team; a single action, with a password-recovery link and a help contact. | <a href="Tareas/wireframes/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png"><img src="Tareas/wireframes/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png" alt="Log in wireframe" width="220"></a> |
| 01 | **Home (offline)** | Shelter dashboard with the two critical actions on top, an offline notice, today's figures and pending shift tasks. | <a href="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png" alt="Home (offline) wireframe" width="220"></a> |
| 01 | **Home (online)** | Same dashboard with a connection: no offline notice. | <a href="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png"><img src="Tareas/wireframes/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png" alt="Home (online) wireframe" width="220"></a> |
| 02 | **Register: basic data** | Step 1 of 3: form for the new member and the group list with Edit and Remove; minors are protected by default. | <a href="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png"><img src="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png" alt="Register: basic data wireframe" width="220"></a> |
| 02A | **Register: facial identifier (optional)** | Step 2 of 3: "We do not store photos", consent, capture, and the option to skip. No identifier for minors. | <a href="Tareas/wireframes/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29.png"><img src="Tareas/wireframes/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29.png" alt="Register: facial identifier (optional) wireframe" width="220"></a> |
| 02B | **Register: identifier created** | Confirms the photo was discarded and shows the code; continue or delete the identifier. | <a href="Tareas/wireframes/02B%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20creado.png"><img src="Tareas/wireframes/02B%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20creado.png" alt="Register: identifier created wireframe" width="220"></a> |
| 02 | **Register: basic data (offline)** | Same step with a notice: the record is saved on the phone and sent when the network returns. No facial identifier offline. | <a href="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png" alt="Register: basic data (offline) wireframe" width="220"></a> |
| 03 | **Register: privacy and consent** | Step 3 of 3: plain-language consent, visibility choice, protection of health data and minors, and a link to the full notice. | <a href="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png"><img src="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png" alt="Register: privacy and consent wireframe" width="220"></a> |
| 03A | **Privacy notice** | Full notice the volunteer can read aloud: data kept, who sees it, photos, rights and how data is shared. | <a href="Tareas/wireframes/03A%20%C2%B7%20Registrar%20%C2%B7%20Aviso%20de%20privacidad.png"><img src="Tareas/wireframes/03A%20%C2%B7%20Registrar%20%C2%B7%20Aviso%20de%20privacidad.png" alt="Privacy notice wireframe" width="220"></a> |
| 03 | **Register: privacy and consent (offline)** | Same step offline: the record is stored locally and synced later. | <a href="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/wireframes/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png" alt="Register: privacy and consent (offline) wireframe" width="220"></a> |
| 04 | **Search person** | Private manual search by partial name and approximate age, optional "Search by photo", and a clear-history link. | <a href="Tareas/wireframes/04%20%C2%B7%20Buscar%20persona.png"><img src="Tareas/wireframes/04%20%C2%B7%20Buscar%20persona.png" alt="Search person wireframe" width="220"></a> |
| 04A | **Search: by photo** | "We do not store photos", consent, camera or gallery. Adults only. | <a href="Tareas/wireframes/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto.png"><img src="Tareas/wireframes/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto.png" alt="Search: by photo wireframe" width="220"></a> |
| 04B | **Search: analyzing photo** | AI progress; the identifier is made on the phone and the volunteer can cancel. | <a href="Tareas/wireframes/04B%20%C2%B7%20Buscar%20%C2%B7%20Analizando%20foto.png"><img src="Tareas/wireframes/04B%20%C2%B7%20Buscar%20%C2%B7%20Analizando%20foto.png" alt="Search: analyzing photo wireframe" width="220"></a> |
| 04C | **Search: photo not valid** | AI error: the face could not be read. Take another photo or search manually. | <a href="Tareas/wireframes/04C%20%C2%B7%20Buscar%20%C2%B7%20Foto%20no%20v%C3%A1lida.png"><img src="Tareas/wireframes/04C%20%C2%B7%20Buscar%20%C2%B7%20Foto%20no%20v%C3%A1lida.png" alt="Search: photo not valid wireframe" width="220"></a> |
| 05C | **Search by photo: result** | Possible match with confidence level; the shelter stays protected. "Not the person" discards it. | <a href="Tareas/wireframes/05C%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Resultado.png"><img src="Tareas/wireframes/05C%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Resultado.png" alt="Search by photo: result wireframe" width="220"></a> |
| 05D | **Search by photo: no match** | No match is not "not here": search manually or try another photo. | <a href="Tareas/wireframes/05D%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Sin%20coincidencia.png"><img src="Tareas/wireframes/05D%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Sin%20coincidencia.png" alt="Search by photo: no match wireframe" width="220"></a> |
| 05 | **Search result** | "Possible match" with a confidence level; shelter, contact, health and minors stay protected until both parties consent. | <a href="Tareas/wireframes/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png"><img src="Tareas/wireframes/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png" alt="Search result wireframe" width="220"></a> |
| 05A | **Start verification** | Accompanied verification: a question only the family knows, then consent from both parties. | <a href="Tareas/wireframes/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png"><img src="Tareas/wireframes/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png" alt="Start verification wireframe" width="220"></a> |
| 06 | **Reunifications: to verify** | Only cases to verify: the searching person answers and the system compares with the registered answer, never shown. | <a href="Tareas/wireframes/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png"><img src="Tareas/wireframes/06%20%C2%B7%20Reencuentros%20%C2%B7%20Por%20verificar.png" alt="Reunifications: to verify wireframe" width="220"></a> |
| 06B | **Reunifications: in contact** | Case with an agreed meeting point and the "Mark as reunited" action. | <a href="Tareas/wireframes/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png"><img src="Tareas/wireframes/06B%20%C2%B7%20Reencuentros%20%C2%B7%20En%20contacto.png" alt="Reunifications: in contact wireframe" width="220"></a> |
| 06C | **Reunifications: reunited** | Reunited cases with a family alias and a date, and updated counters. | <a href="Tareas/wireframes/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png"><img src="Tareas/wireframes/06C%20%C2%B7%20Reencuentros%20%C2%B7%20Reunidos.png" alt="Reunifications: reunited wireframe" width="220"></a> |
| 07 | **Shelters** | Map with labeled markers and list of shelters with occupancy; entry point to register a transfer. | <a href="Tareas/wireframes/07%20%C2%B7%20Albergues.png"><img src="Tareas/wireframes/07%20%C2%B7%20Albergues.png" alt="Shelters wireframe" width="220"></a> |
| 07A | **Register transfer** | Group to transfer (the whole group moves, with an option to change it) and destination shelters; full ones cannot be chosen. | <a href="Tareas/wireframes/07A%20%C2%B7%20Registrar%20traslado.png"><img src="Tareas/wireframes/07A%20%C2%B7%20Registrar%20traslado.png" alt="Register transfer wireframe" width="220"></a> |
| 07B | **Register transfer: destination chosen** | Once a destination is selected, "Confirm transfer of 2 people" is enabled. | <a href="Tareas/wireframes/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png"><img src="Tareas/wireframes/07B%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Destino%20elegido.png" alt="Register transfer: destination chosen wireframe" width="220"></a> |
| 07C | **Transfer registered** | Confirmation with a summary; the destination shelter still has to confirm arrival. | <a href="Tareas/wireframes/07C%20%C2%B7%20Traslado%20registrado.png"><img src="Tareas/wireframes/07C%20%C2%B7%20Traslado%20registrado.png" alt="Transfer registered wireframe" width="220"></a> |
| 00A | **Log in: wrong password** | Access error: clear message and the problem field marked with a thick border and text, without saying which of the two data failed. | <a href="Tareas/wireframes/00A%20%C2%B7%20Iniciar%20sesi%C3%B3n%20%C2%B7%20Contrase%C3%B1a%20incorrecta.png"><img src="Tareas/wireframes/00A%20%C2%B7%20Iniciar%20sesi%C3%B3n%20%C2%B7%20Contrase%C3%B1a%20incorrecta.png" alt="Log in: wrong password wireframe" width="220"></a> |
| 01S | **Home: sync failure** | Warning: 3 records are still saved on the phone; retry now or wait for a signal. | <a href="Tareas/wireframes/01S%20%C2%B7%20Inicio%20%C2%B7%20Falla%20de%20sincronizaci%C3%B3n.png"><img src="Tareas/wireframes/01S%20%C2%B7%20Inicio%20%C2%B7%20Falla%20de%20sincronizaci%C3%B3n.png" alt="Home: sync failure wireframe" width="220"></a> |
| 02C | **Register: identifier not created** | AI error when creating the identifier: the photo was discarded; retry with another photo or continue without an identifier. | <a href="Tareas/wireframes/02C%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20no%20creado.png"><img src="Tareas/wireframes/02C%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20no%20creado.png" alt="Register: identifier not created wireframe" width="220"></a> |
| 07D | **Transfer: choose who moves** | Choose the whole group or another registered group. A minor never moves alone. | <a href="Tareas/wireframes/07D%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Elegir%20persona%20o%20grupo.png"><img src="Tareas/wireframes/07D%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Elegir%20persona%20o%20grupo.png" alt="Transfer: choose who moves wireframe" width="220"></a> |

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
| Hi-Fi → Milestone 2 | **AI face recognition** was added: an optional facial identifier at registration (02A, 02B) and search by photo (04A to 05D). | The professor asked for a bolder solution than a tracking form. Only an identifier is kept, never the photo. |
| Hi-Fi → Milestone 2 | Registration went from two steps to **three** (the identifier is its own optional step). | The first step stays short and the photo gets its own consent. |
| Hi-Fi → Milestone 2 | **Manual search stays available** and both AI error screens (04C, 05D) lead to it. | A photo can fail or find nothing; the form is the safety net. |
| Hi-Fi → Milestone 2 | All frames use the **same size (390 × 1100)**, more spacing and 48 px buttons. | The professor asked for more air and scrolling is accepted. |
| Hi-Fi → Milestone 2 | Fixes from a peer heuristic evaluation: password recovery on log-in, Edit and Remove for members, a full privacy notice (03A), "Clear history", a protected shelter until verification, a field to compare the verification answer, tabs that only show their own cases, family alias and date on reunited cases, labeled map markers and a clear "whole group" transfer. | See [section 9.6](#96-heuristic-and-accessibility-evaluation). |
| Wireframe → Hi-Fi | Black and white gave way to a **blue palette** with green and amber for states, and the **Atkinson Hyperlegible Next** typeface. | Clear states under pressure and a typeface designed for legibility. |

### 7.2. High Definition Interfaces

The Hi-Fi screens were designed in Figma and exported as images (all 390 × 1100). They are grouped by flow, matching the [scope](#4-scope). The interface is in Spanish, the language of its users. Select an image to open it at full size.

🔗 [Hi-Fi in Figma](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538)

#### Navigation flow

The diagram shows 29 screens and how they connect. Dashed lines and amber cards are errors or alternative states; gray cards are the offline variants. After the Wizard of Oz pilot we added three screens that are not drawn in the diagram yet: **05E** (Verification failed, reached from 05A after a wrong answer) and the **consent accepted** states of 04A and 02A (clicking the checkbox in the prototype enables the photo buttons). The Figma file now has 32 screens.

<a href="Tareas/hito-2/flujo-de-navegacion.png"><img src="Tareas/hito-2/flujo-de-navegacion.png" alt="Navigation flow of the 29 screens" width="900"></a>

#### Main flow: Register

| # | Screen | Preview |
|---|---|---|
| 00 | **Log in** | <a href="Tareas/hi-fi/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png"><img src="Tareas/hi-fi/00%20%C2%B7%20Iniciar%20sesi%C3%B3n.png" alt="Log in Hi-Fi" width="200"></a> |
| 01 | **Home (online)** | <a href="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png"><img src="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28en%20l%C3%ADnea%29.png" alt="Home (online) Hi-Fi" width="200"></a> |
| 01 | **Home (offline)** | <a href="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/01%20%C2%B7%20Inicio%20%28sin%20conexi%C3%B3n%29.png" alt="Home (offline) Hi-Fi" width="200"></a> |
| 02 | **Basic data (step 1 of 3)** | <a href="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png"><img src="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos.png" alt="Basic data (step 1 of 3) Hi-Fi" width="200"></a> |
| 02 | **Basic data (offline)** | <a href="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/02%20%C2%B7%20Registrar%20%C2%B7%20Datos%20b%C3%A1sicos%20%28sin%20conexi%C3%B3n%29.png" alt="Basic data (offline) Hi-Fi" width="200"></a> |
| 02A | **Facial identifier, optional (step 2 of 3)** | <a href="Tareas/hi-fi/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29.png"><img src="Tareas/hi-fi/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29.png" alt="Facial identifier, optional (step 2 of 3) Hi-Fi" width="200"></a> |
| 02A | **Facial identifier, consent accepted** | <a href="Tareas/hi-fi/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29%20%C2%B7%20consentimiento%20aceptado.png"><img src="Tareas/hi-fi/02A%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20facial%20%28opcional%29%20%C2%B7%20consentimiento%20aceptado.png" alt="Facial identifier, consent accepted Hi-Fi" width="200"></a> |
| 02B | **Identifier created** | <a href="Tareas/hi-fi/02B%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20creado.png"><img src="Tareas/hi-fi/02B%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20creado.png" alt="Identifier created Hi-Fi" width="200"></a> |
| 03 | **Privacy and consent (step 3 of 3)** | <a href="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png"><img src="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad.png" alt="Privacy and consent (step 3 of 3) Hi-Fi" width="200"></a> |
| 03 | **Privacy and consent (offline)** | <a href="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png"><img src="Tareas/hi-fi/03%20%C2%B7%20Registrar%20%C2%B7%20Privacidad%20%28sin%20conexi%C3%B3n%29.png" alt="Privacy and consent (offline) Hi-Fi" width="200"></a> |
| 03A | **Privacy notice** | <a href="Tareas/hi-fi/03A%20%C2%B7%20Registrar%20%C2%B7%20Aviso%20de%20privacidad.png"><img src="Tareas/hi-fi/03A%20%C2%B7%20Registrar%20%C2%B7%20Aviso%20de%20privacidad.png" alt="Privacy notice Hi-Fi" width="200"></a> |

#### Secondary flow: Search person

| # | Screen | Preview |
|---|---|---|
| 04 | **Search person** | <a href="Tareas/hi-fi/04%20%C2%B7%20Buscar%20persona.png"><img src="Tareas/hi-fi/04%20%C2%B7%20Buscar%20persona.png" alt="Search person Hi-Fi" width="200"></a> |
| 04A | **Search by photo** | <a href="Tareas/hi-fi/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto.png"><img src="Tareas/hi-fi/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto.png" alt="Search by photo Hi-Fi" width="200"></a> |
| 04A | **Search by photo, consent accepted** | <a href="Tareas/hi-fi/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto%20%C2%B7%20consentimiento%20aceptado.png"><img src="Tareas/hi-fi/04A%20%C2%B7%20Buscar%20%C2%B7%20Por%20foto%20%C2%B7%20consentimiento%20aceptado.png" alt="Search by photo, consent accepted Hi-Fi" width="200"></a> |
| 04B | **Analyzing photo** | <a href="Tareas/hi-fi/04B%20%C2%B7%20Buscar%20%C2%B7%20Analizando%20foto.png"><img src="Tareas/hi-fi/04B%20%C2%B7%20Buscar%20%C2%B7%20Analizando%20foto.png" alt="Analyzing photo Hi-Fi" width="200"></a> |
| 04C | **Photo not valid** | <a href="Tareas/hi-fi/04C%20%C2%B7%20Buscar%20%C2%B7%20Foto%20no%20v%C3%A1lida.png"><img src="Tareas/hi-fi/04C%20%C2%B7%20Buscar%20%C2%B7%20Foto%20no%20v%C3%A1lida.png" alt="Photo not valid Hi-Fi" width="200"></a> |
| 05C | **Photo result** | <a href="Tareas/hi-fi/05C%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Resultado.png"><img src="Tareas/hi-fi/05C%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Resultado.png" alt="Photo result Hi-Fi" width="200"></a> |
| 05D | **No match by photo** | <a href="Tareas/hi-fi/05D%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Sin%20coincidencia.png"><img src="Tareas/hi-fi/05D%20%C2%B7%20Buscar%20por%20foto%20%C2%B7%20Sin%20coincidencia.png" alt="No match by photo Hi-Fi" width="200"></a> |
| 05 | **Search result** | <a href="Tareas/hi-fi/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png"><img src="Tareas/hi-fi/05%20%C2%B7%20Buscar%20%C2%B7%20Resultado.png" alt="Search result Hi-Fi" width="200"></a> |
| 05A | **Start verification** | <a href="Tareas/hi-fi/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png"><img src="Tareas/hi-fi/05A%20%C2%B7%20Buscar%20%C2%B7%20Iniciar%20verificaci%C3%B3n.png" alt="Start verification Hi-Fi" width="200"></a> |
| 05E | **Verification failed** | <a href="Tareas/hi-fi/05E%20%C2%B7%20Verificaci%C3%B3n%20%C2%B7%20Fallida.png"><img src="Tareas/hi-fi/05E%20%C2%B7%20Verificaci%C3%B3n%20%C2%B7%20Fallida.png" alt="Verification failed Hi-Fi" width="200"></a> |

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
| 00A | **Log in: wrong password** | <a href="Tareas/hi-fi/00A%20%C2%B7%20Iniciar%20sesi%C3%B3n%20%C2%B7%20Contrase%C3%B1a%20incorrecta.png"><img src="Tareas/hi-fi/00A%20%C2%B7%20Iniciar%20sesi%C3%B3n%20%C2%B7%20Contrase%C3%B1a%20incorrecta.png" alt="Log in: wrong password Hi-Fi" width="200"></a> |
| 01S | **Home: sync failure** | <a href="Tareas/hi-fi/01S%20%C2%B7%20Inicio%20%C2%B7%20Falla%20de%20sincronizaci%C3%B3n.png"><img src="Tareas/hi-fi/01S%20%C2%B7%20Inicio%20%C2%B7%20Falla%20de%20sincronizaci%C3%B3n.png" alt="Home: sync failure Hi-Fi" width="200"></a> |
| 02C | **Register: identifier not created** | <a href="Tareas/hi-fi/02C%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20no%20creado.png"><img src="Tareas/hi-fi/02C%20%C2%B7%20Registrar%20%C2%B7%20Identificador%20no%20creado.png" alt="Register: identifier not created Hi-Fi" width="200"></a> |
| 07D | **Transfer: choose who moves** | <a href="Tareas/hi-fi/07D%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Elegir%20persona%20o%20grupo.png"><img src="Tareas/hi-fi/07D%20%C2%B7%20Registrar%20traslado%20%C2%B7%20Elegir%20persona%20o%20grupo.png" alt="Transfer: choose who moves Hi-Fi" width="200"></a> |

---

## 8. Annex

### 8.1. AI Usage Log

This log records how generative AI was used in the project, what it produced and what the team decided. The team is responsible for every decision and every deliverable.

#### Tools

| Tool | Provider | Use |
|---|---|---|
| Claude (with the Figma connector) | Anthropic | Palette and typography suggestion, wireframes, Hi-Fi edits, AI feature design, evaluation documents.|
| Figma Make | Figma | First version of the Hi-Fi screens, later edited in Figma. |

#### Log

| # | Date | Task | What the AI produced | What the team did and decided | Where it is used |
|---|---|---|---|---|---|
| 1 | Dec 2026 | Choose a color palette and typography for the Hi-Fi | A board in Figma comparing palettes, button usage and fonts, with a suggestion. | The team **selected the light-blue palette** and the **Atkinson Hyperlegible Next** typeface suggested. | Hi-Fi (section 7) |
| 2 | Dec 2026 | Low-Fi design | Nothing: the **Low-Fi sketches were drawn by hand by the team**. | The team designed the three paper sketches and digitized them. | Paper sketches (section 6.1) |
| 3 | Dec 2026 | Digital wireframes | Black-and-white wireframes built in Figma from the paper sketches and the Hi-Fi screens, with a title and a description each. | The team reviewed them, asked for corrections (for example, removing the "notify another shelter" action) and exported the images. | Wireframes (section 6.1) |
| 4 | Dec 2026 | High-definition interfaces | Edits and new screens in Figma on top of the first Hi-Fi: a username and password log-in, online and offline versions of Home and registration, a transfer flow, and fixes to the reunification screens and counters. | The team defined every change, checked the result and exported the final images. | Hi-Fi (section 7) |
| 5 | Dec 2026 | AI feature design (Milestone 2) | A proposal for photo search and an optional facial identifier, based on the professor's idea, with the "We do not store photos" message and screens 02A, 02B, 04A, 04B, 05C. | The team accepted the idea, decided that minors are excluded and that the photo is never stored. | Hi-Fi and wireframes (sections 6 and 7), section 9 |
| 6 | Dec 2026 | Registration order and manual fallback | A proposal to move the facial identifier to its own optional step (step 2 of 3) and to add error screens 04C and 05D that lead to manual search. | The team asked for the review of the order and decided that manual search is always available. | 02A, 04C, 05D |
| 7 | Dec 2026 | Spacing and uniform size | Re-spacing of all frames to 390 × 1100, 48 px buttons and rebuilt wireframes. | The team asked for the change after the professor's review. | All screens |
| 8 | Dec 2026 | Human-AI documents | Drafts of the AI justification, autonomy contract, error matrix, Amershi self-audit, heuristic and accessibility review and the Wizard of Oz kit. | The team reviewed the drafts, defined the error costs and chose the contract proposal. | Section 9 and `Tareas/hito-2/` |
| 9 | Dec 2026 | Review of a peer heuristic evaluation | A critique of the Group 2 report and the design changes taken from it (11 of 12 findings applied, 1 adapted). | The team shared the report and asked to apply only the useful parts. | Hi-Fi, wireframes, section 9.6 |
| 10 | Dec 2026 | Wizard of Oz pilot session | Claude acted as facilitator, wizard and observer: it showed the screens in the order of the kit and wrote the observation notes. | A team member was the participant (P1), answered the tasks and the final questions, and the team decided the changes in the findings table. | Section 9.7 and `Tareas/hito-2/wizard-of-oz.md` |

#### Decisions per artifact (Milestone 2)

At least three human decisions for each artifact. The team confirms who decided each one (last column).

| Artifact | # | AI suggestion | Team decision | Why | Decided by |
|---|---|---|---|---|---|
| Wireframes | 1 | Build them from the Hi-Fi screens. | Accepted. | Both sets stay consistent. | José |
| Wireframes | 2 | Replace "Notify the shelter" with "Go back". | Changed to "Go back". | The action did not fit the flow. | José |
| Wireframes | 3 | Rebuild them after Milestone 2, with the same size as Hi-Fi, a title and a description. | Accepted. | They must show the new AI screens and the spacing. | Maximiliano |
| Hi-Fi screens | 1 | Align the "Reunited" screen with the numbers of "In contact". | Accepted. | The counters were inconsistent. | Maximiliano |
| Hi-Fi screens | 2 | Add a transfer flow between shelters (07A to 07C). | Accepted. | Shelters needed an action, not only a list. | Eduardo |
| Hi-Fi screens | 3 | More space, scrolling accepted, one frame size, 48 px buttons. | Accepted. | The professor asked for more air. | Maximiliano |
| Hi-Fi screens | 4 | Move the facial identifier to its own optional step. | Accepted. | The first step stays short. | Eduardo |
| Hi-Fi screens | 5 | Hide the shelter until verification; compare the verification answer in a field; keep tabs clean. | Accepted, taken from the peer evaluation. | Consistent with "no location before consent". | José |
| Visual style | 1 | Calm blue palette. | Accepted (light-blue palette). | Calm tone under stress. | Maximiliano |
| Visual style | 2 | Atkinson Hyperlegible Next. | Accepted. | Designed for legibility. | Maximiliano |
| Visual style | 3 | Show states with text or icon, not only color. | Accepted. | Accessibility. | José |
| Face recognition | 1 | Recognition by photo with an identifier instead of the image. | Accepted (professor's idea). | More ambitious than a form; respects privacy. | Eduardo |
| Face recognition | 2 | Show "We do not store photos" before capture and on the result. | Accepted. | Trust and transparency. | José |
| Face recognition | 3 | Exclude minors. | Accepted. | Minors are already protected. | Eduardo |
| Face recognition | 4 | A match is only a possible match; a person verifies. | Accepted. | AI can fail. | Eduardo |
| Face recognition | 5 | Keep manual search always available. | Decided by the team. | The form is the safety net. | Eduardo |
| Error design and autonomy | 1 | Matrix with unreadable photo, false negative and false positive. | Accepted. | These failures can hurt most. | José |
| Error design and autonomy | 2 | Never tell a family "the person is not here" after a failed match. | Accepted. | A false negative must not close the search. | José |
| Error design and autonomy | 3 | Autonomy contract: does alone / does and notifies / asks permission / never does. | Accepted. | Based on cost and reversibility. | Eduardo |
| Presentation and script | 1 | English, easy words, 10 to 15 minutes. | Accepted. | Course requirement. | José |
| Presentation and script | 2 | A printable script, one block per slide. | Accepted. | Easier to present. | Maximiliano |
| Presentation and script | 3 | The name "ReunitApp". | Chosen by the team. | Short and clear. | Eduardo, Maximiliano, José |


#### What the team did without AI
- Readme redaction
- The problem definition, the value proposition, the personas, the benchmark and the customer journey map.
- The decision to leave out features, such as updating the family record and notifying another shelter, and the definition of the main and secondary flows.
- The hand-drawn Low-Fi sketches.
- The final review of every deliverable before it was committed.
- The choice to keep manual search always available, the error costs, and which peer-evaluation findings to apply.

#### Verification

The AI output was compared with the Figma file and with the repository before use. The text of the interface is in Spanish, and the documentation is in English, as the course requires. The reasons in section 7.1 were drafted by the AI from the project constraints, and the team reviews them.

---

## 9. Human-AI Layer (Milestone 2)

> *The product from Milestone 1 now has one AI feature: face recognition to find people faster. This section defends it: why AI, what can go wrong, who controls it and how it will be evaluated.*

### 9.1. Changes from feedback

| Feedback | What we changed |
|---|---|
| **Professor:** take more risk, not only a tracking form; explore person recognition by image, storing an identifier instead of the photo. | Added **search by photo** and an **optional facial identifier at registration**. The photo is processed on the phone and discarded; only a numeric identifier is kept. Manual search stays available. |
| **Professor:** complete the AI Usage Log with at least three decisions per artifact. | See [section 8.1](#81-ai-usage-log), "Decisions per artifact". |
| **Professor:** give the screens more air and make the Figma link public. | All frames are 390 × 1100 with more spacing and 48 px buttons; scrolling is accepted. Link: [Figma file, page "Avances"](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (set to public view). |
| **Peer review (Group 2, heuristic evaluation, Workshop 5):** 12 usability problems. | 11 applied and 1 adapted. The biggest changes: the system compares the verification answer (P07), the shelter stays hidden until verification (P06), a readable privacy notice (P04), edit and remove for group members (P03) and a screen to choose who is transferred (P11). See [section 9.6](#96-heuristic-and-accessibility-evaluation). |

Sources of feedback so far: the professor's Milestone 1 review (first three rows) and the Group 2 peer evaluation (Workshop 5, fourth row). Every row says what changed and where.

### 9.2. The AI feature

**Face recognition to find people ("Search by photo") and an optional facial identifier at registration.**

1. At **registration** (step 2 of 3, optional), the volunteer can create a facial identifier for an adult, with consent. The photo becomes a numeric code on the phone and is discarded.
2. At **search**, the volunteer takes a photo. The app creates a temporary identifier, compares it with the registered ones and returns a **possible match** with a confidence level ("High · 91%").
3. A match **never releases the shelter, contact or health data**. It only opens the accompanied verification, with consent from both parties.
4. If the photo fails or nothing matches, the volunteer goes to **manual search** or completes the form.

**Why AI, and why here.** Searching by form depends on typed data: names are misspelled, people do not carry documents, and children or older adults cannot always say their name. A photo needs no typed data, so the AI makes the search **more autonomous and faster** than filling a form. It improves the search stage of the journey, the slowest and most stressful one for families. It acts on the **"Searching for Family" stage** of the [Customer Journey Map](#34-customer-journey-map) (actions 4 to 6: asking if the family is here, flipping through notebooks and wall lists, weighing a trip to the next municipality), where the emotions are *desperate, frustrated, uncertain*. It answers three [personas](#32-ux-personas):

| Persona | Pain point it answers | What the AI feature changes |
|---|---|---|
| **Mauricio Tapia**, evacuated father | He cannot find his wife and son in paper records and wall lists, and does not know if he should go to the next municipality. | A photo search can tell the volunteer "possible match" in seconds, even if the name is misspelled or unknown. |
| **Camila Soto**, shelter volunteer | The line is huge and finding someone in paper records is slow; public lists expose private data. | The volunteer takes one photo instead of typing and reading lists, and sees only a possible match, never a list of names. |
| **Elena Castro**, concerned mother | Fear that sensitive family data is compromised. | The photo is discarded, only a numeric identifier is kept, and no location is released before verification. |

**Privacy by design.** The message "We do not store photos" appears on every photo screen; a consent checkbox comes before the camera; the identifier cannot rebuild a face and can be deleted; minors are excluded; a person verifies every match.

### 9.3. Autonomy contract

Classified by **cost of the error** and **reversibility**.

| Level | Action | Why |
|---|---|---|
| **Does it alone** | Check photo quality; create the identifier on the phone; compute the match and its confidence; discard the photo right after use. | No effect outside the phone. Reversible. Low cost if wrong. |
| **Does it and notifies** | Says "Photo discarded, only the identifier was kept"; shows the result as a *possible* match with its confidence. | The user must know what happened, and the action cannot hurt anyone. |
| **Asks permission** | Take the photo (consent checkbox); create an identifier at registration; start the verification; share any data. | It touches a person's face or starts contact. A person must decide. |
| **Never does** | Store the photo; release the shelter, contact, health or minors' data from a match; confirm an identity or mark "reunited" without a human; use photos of minors; say "the person is not here". | The error is costly and cannot be undone. |

### 9.4. Error and uncertainty design

| # | Error (type) | Cost to the user | Designed response | Screen |
|---|---|---|---|---|
| E1 | **Unreadable photo** (the system cannot process it) | Low: lost time and frustration. | Says why, gives tips, confirms nothing was stored. Buttons: take another photo or search manually. | 04C |
| E2 | **False negative** (the person is registered but not matched) | **High**: delays the reunion; a family may think the person is not there. | Never says "not here". Buttons: search manually (name and approximate age) or try another photo. The form is the safety net. | 05D, 04 |
| E3 | **False positive** (match with the wrong person) | **High**: privacy risk and false hope. | Only a "possible match" with a confidence level; the shelter stays protected; human verification with a security question and consent; "Not the person" button. | 05C, 05A, 06 |
| E4 | **Identifier not created at registration** | Low. | The volunteer can skip and register without it, and add it later. The error state is designed: it keeps the registration and offers retry or continue. | 02C |

High-cost errors (E2, E3) never end in a dead end or a final statement: they always keep a human step or the manual form.

### 9.5. Human-AI guidelines self-audit (Amershi et al.)

Self-assessment of the AI feature and the screens it affects. The team checked each rating against the Hi-Fi screens (02A, 02B, 04, 04A, 04B, 05C, 05D, 05A) and lowered guideline 2 to Partial, because a confidence number alone does not say how well the system works.

| # | Guideline | Rating | Evidence |
|---|---|---|---|
| 1 | Make clear what the system can do | Meets | 04A and 02A explain that a photo is used to find a person and what is kept. |
| 2 | Make clear how well it can do it | Partial | 05C shows "High · 91%" and calls it a "possible match", but it does not say how often the system fails or what 91% means. |
| 3 | Time services based on context | Meets | The photo is offered only in search and registration, started by the volunteer. |
| 4 | Show contextually relevant information | Meets | The result shows only the status; the shelter and sensitive data are protected. |
| 5 | Match relevant social norms | Partial | Simple language and no photos of minors; not tested with real volunteers. |
| 6 | Mitigate social biases | Partial | Minors excluded and human verification; bias of face recognition not tested yet. |
| 7 | Support efficient invocation | Meets | "Search by photo" button in 04; manual search always visible. |
| 8 | Support efficient dismissal | Meets | "Cancel" (04B), "Skip for now" (02A), "Not the person" (05C). |
| 9 | Support efficient correction | Meets | "Take another photo", "Search manually", "Delete identifier". |
| 10 | Scope services when in doubt | Meets | In doubt it only shows "possible match" and releases no data. |
| 11 | Make clear why the system did what it did | Partial | Shows confidence and the identifier, not why they matched. |
| 12 | Remember recent interactions | Partial | Recent searches in 04 (and can be cleared); photo searches are not listed, on purpose. |
| 13 | Learn from user behavior | Not applicable | The model does not learn from volunteers, to protect privacy. |
| 14 | Update and adapt cautiously | Not applicable | The prototype has no model updates. |
| 15 | Encourage granular feedback | Partial | "Not the person" is a signal; no detailed feedback. |
| 16 | Convey the consequences of user actions | Meets | 04A and 02B say what happens to the photo and the identifier. |
| 17 | Provide global controls | Partial | The identifier can be deleted per person; no shelter-wide switch. |
| 18 | Notify users about changes | Not applicable | No versions in the prototype. |

**Summary:** 8 meets, 7 partial, 3 not applicable. To improve: a short note that the match can be wrong and what the percentage means (2), bias testing (6), explain the match (11), feedback options (15), global switch (17).

### 9.6. Heuristic and accessibility evaluation

Full report: [`Tareas/hito-2/heuristic-and-accessibility-evaluation.md`](Tareas/hito-2/heuristic-and-accessibility-evaluation.md). It includes our own review (Nielsen and WCAG 2.2 AA, with contrast calculated from the design colors), the peer evaluation from Group 2 and what we changed because of it.

Main results: all text pairs pass AA contrast (at least 5.5 : 1); the input field border did not pass the non-text contrast (1.5 : 1), so we darkened it to about 4.6 : 1 in all fields. Error states were also designed for login (00A), sync failure (01S) and identifier failure (02C), and a screen to choose who is transferred (07D).

### 9.7. AI behavior evaluation plan (Wizard of Oz)

Full kit: [`Tareas/hito-2/wizard-of-oz.md`](Tareas/hito-2/wizard-of-oz.md) (script, wizard guide, observation sheet and criteria).

The Figma prototype looks real; a team member (the "wizard") decides in secret which result screen appears, and the participants learn at the end that the AI was simulated. Five to eight people play a shelter volunteer and do tasks: find a person by photo, find a person with the form (control), an unreadable photo, a false negative, a false positive, and a safe registration. We measure time (photo vs. form), task success, whether people understand that the photo is discarded, whether they trust a 91% match at the right level, and whether they recover with manual search. Results of the pilot session (Tuesday 22 December 2026, 3 participant, José as observer Maximiliano as Facilitator and Diego as a wizard). P1, a team member who already knew the design, finished 7 of 7 tasks without help, rated ease of use 4/5 and trust in the result 4/5, said the photo is not stored, and in the three failure tasks reached a human or manual step. The session showed six findings, mainly: the consent checkbox comes pre-checked (it must start unchecked), there is no screen for a failed verification, the match is called "high match" instead of "possible match", and after a failed check the volunteer still confirmed that a match exists. They are [`listed in section 11 of the kit`]. With one participant who knows the product, these results find problems; they do not prove the criteria. The next step is to repeat the sessions with other people and a stopwatch.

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
    │   └── 00 … 07C PNG screens (32 files)
    ├── hito-2/
    │   ├── flujo-de-navegacion.png
    │   ├── heuristic-and-accessibility-evaluation.md
    │   └── wizard-of-oz.md
    ├── low-fi-sketches/
    │   ├── lofi albergues.pdf
    │   ├── lofi-1-busqueda-de-persona.png
    │   ├── lofi-2-registro-llegada-familia.png
    │   └── lofi-3-actualizar-ficha-familiar.png
    └── wireframes/
        ├── 00 … 07C PNG screens (29 files)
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
| `Tareas/hi-fi/` | `00`–`07C` PNG screens | The 32 high-definition interfaces exported from Figma, 390 × 1100 ([section 7.2](#72-high-definition-interfaces)). |
| `Tareas/hito-2/` | `heuristic-and-accessibility-evaluation.md`, `wizard-of-oz.md` | Milestone 2: heuristic and accessibility evaluation, and the Wizard of Oz kit ([section 9](#9-human-ai-layer-milestone-2)). |
| `Tareas/low-fi-sketches/` | `lofi albergues.pdf`, three PNG previews | Digitized paper sketches of the first Low-Fi step ([section 6.1](#61-low-fi-wireframes)): person search, family arrival registration and update of the family record. |
| `Tareas/wireframes/` | `00`–`07C` PNG screens, `figma.md` | Twenty-five black-and-white wireframes exported from Figma ([section 6.1](#61-low-fi-wireframes)) and the links to the Figma files. |

> New activities should be added as a new subfolder inside `Tareas/`, and this section updated to match.




