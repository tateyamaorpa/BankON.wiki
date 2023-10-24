# Architectural Design Pattern 
BankOn has a combination of architectural design patterns to attain maximum functionality, scalability and security. We incorporated the Model-View-Controller(MVC) pattern, Layered Architecture, Security Layers and Scalability and elasticity.

## Model-View-Controller (MVC):
   The MVC pattern is commonly used in the presentation and application layers to separate the concerns of data (Model), user interface (View), and user input handling (Controller). It helps maintain a clean and modular codebase.

## Layered Architecture:
    Online banking systems commonly employ a layered architecture, which separates different components of the system into distinct layers. This includes:
 * Presentation Layer: This layer handles user interfaces, such as web and mobile applications, for customers to interact with the system.
*  Application Layer: This layer contains the business logic and processing components, managing user requests, security, and authentication.
*   Business Layer: Here, core business logic and services, such as account management, transaction processing, and security rules, are implemented.
*  Data Layer: This layer manages data storage and access, often using databases and data storage systems.

## Security Layers: 
 *  Authentication and Authorization: Implementing robust authentication and authorization mechanisms to ensure that only authorized users can access specific parts of the system.
* Encryption: Encrypting data at rest and in transit to protect sensitive information.
* Audit Trail: Keeping a detailed audit trail of user actions and transactions for security and compliance purposes.

       
