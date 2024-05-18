# Table of Contents
1. [Introduction](#Introduction)
2. [Purpose](#Purpose)
3. [Scope](#Scope)
4. [Data Design](#Data-Design)
5. [UI Design](#UI-Design)
6. [Architectural Design](#Architectural-Design)


  

# Introduction

The Software Design Description (SDD) provides a detailed overview of the design and architecture of the Recipe Sharing Platform. This document serves as a blueprint for the development team, outlining the structure, components, and interactions within the system. By detailing the design decisions and rationale behind the development process, the SDD aims to ensure a cohesive and scalable solution that aligns with the requirements outlined in the Software Requirements Specification (SRS).

# Purpose 
The primary purpose of this document is to:
* Define the architecture of the Recipe Sharing Platform, including its components, modules, and data structures.
* Describe the design decisions and methodologies employed in the development of the system.
* Outline the interfaces and interactions between different components of the system.
* Provide guidance for developers, testers, and other stakeholders involved in the development lifecycle.
* Serve as a reference document for future maintenance, updates, and enhancements to the system.

# Scope 
The scope of this document encompasses the design aspects of the Recipe Sharing Platform, including but not limited to:
* System architecture and components.
* Data structures and database design.
* User interface design and interaction flows.
* Security considerations and measures.

# Data Design

## ERD 
![SDD Mango drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/ac3f70f3-d9ae-4057-b4cf-722c7743c985)


* Testing strategy and deployment plan.


### **In this diagram:**
* The "Client" represents the user interface, either a web interface or a mobile application, where users interact with the Recipe Sharing Platform.
* The "Frontend Server" acts as an intermediary between the client and the backend server. It handles user requests, authentication, and serves static assets such as HTML, CSS, and JavaScript files.
* The "Backend Server" is responsible for processing business logic, data manipulation, and database interactions. It receives requests from the frontend server, interacts with the database as necessary, and sends back responses to the frontend server.
* The "Database" stores all user data, including recipes, user profiles, and authentication credentials. It handles data storage, retrieval, and manipulation.





# UI Design

## App Map


## Wire Frame


## Mock Up


## Prototype

# Architectural Design
## Overview
![1 drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/936435cf-de16-4a5f-8789-f95e4fdb1ac3)
## Components
**1. Client:**
* The client component represents the user interface through which users interact with the system.
* It includes web and mobile interfaces developed using Flutter for cross-platform compatibility.
* The client communicates with the frontend server to request and display data.

**2. Frontend Server:**
* The frontend server acts as an intermediary between the client and the backend server.
* It handles user requests, authentication, and serves static assets such as HTML, CSS, and JavaScript files.
* Developed using Node.js and Express.js framework for building web applications.

**3. Backend Server:**
* The backend server is responsible for processing business logic, data manipulation, and database interactions.
* It exposes RESTful APIs to handle user authentication, recipe management, and other functionalities.
* Developed using Node.js and Express.js, with MongoDB as the database management system.

**4. Database:**
* The database component stores all user data, including recipes, user profiles, and authentication credentials.
* Utilizes MongoDB, a NoSQL database, for its flexibility and scalability.
* Data is organized into collections and documents to facilitate efficient retrieval and storage.

## Interactions
![2 drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/25a60994-858a-4562-9153-f351dcd1a770)


# Dependencies

## External Libraries


## Services




