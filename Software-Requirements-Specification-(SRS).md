## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) describes all specifications for the application "Vigad". It includes an overview about this project and its vision, detailed information about the planned features and boundary conditions of the development process.

### 1.2 Scope

The project is going to be realized as an Desktop Application.  
  
Actors of this application can be users.  
  
Planned Subsystems are:

* Capturing Desktop/Screen:
The capturing of a specific part of the screen is the most important part for our project. This is also the first thing you will do with the application. With our user interface it should be easy to setup your capturing. It should be responsive and intuitive to use.
* Data Analysis:
The captured data in its raw form will not be usable. Thats why we will implement a regex subsystem to filter out the garbage of the raw data. The user should then be able to define his/her own regex for an individual usage.

(`tbd`)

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
| [Vigad Azure](https://dev.azure.com/VIGAD/VIGAD) | 18.10.2022 | Vigad Team |
| [Vigad Github](https://github.com/VisualGameData/VIGAD) | 17.11.2022 | Vigad Team |
| [Vigad Zenhub](https://app.zenhub.com/workspaces/vigad-6375ed2fd953eb82a89b3b8c/board) | 17.11.2022 | Vigad Team |

### 1.5 Overview

The following chapter provides an overview of this project with vision and overall Use Case Diagram. The third chapter (Requirements Specification) delivers more details about the specific requirements in terms of functionality, usability, and design parameters. Finally, there is a chapter with supporting information.

## 2. Overall Description

### 2.1 Vision

The vision of Vigad is to build an application, that can read written information on your screen like your game-characters coordinates, health points, or basically anything and convert it to processable data using image(video) to text technologies.

This information can then be used to develop visuals like statistics, ingame-maps and vice versa. We have this application in mind to act as a kind of “framework” providing this live-data for other developers to use. This can not only be used for games, but for any closed application that displays data to you, but does not provide you a way to fetch and use this data in an external program.

For example, did you ever play Minecraft with your friends and everybody of you didn’t know where you are? The only thing you can do is to tell them your coordinates. But wouldn’t be a map more useful? With Vigad it could be possible to build a map website or something similar on top of the streamed information which Vigad provides.

### 2.2 Use Case Diagram

![Use Case Diagram](https://cdn.discordapp.com/attachments/1027506708517490728/1034064228534997072/VIGAD_Use-Case.jpg)

- Blue & Green: Planned till end of the 3. Semester
- Red & Yellow: Planned till end of the 4. Semester

### 2.3 Technology Stack

The technology we use is:

Backend:

- MongoDB (`tbd`)

Frontend:

- Electron.js
- Vue.js
- Vite

IDE:

- Visual Studio Code

Project Management:

- Azure DevOps

Deployment:

- Azure DevOps Pipelines

Testing:

- `tbd`

## 3. Specific Requirements

### 3.1 Functionality

This section will explain the different use cases, you could see in the Use Case Diagram, and their functionality.

Until the end of the 3. Semester we plan to implement:

1. [Screen Capturing Use Case](https://github.com/VisualGameData/VIGAD/wiki/Screen-Capturing )
2. [Regex Definition Use Case](https://github.com/VisualGameData/VIGAD/wiki/Regex-Definition)

`tbd`

<!-- - 3.1.1 -->

Until the end of the 4. Semester, we want to implement:

`tbd`

<!-- - 3.1.5 -->

### 3.2 Usability

#### 3.2.1 No training time needed

#### 3.2.2 Familiar Feeling

### 3.3 Reliability

#### 3.3.1 Availability

#### 3.3.2 Defect Rate

### 3.4 Performance

#### 3.4.1 Capacity

`tbd`

#### 3.4.2 Storage

`tbd`

#### 3.4.3 Desktop application performance / Response time

To provide the best desktop application performance, we aim to keep the response time as low as possible. This will make the user experience much better.

`tbd` more information

### 3.5 Supportability

#### 3.5.1 Coding Standards

We are going to write the code by using all the most common clean code standards. For example, we will name our variables and methods by their functionalities. This will keep the code easy to read by everyone and make further development much easier.

`tbd` add more clear code standards

#### 3.5.2 Testing Strategy

The application will have a high test coverage and all important functionalities and edge cases should be tested. Further mistakes in the implementation will be discovered instantly, and it will be easy to locate the error.

`tbd` how we will do it clearly

### 3.6 Design Constraints

We are trying to provide a modern and easy to handle design for the UI as well as for the architecture of our application. To achieve that, the functionalities will be kept as modular as possible.

Because we are programming a Desktop Application there were many options on how to implement it, but we decided to use Electron.js therefore we chose JavaScript/TypeScript as our programming language.

`tbd`

### 3.7 On-line User Documentation and Help System Requirements

The usage of the desktop application should be as intuitive as possible, so it won't need any further documentation.

`tbd`

### 3.8 Purchased Components

We don't have any purchased components yet. If there will be purchased components in the future, we will list them here.

### 3.9 Interfaces

#### 3.9.1 User Interfaces

The User interfaces that will be implemented are:

`tbd`

#### 3.9.2 Hardware Interfaces

(n/a)

#### 3.9.3 Software Interfaces

The Desktop Application will be runnable on Windows, Linux and macOS.

#### 3.9.4 Communication Interfaces

The server and hardware will communicate using the http protocol.

### 3.10 Licensing Requirements

### 3.11 Legal, Copyright, and Other Notices

The logo is licensed to the [Vigad Team](https://vigad.wordpress.com/) and is only allowed to use for the application. We do not take responsibility for any incorrect data or errors in the application.

### 3.12 Applicable Standards

The development will follow the common clean code standards and naming conventions. Also, we will create a definition of d which will be added here as soon as it's complete.

## 4. Supporting Information

For any further information you can contact the Common Playground Team or check our [Vigad Team](https://vigad.wordpress.com/).

The Team Members are:

- Timo
- Kevin
- Roman
- Florian
