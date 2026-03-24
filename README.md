# Reach

## Project Description
Reach is an AI powered social accountability application designed to help users create, manage, and complete personal goals. The app allows users to track daily progress, generate weekly recaps, and receive AI driven guidance to improve goal clarity and consistency.

Users can interact with the system through both traditional input and voice based input, which is processed using speech to text services. Reach also integrates AI services to generate goal suggestions and refinements, making goals more actionable. Additionally, the platform supports social accountability by allowing users to share progress with peers.

This project was chosen because it is an ongoing mobile app MDE project that involves integrating both front and backend architecture towards creating a fully functional app that demonstrates concepts learned through CS related coursework.

## Architecture Diagrams

### Diagram 1: System Context Diagram

[HW51DTC497.pdf](https://github.com/user-attachments/files/26216923/HW51DTC497.pdf)

This diagram represents the context level of Reach. It shows Reach as a single software system and highlights its interactions with users and external services such as the LLM service, speech to text service, data store, and accountability peers. The purpose of this diagram is to provide a high level overview of what the system does and how it communicates with other entities without showing internal implementation details.

### Diagram 2: Container Diagram

[HW52DTCH497.pdf](https://github.com/user-attachments/files/26216928/HW52DTCH497.pdf)

This diagram represents the container level of Reach. It breaks the system into its main components, including the mobile frontend, backend server, voice handler, LLM API, and databases. The diagram shows how these parts interact to handle user input, process data, and support AI-powered features within the application.

## Mapping to Simon Brown’s C4 Model

The diagrams for Reach relate to Simon Brown’s C4 model by showing different levels of abstraction of the same system.

- Diagram 1 is the context level because it shows the system as a whole and how it connects to users and external services.
- Diagram 2 is the container level because it breaks the system into its main parts like the frontend, backend, APIs, and databases.

Together, these diagrams show both the high-level view and a more detailed internal view of the system. If extended further, a component diagram could be created to show more smaller in depth components in the backend portion.

## Architecture Explanation

The Reach system is designed by splitting different responsibilities across parts of the system. The mobile frontend is what the user interacts with, while the backend handles requests and connects everything together.

The backend communicates with external services like the LLM API for AI features and the speech to text service for voice input. There is also a voice handler that processes audio before sending it for transcription.

The system stores data in a database for things like goals and progress, and also uses a vector database to support AI features like finding similar content. Overall, this setup makes the system easier to understand and update since each part has a clear role.

