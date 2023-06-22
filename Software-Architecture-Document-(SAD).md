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
    - [MVVM](#mvvm)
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

This document provides an overview of our software architecture. With several architectural views, it depicts different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made for the system.

### 1.2 Scope

This document describes the architecture of the Vigad project.

### 1.3 Definitions, Acronyms, and Abbreviations

| Abbrevation | Description                            |
| ----------- | -------------------------------------- |
| API         | Application programming interface      |
| MVC         | Model view controller                  |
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
| [UC1 Screen Capturing](https://github.com/VisualGameData/VIGAD/wiki/Screen-Capturing)             | 2022-11-30 | Vigad Team     |
| [UC2 Regex Definition](https://github.com/VisualGameData/VIGAD/wiki/Regex-Definition)             | 2022-11-30 | Vigad Team     |
| [UC3 Capture Area Definition](https://github.com/VisualGameData/VIGAD/wiki/Capture-Area-Definition)             | 2022-12-12 | Vigad Team     |
| [UC4 Data Processing](https://github.com/VisualGameData/VIGAD/wiki/Data-Processing)             | 2023-04-21 | Vigad Team     |
| [UC5 Create Session](https://github.com/VisualGameData/VIGAD/wiki/Session-Management)             | 2023-04-21 | Vigad Team     |
| [UC6 Session Fetch](https://github.com/VisualGameData/VIGAD/wiki/Session-Fetch)             | 2023-04-21 | Vigad Team     |
| [SRS](https://github.com/VisualGameData/VIGAD/wiki/Software-Requirements-Specification-(SRS))                        | 2022-11-30 | Vigad Team     |

### 1.5 Overview

This document contains the architectural representation, goals, and constraints as well
as the logical, deployment, implementation, and data views of our application.

## 2. Architectural Representation

The general architectural structure for Vigad can be split into a frontend and backend. The frontend implements the user interface and the interaction with the backend functionalities. The backend for instance will provide all desktop sources which are available, and these can be used in the frontend to show the user a preview. Additionally, the backend contains the complex functionality of handling the regex capturing and computational problems. The following UML diagram gives a simple architectural overview over everything.

Architectural UML Diagram:

![Architectural UML Diagram](https://media.discordapp.net/attachments/1027506708517490728/1047819737574412328/architecual-uml-diagram.png?width=633&height=700)

The front end internally follows the MVVM pattern, which can be depicted as following.

This pattern connects the View and the Model via two-way data bindings. Actual DOM manipulations and output formatting are abstracted away into Directives and Filters

This pattern separates the View components again into a functional part (the ViewModel) and a purely representational part (View) while the model remains analogous to the back end.

[[/.attachments/2022-12-01-13-31-25.png|Vue MVVM]]

<https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel>

The backend itself doesn't use a framework like that, we created an appropriate structure which is realized via TypeScript Classes and ES Models via these models we let them work with each other.

## 3. Architectural Goals and Constraints

<!-- your MVC tool -->

### MVVM

As mentioned in chapter two, frontend and backend are using the MVVM pattern. This is the way how a Vue application handles its functionalities.

### Front end

The desktop application is written in TypeScript (superset of JavaScript). The electron library enables us to use web technologies like Vue.js to write a desktop frontend like a website, which enables easy development and gives us access to the MVVM pattern which Vue uses.

- Model: domain specific classes modelled after backend classes
- View: activities
- ViewModel: specific functionalities and network operations

### Back end

The backend is also written with TypeScript, because this contains all the core functionalities for our desktop application it is not a split up into service like Website (Frontend) and Server (Backend). Therefore, we integrated this directly into our frontend code, but we are using an appropriate structure for proper object-oriented programming.

## 4. Use-Case View

For a better overview, you can see a clear overall use case here which shows how everything is setup and works with each other.

![Overall Use Case Diagram](./.attachments/VIGAD_OverallUseCase.svg)

### 4.1 Use-Case Realizations

n/a

## 5. Logical View

### 5.1 Overview

The MVC overview of our application would follow the way that the view is the browser window which electron provides and Vue.js controls the content of the browser window. The Controller contains as already mention Vue.js, Electron and Node.js. Vue controls the View, Node has the access to low level functionalities like the filesystem and electron provides a way to access system specific APIs and functionalities like fetching screen and application sources.

![MVC Overview](https://cdn.discordapp.com/attachments/1027506708517490728/1047866674935775304/image.png)
<img width="1339" alt="image" src="https://github.com/VisualGameData/VIGAD/assets/70775490/aa97966c-362d-4761-9617-835ab77d2b49">

### 5.2 Architecturally Significant Design Packages

<!-- Class diagram with clearly marked sections of MVC -->

Currently, we do not have a proper diagram which showcases both system class diagrams together because we could find a way to generate a class diagram out of the Vue components.

tbd

## 6. Process View

n/a

## 7. Deployment View

Currently, there is no need for any deployments. The desktop application works as a standalone application which can be installed and isn't dependent on any other services. The only external service VIGAD interacts with is the VIGAD-API which is used for sharing the captured data. 

## 8. Implementation View

Class Diagram:

![Vigad Class Diagram](https://github.com/VisualGameData/VIGAD/blob/main/docs/proc-uml.svg)

### 8.1 Overview

n/a

### 8.2 Layers

n/a

## 9. Data View

n/a

## 10. Size and Performance

The size of our released application can be easily accessed on our [Release Page](https://github.com/VisualGameData/VIGAD/releases) on GitHub. It's important to note that the application sizes may vary as updates are made. As for performance, it is difficult to provide a definitive assessment since it depends on the user's machine and its specifications.

## 11. Quality/Metrics

To ensure high code quality and overall product excellence, we have implemented two key measurements. Firstly, we utilize GitHub Actions, which generates a test coverage report for each commit made on a pull request, ensuring that everything functions as intended. Secondly, we employ Codacy, a powerful metrics tool integrated directly with our repository. Codacy enables us to analyze the entire codebase without requiring any additional installations. It provides us with a comprehensive overview of the app's quality across all branches at all times. We can define metric issues directly within our project management system, allowing us to address and fine-tune them as needed.

After setting up Codacy

<img width="1343" alt="Bildschirmfoto 2023-05-31 um 10 12 35" src="https://github.com/VisualGameData/VIGAD/assets/62931919/0ea52ed1-4b84-440c-a4fd-21f6deaa9536">

Fixing linting and code style problems our result looked like this

<img width="1845" alt="image" src="https://github.com/VisualGameData/VIGAD/assets/70775490/9f4752e0-9a89-4138-863c-1a30270515cf">

To further enhance the user experience, we have implemented an additional GitHub Actions pipeline that automatically runs upon merging with the main branch. This pipeline is responsible for building the actual application for Windows, macOS, and Linux platforms. The built application is then saved as artifacts, allowing for easy access and distribution. This streamlined process ensures that the latest version of the application is readily available for users across multiple operating systems.