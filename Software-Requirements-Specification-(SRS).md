## Table of contents
- [Table of contents](#table-of-contents)
- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [References](#14-references)
    - [Overview](#15-overview)
- [Overall Description](#2-overall-description)
    - [Vision](#21-vision)
    - [Use Case Diagram](#22-use-case-diagram)
	- [Technology Stack](#23-technology-stack)
- [Specific Requirements](#3-specific-requirements)
    - [Functionality](#31-functionality)
    - [Usability](#32-usability)
    - [Reliability](#33-reliability)
    - [Performance](#34-performance)
    - [Supportability](#35-supportability)
    - [Design Constraints](#36-design-constraints)
    - [Online User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)
    - [Purchased Components](#purchased-components)
    - [Interfaces](#39-interfaces)
    - [Licensing Requirements](#310-licensing-requirements)
    - [Legal, Copyright And Other Notices](#311-legal-copyright-and-other-notices)
    - [Applicable Standards](#312-applicable-standards)
- [Supporting Information](#4-supporting-information)

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) describes all specifications for the application "Vigad". It includes an overview about this project and its vision, detailed information about the planned features and boundary conditions of the development process.

### 1.2 Scope

The project is going to be realized as an Desktop Application.  
  
Actors of this application can be users.  
  
Planned Subsystems are:

* Capturing Desktop/Screen:
The capturing of a specific part of the screen is the most important part for our project. This is also the first thing you will do with the application. With our user interface it should be easy to setup your capturing. It should be responsive and intuitive to use.
* Data Processing:
The captured data in its raw form will not be usable. Thats why we will implement a regex subsystem to filter out the garbage of the raw data. The user should then be able to define his/her own regex for an individual usage.
* Session for sharing the data:
The user can host a session to share his captured data with other players. It should also be possible to collect the captured data from all players and summarize, e.g. to create a map from the location of all players.
* Storing the data:
To store the shared data we will create a database.

### 1.3 Definitions, Acronyms and Abbreviations

| Abbreviation | Explanation                            |
| ----------- | -------------------------------------- |
| SRS         | Software Requirements Specification    |
| UC          | Use Case                               |
| n/a         | not applicable                         |
| tbd         | to be determined                       |
| UCD         | overall Use Case Diagram               |
| FAQ         | Frequently asked Questions             |

### 1.4 References

| Title | Date | Publishing organization |
| ---------|:----------:| ----- |
| [Vigad Blog](https://vigad.wordpress.com/) | 18.10.2022 | Vigad Team |
| [Vigad GitHub](https://github.com/VisualGameData/VIGAD) | 17.11.2022 | Vigad Team |
| [Vigad GitHub Board](https://github.com/orgs/VisualGameData/projects/3) | 21.04.2023 | Vigad Team |
| [Vigad Zenhub](https://app.zenhub.com/workspaces/vigad-6375ed2fd953eb82a89b3b8c/board) outdated | 17.11.2022 | Vigad Team |


### 1.5 Overview

The following chapter provides an overview of this project with vision and overall Use Case Diagram. The third chapter (Requirements Specification) delivers more details about the specific requirements in terms of functionality, usability, and design parameters. Finally, there is a chapter with supporting information.

## 2. Overall Description

### 2.1 Vision

The vision of Vigad is to build an application, that can read written information on your screen like your game-characters coordinates, health points, or basically anything and convert it to processable data using image(video) to text technologies.

This information can then be used to develop visuals like statistics, ingame-maps and vice versa. We have this application in mind to act as a kind of “framework” providing this live-data for other developers to use. This can not only be used for games, but for any closed application that displays data to you, but does not provide you a way to fetch and use this data in an external program.

For example, did you ever play Minecraft with your friends and everybody of you didn’t know where you are? The only thing you can do is to tell them your coordinates. But wouldn’t be a map more useful? With Vigad it could be possible to build a map website or something similar on top of the streamed information which Vigad provides.

### 2.2 Use Case Diagram

![Overall Use Case Diagram](./.attachments/VIGAD_OverallUseCase.svg)

- Blue & Green: Planned till end of the 3. Semester
- Red & Yellow: Planned till end of the 4. Semester

### 2.3 Technology Stack

The technology we use is:

Backend:

- Regex definition in Typescript
- RedisDB

Frontend:

- Electron.js
- Vue.js
- Vite

IDE:

- Visual Studio Code

Project Management:

- Azure DevOps (first weeks)
- Zenhub (not anymore after the 3st Semester because of a paywall)
- GitHub Projects (currently)

Deployment:

- Github Actions

Design Iterations:

- Figma

Testing:

- Vitest for Unit and Component Testing

Metrics Reports:

- Codacy

## 3. Specific Requirements

### 3.1 Functionality

This section will explain the different use cases, you could see in the Use Case Diagram, and their functionality.

Until the end of the 3. Semester we plan to implement:

1. [Screen Capturing Use Case](https://github.com/VisualGameData/VIGAD/wiki/Screen-Capturing )
2. [Capture Area Definition Use Case](https://github.com/VisualGameData/VIGAD/wiki/Capture-Area-Definition)
3. [Regex Definition Use Case](https://github.com/VisualGameData/VIGAD/wiki/Regex-Definition)
5. [Data Processing](https://github.com/VisualGameData/VIGAD/wiki/Data-Processing )

<!-- - 3.1.1 -->

Until the end of the 4. Semester, we want to implement:

5. [Create Session](https://github.com/VisualGameData/VIGAD/wiki/Session-Management)
6. [Session Fetch](https://github.com/VisualGameData/VIGAD/wiki/Session-Fetch)

<!-- - 3.1.5 -->

### 3.2 Usability

We want to create an intuitive User Interface with with a good overview on things the user should interact with. The app will also have a FAQ document, but it shouldn't be necessary.

#### 3.2.1 No training time needed

The overall workflow with the application should be very easy and every step from installation to the final usage should not require any previous experience.

#### 3.2.2 Familiar Feeling

The design will not be a completely new approach, so the user will feel like working in a familiar environment. This is part of our self explaining UI.

### 3.3 Reliability

#### 3.3.1 Availability

Once installed the app should run for itself. The planned Service for sharing the data should be available at least 95% of the time. To ensure the downtime for maintaining the server affect as few users as possible we have to figure out at which time we have the least amount of active users.

#### 3.3.2 Defect Rate

Our goal is that we have no loss of any data. Even at maintenance the data should not be lost.

### 3.4 Performance

#### 3.4.1 Capacity

`tbd`

#### 3.4.2 Storage

Database
`tbd`

#### 3.4.3 Desktop application performance / Response time

To provide the best desktop application performance, we aim to keep the response time as low as possible. This will make the user experience much better. The processing of the data through regex should be very quick to ensure the viewed data is always up-to-date.

### 3.5 Supportability

#### 3.5.1 Coding Standards

We are going to write the code by using all the most common clean code standards. For example, we will name our variables and methods by their functionalities. This will keep the code easy to read by everyone and make further development much easier.

#### 3.5.2 Testing Approach

Developing an effective testing approach for our desktop application, which is built using web development tools and programming languages, poses a challenge. However, we have found a promising solution that leverages Vitest for unit testing and component/composable testing. This choice aligns well with our web technology stack and has proven to be highly beneficial.

Furthermore, we have implemented a GitHub Actions pipeline that incorporates the command "npm run test-coverage" to execute comprehensive testing. This pipeline ensures that all tests are run, and if any of them fail, the pull request cannot be merged. This approach guarantees that only high-quality and fully functional code is integrated into the project.

### 3.6 Design Constraints

We are trying to provide a modern and easy to handle design for the UI as well as for the architecture of our application. To achieve that, the functionalities will be kept as modular as possible.

Because we are programming a Desktop Application there were many options on how to implement it, but we decided to use Electron.js therefore we chose JavaScript/TypeScript as our programming language.
For the regex processing we also use typescript.

### 3.7 On-line User Documentation and Help System Requirements

The usage of the desktop application should be as intuitive as possible, so it won't need any further documentation.

### 3.8 Purchased Components

We don't have any purchased components yet. If there will be purchased components in the future, we will list them here.

### 3.9 Interfaces

#### 3.9.1 User Interfaces

[See our design iterations for UI](https://github.com/VisualGameData/VIGAD/wiki/Design-Interations)

The User interfaces that will be implemented are:

Capturing:
A view where the user can start the capturing process.

Source:
The user should select either a screen or an application as his source for the capture area.

Regex:
The user will be able to define capture areas on his selected source and then define regexes to process the data.

Settings:
A Popover which lets you setup and start a session to share data.

#### 3.9.2 Hardware Interfaces

The Desktop Application will be runnable on any common PC or Laptop.

#### 3.9.3 Software Interfaces

The Desktop Application will be runnable on Windows, Linux and macOS.

#### 3.9.4 Communication Interfaces

The server and hardware will communicate using the http protocol.

### 3.10 Licensing Requirements

### 3.11 Legal, Copyright, and Other Notices

The logo is licensed to the [Vigad Team](https://vigad.wordpress.com/) and is only allowed to use for the application. We do not take responsibility for any incorrect data or errors in the application.

### 3.12 Applicable Standards

The development will follow the common clean code standards and naming conventions. Also, we will create a definition of done which will be added here as soon as it's complete.

## 4. Supporting Information

For any further information you can contact the Common Playground Team or check our [Vigad Team](https://vigad.wordpress.com/).

The Team Members are:

- Timo
- Kevin
- Roman
- Florian (sadly deceased)
- Erik (newly onboarded)
