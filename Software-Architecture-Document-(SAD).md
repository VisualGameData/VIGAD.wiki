# Table of Contents

- [Table of Contents](#table-of-contents)
  - [1. Introduction](#1-introduction)
    - [1.1 Purpose](#11-purpose)
    - [1.2 Scope](#12-scope)
    - [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [1.4 References](#14-references)
    - [1.5 Overview](#15-overview)
  - [2. Architectural Representation](#2-architectural-representation)
  - [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
    - [MVC](#mvc)
    - [Front end](#front-end)
    - [Back end](#back-end)
  - [4. Use-Case View](#4-use-case-view)
    - [4.1 Use-Case Realizations](#41-use-case-realizations)
  - [5. Logical View](#5-logical-view)
    - [5.1 Overview](#51-overview)
    - [5.2 Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
  - [6. Process View](#6-process-view)
  - [7. Deployment View](#7-deployment-view)
  - [8. Implementation View](#8-implementation-view)
    - [8.1 Overview](#81-overview)
    - [8.2 Layers](#82-layers)
  - [9. Data View](#9-data-view)
  - [10. Size and Performance](#10-size-and-performance)
  - [11. Quality/Metrics](#11-qualitymetrics)

## 1. Introduction

### 1.1 Purpose

This document provides an overview of our software architecture. With several different architectural views it depicts different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made for the system.

### 1.2 Scope

This document describes the architecture of the Vigad project.

### 1.3 Definitions, Acronyms and Abbreviations

| Abbrevation | Description                            |
| ----------- | -------------------------------------- |
| API         | Application programming interface      |
| MVC         | Model view controller                  |
| REST        | Representational state transfer        |
| SDK         | Software development kit               |
| SRS         | Software requirements specification    |
| UC          | Use case                               |
| VCS         | Version control system                 |
| n/a         | not applicable                         |
| tbd         | to be determined                       |

### 1.4 References

| Title                                                                | Date       | Publishing organization   |
| --------------------------------------------------------------------------|:----------:| ------------------------- |
| [Vigad Blog](https://vigad.wordpress.com/)     | 2022-11-30 | Vigad Team     |
| [Repository on GitHub](https://github.com/VisualGameData/VIGAD)  | 2022-11-30 | Vigad Team     |
| [UC1 Screen Capturing](./All-our-use-activity-case-diagrams/Screen-Capturing.md)             | 2022-11-30 | Vigad Team     |
| [UC2 Regex Definition](./All-our-use-activity-case-diagrams/Regex-Definition.md)             | 2022-11-30 | Vigad Team     |
| [SRS](./Software-Requirements-Specification-(SRS).md)                        | 2022-11-30 | Vigad Team     |

### 1.5 Overview

This document contains the architectural representation, goals and constraints as well
as the logical, deployment, implementation and data views of our application.

## 2. Architectural Representation

<!-- Model view controller ... bla bla -->

![MVC]()

<https://www.techyourchance.com/wp-content/uploads/2015/06/MVC_MVP.png>

The front end internally follows the MVVM pattern which can be depicted as following.
This pattern separates the View components again into a funcional part (the ViewModel) and a purely representational part (View) while the model remains analogous to the back end.
![MVVM](>

Architectural UML Diagram:

![Architectural UML Diagram](https://media.discordapp.net/attachments/1027506708517490728/1047819737574412328/architecual-uml-diagram.png?width=633&height=700)

## 3. Architectural Goals and Constraints

<!-- your MVC tool -->

### MVC

As mentioned in chapter two the frontend uses the MVC pattern. This enables a clean software architecture with separate model view and controller.

### Front end

tbd

### Back end

tbd

## 4. Use-Case View

<!-- embeed your overall usecase diagram -->

![Overall Use Case Diagram](https://cdn.discordapp.com/attachments/1027506708517490728/1034064228534997072/VIGAD_Use-Case.jpg)

### 4.1 Use-Case Realizations

n/a

## 5. Logical View

### 5.1 Overview

<!-- (MVC) high level diagram -->

tbd

### 5.2 Architecturally Significant Design Packages

<!-- Class diagram with clearly marked sections of MVC -->

tbd

## 6. Process View

n/a

## 7. Deployment View

<!-- if you have a server/client architecture, you need to show where the parts are deployed. Even if you don't have anything complex, hand in this diagram - use correct UML -->

n/a

## 8. Implementation View

Class Diagram:

![Vigad Class Diagram](https://github.com/VisualGameData/VIGAD/blob/main/docs/proc-uml.svg)

### 8.1 Overview

n/a

### 8.2 Layers

n/a

## 9. Data View

<!-- Database ER-Diagram:

![Database ER-Diagram]() -->

n/a

## 10. Size and Performance

n/a

## 11. Quality/Metrics

n/a
