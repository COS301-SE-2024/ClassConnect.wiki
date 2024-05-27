# Introduction

## Vision

Our vision is to provide lecturers and academic staff with the tools necessary to create an interactive, collaborative learning environment that inspires curiosity and exploration. Through dynamic 3D visuals and interactive materials, **ClassConnect** aims to cultivate an atmosphere where learning is not just informative but also deeply engaging and enjoyable for all participants.
 
## Objectives

The primary objective of the project is to develop a comprehensive web application that provides a platform that innovative lecturers can easily incorporate into their lessons, enhancing the learning experience for students across various disciplines.

## Business Need

The business need for the application arises from recent advancements in virtual reality (VR), 3D rendering, and streaming technologies, along with the emergence of new VR platforms like Apple Vision and Meta Quest. As a result, there is a growing number of individuals with access to VR headsets. However, there is currently a limited number of applications that fulfill the need for educational content in this space. Therefore, the web application addresses a significant gap in the market by providing a solution that leverages these technological advancements to deliver immersive and interactive educational experiences. 

## Project Scope

The project scope involves developing **ClassConnect**, an immersive educational platform, focusing on the following key aspects:
User enrollment and workspace management functionalities for administrators.
Construction and scheduling of lessons with 3D environment integration for lecturers.
Inclusion of features for 3D environment manipulation and annotation.
Real-time viewing and interaction capabilities for students, along with access to learning materials.

# User Stories

# Functional Requirements

# Service Contracts

# Class diagram

# Architectural requirements

## Quality Requirements

### Scalability

The system must be designed to efficiently stream 3D information to all connected devices, regardless of the number of devices participating in a lesson. This ensures that the system can scale to accommodate an increasing number of users without compromising performance.

### Performance

The system should ensure that 3D models are rendered smoothly on the viewing device, with a focus on maintaining a consistent frame rate to prevent any perceived choppiness. This means that the system should be capable of real-time rendering of 3D models without dropping frames.

## Architectural Patterns

### Microservices

This architectural pattern is an excellent fit for our application due to its inherent capability for independent service development and deployment. Microservices allow each service to scale independently, which significantly enhances the scalability and performance of the application. These attributes align perfectly with our primary quality requirements, making Microservices an ideal choice for our system.

### Event-Driven Architecture

This architecture is particularly beneficial due to its ability to provide real-time updates. An Event-Driven system can handle a high volume of events, which significantly improves the performance and scalability of the application. The real-time updates and high-volume event handling capabilities of this architecture make it an ideal choice for our application.

## Design Patterns

### Observer Pattern

The Observer pattern is an ideal choice for our system due to its ability to handle real-time updates and scalability. It allows us to efficiently stream 3D data to all connected devices in a lesson, ensuring they all have the most up-to-date information. Devices can join or leave the lesson at any time, and the system will scale accordingly. This pattern promotes loose coupling, making the system more modular, flexible, and easier to maintain. By choosing the Observer pattern, we're setting our system up for success as we continue to develop and expand it.

## Constraints

No constraints mentioned.

# Technology Requirements