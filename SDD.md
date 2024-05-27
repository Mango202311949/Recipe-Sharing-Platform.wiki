# Table of Contents
1. [Introduction](#Introduction)
2. [Purpose](#Purpose)
3. [Scope](#Scope)
4. [Architectural Design](#Architectural-Design)
5. [Design Patterns and Principles] (#Design-Patterns-and-Principles)
6. [Data Design](#Data-Design)
7. [UI Design](#UI-Design)



  

# Introduction

The Software Design Description (SDD) provides a detailed overview of the design and architecture of the Recipe Sharing Platform. This document serves as a blueprint for the development team, outlining the structure, components, and interactions within the system. By detailing the design decisions and rationale behind the development process, the SDD aims to ensure a cohesive and scalable solution that aligns with the requirements outlined in the Software Requirements Specification (SRS).

## Purpose 
The primary purpose of this document is to:
* Define the architecture of the Recipe Sharing Platform, including its components, modules, and data structures.
* Describe the design decisions and methodologies employed in the development of the system.
* Outline the interfaces and interactions between different components of the system.
* Provide guidance for developers, testers, and other stakeholders involved in the development lifecycle.
* Serve as a reference document for future maintenance, updates, and enhancements to the system.

## Scope 
The scope of this document encompasses the design aspects of the Recipe Sharing Platform, including but not limited to:
* System architecture and components.
* Data structures and database design.
* User interface design and interaction flows.
* Security considerations and measures.

# Architectural Design
## Overview
![1 drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/936435cf-de16-4a5f-8789-f95e4fdb1ac3)

## Sequence Diagram
![sequence diagram](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/e161b375-7398-4e28-87ac-2e810d8db6a9)

## Class Diagram
![last class diagram](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/06f3d9e2-df36-4083-9cc9-297fbc05c25d)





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

# Design Patterns and Principles

## Design Patterns

### 1. Model-View-Controller (MVC)
The MVC pattern is used to separate the application's concerns:
- **Model**: Represents the data and business logic. In our platform, this includes the database schemas for `Recipe` and `User`.
- **View**: Represents the user interface. This includes the HTML, CSS, and JavaScript that render the web and mobile interfaces.
- **Controller**: Manages the communication between the Model and the View. It handles user input, processes it using the Model, and updates the View accordingly. `SearchManager` and `DisplayManager` act as controllers.

### 2. Singleton
The Singleton pattern is used to ensure a class has only one instance and provides a global point of access to it. In our platform, this pattern is used for:
- **Database Connection**: Ensuring there is only one instance of the database connection throughout the application to optimize resource usage.

### 3. Factory
The Factory pattern is used to create objects without specifying the exact class of object that will be created. This pattern is useful for:
- **Recipe Creation**: Creating different types of recipe objects (e.g., vegetarian, non-vegetarian) without changing the code that uses them.

### 4. Strategy
The Strategy pattern is used to define a family of algorithms, encapsulate each one, and make them interchangeable. In our platform, this pattern can be used for:
- **Search Algorithms**: Different search strategies can be implemented and used by `SearchManager` without altering its code.

## Principles

### 1. SOLID Principles

#### Single Responsibility Principle (SRP)
Each class in the system has a single responsibility. For instance, the `User` class handles user-related data, the `Recipe` class handles recipe-related data, `SearchManager` manages searching functionality, and `DisplayManager` manages displaying functionality.

#### Open/Closed Principle (OCP)
The system is designed to be open for extension but closed for modification. New features can be added with minimal changes to the existing codebase. For example, adding a new search algorithm involves creating a new strategy class without modifying `SearchManager`.



# Data Design

## ERD 
![ERD](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/bfcc33ef-f7bb-4657-9e74-a966d84806e9)





* Testing strategy and deployment plan.


### **In this diagram:**
* The "Client" represents the user interface, either a web interface or a mobile application, where users interact with the Recipe Sharing Platform.
* The "Frontend Server" acts as an intermediary between the client and the backend server. It handles user requests, authentication, and serves static assets such as HTML, CSS, and JavaScript files.
* The "Backend Server" is responsible for processing business logic, data manipulation, and database interactions. It receives requests from the frontend server, interacts with the database as necessary, and sends back responses to the frontend server.
* The "Database" stores all user data, including recipes, user profiles, and authentication credentials. It handles data storage, retrieval, and manipulation.





# UI Design

## App Map
![app map](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/5c567d14-e4a5-46cd-850f-4ca28b436a0d)


## Wireframe
![wireframe](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/6b77741b-8a57-4867-aa6c-0a7c3968ce9c)


## MockUp
![mokeup1](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/dd02624f-4705-45e1-b5bc-38634d905afa)


## Prototype
![prototype](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/e35ed9e1-ce2a-4870-826e-85a37b1ef483)





# Dependencies

The Recipe Sharing Platform depends on various software and technologies to function properly, including:

- **Web browsers:** Users need compatible web browsers to access the platform's web interface.
- **Operating systems:** The platform should be compatible with major operating systems such as Windows, macOS, iOS, and Android.
- **Internet connection:** Users require a stable internet connection to access the platform and its features.

## External Libraries

The development of the Recipe Sharing Platform utilizes several external libraries and frameworks, including:

- **Flutter:** Used for developing cross-platform mobile interfaces.
- **Node.js and Express.js:** Employed for building the frontend and backend servers.
- **MongoDB:** Chosen as the database management system for storing user data and recipes.
- **Draw.io:** Utilized for creating diagrams such as ERD, conceptual diagrams, and architectural overviews.

## Services

The Recipe Sharing Platform integrates with external services and APIs to enhance its functionality, such as:

- **Firebase Authentication:** Used for user authentication and authorization.
- **Cloudinary:** Employed for image storage and management, particularly for recipe images.





