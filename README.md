# Reach

## Project Description
Reach is an AI-powered social accountability application designed to help users create, manage, and complete personal goals. The app allows users to track daily progress, generate weekly recaps, and receive AI-driven guidance to improve goal clarity and consistency.

Users can interact with the system through both traditional input and voice-based input, which is processed using speech-to-text services. Reach also integrates AI services to generate goal suggestions and refinements, making goals more actionable. Additionally, the platform supports social accountability by allowing users to share progress with peers.

## Architecture Diagrams

### Diagram 1: System Context Diagram – Reach

[HW51DTC497.pdf](https://github.com/user-attachments/files/26216923/HW51DTC497.pdf)

This diagram represents the Context level of the Reach system. It shows Reach as a single software system and highlights its interactions with users and external services such as the LLM service, speech-to-text service, data store, and accountability peers. The purpose of this diagram is to provide a high-level overview of what the system does and how it communicates with other entities without showing internal implementation details.

### Diagram 2: Container Diagram – Reach

[HW52DTCH497.pdf](https://github.com/user-attachments/files/26216928/HW52DTCH497.pdf)

This diagram represents the Container level of the Reach system. It breaks the system into its main components, including the mobile frontend, backend server, voice handler, LLM API, and databases. The diagram shows how these parts interact to handle user input, process data, and support AI-powered features within the application.

## Mapping to Simon Brown’s C4 Model

The architecture diagrams created for Reach align with Simon Brown’s C4 model.

- Diagram 1 corresponds to the Context level, as it shows the system as a whole along with users and external dependencies.
- Diagram 2 corresponds to the Container level, as it breaks the system into its major internal components such as the frontend, backend, APIs, and data storage systems.

If expanded further, the system could also include a Component diagram, which would describe internal modules within the backend (e.g., goal management, recap generation, and voice processing).

## Architecture Explanation

The architecture of Reach is designed to separate concerns across different parts of the system. The mobile frontend handles user interaction, while the backend server processes requests and coordinates communication with external services such as the LLM API and speech-to-text service.

The voice handler manages audio input and interacts with transcription services, enabling voice-based interaction. The system uses both a relational database for structured data (such as goals and progress) and a vector database to support AI-driven features like semantic search and recommendations.

This modular design improves scalability, maintainability, and clarity, making it easier for developers to understand and extend the system.
