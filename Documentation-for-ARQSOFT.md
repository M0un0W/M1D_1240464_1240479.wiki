Here will reside all the documentation generated for the design and implementation phase of this project.


***


## Funcionality 1 - Persisting Data in different Data Models

### Quality Attribute Scenario

| Element          | Statement                                                                                                                                                                                                                  |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Stimulus         | A system architect or developer identifies the need to support multiple data storage systems to handle different types of data (e.g., relational, document).                                                               |
| Stimulus Source  | A request to persist data using a new database system (e.g., relational databases like MySQL or H2, document stores like MongoDB) based on the specific data and performance requirements of the system.                    |
| Environment      | The system is running in a production environment where it needs to store a variety of data types. It handles structured transactional data (suited to relational databases) as well as semi-structured or unstructured data (suited to document stores), while ensuring scalability, flexibility, and high availability. |
| Artifact         | The data persistence layer of the system, which is responsible for managing the storage and retrieval of data across different databases (relational, document).                                                            |
| Response         | The system will allow the integration of different database management systems (DBMS) by providing a configurable persistence layer. This layer will enable switching between or adding new data models (e.g., relational, document) and databases (e.g., MySQL, H2, MongoDB) based on configuration. The core application logic will remain unaffected by the change, ensuring separation of concerns between data persistence and business logic. |
| Response Measure | The system must support at least 2 database management systems (e.g., MySQL, H2, MongoDB), allowing different data types to be stored and accessed according to the system's needs. Setting up and configuring a new database type (e.g., moving from a relational to a document store) must be possible through configuration without modifying the application's core code. The setup and configuration process for a new persistence system should take no longer than 1 hour. |


### Technical Memo

**Problem**  
How to support persisting data across different data models (e.g., relational, document) and database management systems (DBMS) (e.g., MySQL, H2, MongoDB) in a flexible and scalable way, minimizing coupling and refactoring the current system to adapt to multiple databases.

**Summary of Solution**  
Adopt the following tactics:

1. **Refactor the Data Models**  
   Refactor the current data models to handle both relational (structured) and document (semi-structured/unstructured) data models.

2. **Use an Intermediary**  
   Implement an intermediary service to abstract interactions between the business logic and different DBMS (relational, document, etc.).

3. **Abstract Common Services**  
   Abstract common data access services to ensure that the core business logic does not need to know the specifics of the underlying DBMS.

4. **Defer Binding**  
   Defer the decision on which database and model to use until runtime, allowing dynamic binding based on configuration or environment.

5. **Profile-based Method vs. Interface-based Method**  
   Consider using the profile method for environment-based switching between different DBMS implementations, or the interface-based method for more runtime flexibility and multi-database support.

**Factors**  
1. **Existing System**  
   The current system is tightly coupled to a single DBMS, making it difficult to switch between databases and data models.

2. **Client Requirements**  
   Different clients or use cases may require different DBMS (e.g., MySQL for structured data, MongoDB for document data, Redis for caching).

3. **Flexibility**  
   The system needs to support the flexibility to switch between relational and document data models depending on client needs.

4. **Scalability**  
   Scalability is key, with the system needing to scale both horizontally and vertically across different DBMS.

**Solution**  

**Refactor Data Models**  
Refactor the existing models to accommodate both relational and document data structures. For instance, relational databases may require normalized models with foreign keys, while document-based systems may use embedded documents or denormalized structures.

- **Why**: This ensures flexibility in how data is persisted across different database types without needing to rewrite the core business logic.

**Use an Intermediary Layer**  
Introduce a data access layer that abstracts away the specifics of each DBMS. This intermediary layer will convert relational entities to document structures (or vice versa) as needed, ensuring that the business logic remains DBMS-agnostic.

- **Why**: Reduces coupling between business logic and database logic, allowing easy integration of new DBMS or switching between them.

**Abstract Common Services**  
Abstract common operations (CRUD) behind a shared interface. The business logic interacts with the same API, regardless of whether the system is interacting with MySQL, MongoDB, or Redis. Each database provides its own implementation of this service.

- **Why**: Abstracting services keeps the business logic independent of DBMS-specific quirks, making it easier to switch databases or extend the system.

**Defer Binding**  
Defer the selection of the DBMS until runtime by using configuration files or environment settings. This allows the system to dynamically bind to the correct DBMS based on the context (e.g., the client, environment, or specific data model requirements).

- **Why**: Defer binding provides flexibility, making the system easily configurable without requiring redeployment when switching databases.

**Motivation**  
The solution aims to adopt a single codebase that can be configured for different clients with varying constraints on the data models and DBMS. By refactoring the models and abstracting services, the system becomes more maintainable and scalable.

The profile method offers simplicity for environment-based switching, while the interface-based method offers runtime flexibility and support for multiple databases simultaneously.

**Alternatives**  

**Profile Method**  
Use Spring Profiles to load different DBMS implementations based on the active profile (e.g., mysql, mongodb). This approach is simpler, environment-driven, and avoids runtime logic. However, it lacks the flexibility to dynamically switch between databases at runtime or use multiple databases concurrently.

**Pending Issues**  
1. **Refactoring Effort**  
   How difficult and time-consuming will it be to refactor the current solution to support multiple data models and DBMS?

2. **Database Migration**  
   How to manage the migration of data from one DBMS to another, especially when moving from relational to document-based stores?

Note: Both of the pending issues are related to issues that will possible be found in the future development of the application. 


***

## Funcionality 2 - Adopting different IAM Providers

### Quality Attribute Scenario

| **Element**         | **Statement**                                                                                                                                                                                                                |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Stimulus**        | The LMS Software relies on a proprietary authentication provider, which may not ensure the latest security standards or updates, potentially exposing the system to vulnerabilities.                                          |
| **Stimulus Source** | Security team or external auditors identify that the authentication mechanism has not been updated to comply with the latest industry security standards.                                                                    |
| **Environment**     | The system is operating in a production environment where it handles sensitive user data and is accessed by multiple clients. The system must comply with industry security regulations, and any security breach could lead to serious legal, financial, and reputational consequences. |
| **Artifact**        | The proprietary authentication module within the LMS software, responsible for managing user authentication and access control.                                                                                              |
| **Response**        | The system will integrate an updated, industry-standard authentication provider, ensuring compliance with the latest security protocols. The proprietary authentication module will remain an option, but the authentication provider should be defined by configuration. |
| **Response Measure**| The system must allow switching between the proprietary authentication provider and the new industry-standard provider via configuration without requiring code changes. The configuration change should take less than 5 minutes to apply.                       |


### Technical Memo

**Problem**  
How to support adopting and integrating multiple Identity and Access Management (IAM) providers (e.g., Google, Facebook) in a flexible and scalable manner, while minimizing coupling and ensuring secure authentication.

**Summary of Solution**  
Adopt the following tactics:

1. **Abstract Common Services**  
   Use a unified service interface that abstracts the authentication logic, allowing the system to interact with different IAM providers (Google, Facebook) in a consistent manner.

2. **Defer Binding**  
   Configure the selection of the IAM provider at runtime through configuration settings, allowing dynamic switching based on user or system preferences.

3. **Use of Intermediary**  
   Implement an intermediary authentication manager that handles IAM-specific tasks like token validation and user data retrieval, keeping the business logic decoupled from the IAM provider’s specifics.

**Factors**  

1. **Support for Multiple IAM Providers**  
   The system needs to support multiple IAM providers (Google, Facebook), each with different authentication methods (e.g., OAuth tokens, user profiles).

2. **Secure Handling**  
   The solution must ensure secure handling of authentication flows and tokens, protecting user data and preventing unauthorized access.

3. **Flexibility to Add/Replace Providers**  
   Flexibility is required to add or replace IAM providers with minimal disruption to the system.

**Solution**  
Adopt the following tactics:

- **Abstract Common Services**  
  Create a unified service interface (e.g., IAMService) that handles authentication operations, including logging in, retrieving user data, and token validation. Each IAM provider (Google, Facebook) will have its own implementation of this interface, but the core business logic will interact with the interface only.

  - **Why**: This ensures that the system remains agnostic to the specifics of each IAM provider, making it easier to swap or add new providers without affecting the core functionality.

- **Defer Binding**  
  The system should defer the selection of the IAM provider until runtime, using configuration files (e.g., application.yml) or environment variables to determine which provider is active. This allows the system to choose the correct IAM provider dynamically based on user preferences or environmental settings.

  - **Why**: Defer binding allows the system to be flexible, supporting different authentication providers without requiring code changes or redeployments.

- **Use of Intermediary**  
  Implement an intermediary component (e.g., an AuthenticationManager) that acts as a middle layer between the core application and the IAM providers. This intermediary handles all provider-specific operations such as token exchange, user profile fetching, and session management.

  - **Why**: This shields the business logic from provider-specific complexities, centralizes the authentication management, and ensures security practices are consistently applied.

**Motivation**  
The solution aims to adopt a single, unified approach to managing different IAM providers (Google, Facebook) while maintaining flexibility to add or switch providers without modifying the core system.

By abstracting the IAM interactions and using an intermediary, the solution ensures the business logic remains clean, secure, and decoupled from provider-specific implementations.

**Alternatives**  

- **Profile-Based Method**  
  Use Spring Profiles to load different IAM providers based on the active profile (e.g., Google in one environment and Facebook in another).

  - **Downside**: While simple, profiles are typically static and tied to environments. This method lacks flexibility for scenarios where multiple IAM providers need to coexist or be selected dynamically at runtime.

- **Using OAuth with All Providers at the Same Time**  
  Implement OAuth 2.0 for all IAM providers (e.g., Google, Facebook) simultaneously. Users can select their preferred login provider from a list, and the system handles each provider’s OAuth flow uniformly.

**Pending Issues**  

1. **Security Management**  
   Ensuring that authentication tokens are managed securely, with proper handling of token expiration, refresh, and invalidation across multiple IAM providers.

2. **User Data Consistency**  
   Managing consistent user profiles across different IAM providers, especially when users may authenticate with different providers at different times.

3. **Future Provider Integration**  
   Ensuring that the system is flexible enough to easily integrate additional IAM providers (e.g., Microsoft, Twitter) without significant refactoring.


***

## Funcionality 3 - GeneraFng Lending and Authors ID in different formats

### Quality Attribute Scenario

| **Element**          | **Statement**                                                                                                                                                                                                                                                    |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Stimulus**         | A developer or system architect needs to implement ID generation for Lending and Authors according to specific format requirements, which vary depending on different standards or use cases.                                                                     |
| **Stimulus Source**  | A request to generate unique Lending and Author IDs in various formats (e.g., 24 characters hexadecimal, sequential) to meet different system or client requirements.                                                                                             |
| **Environment**      | The system operates in a production environment where it handles lending transactions and author registrations for a library or publishing platform. Different stakeholders or systems may require IDs to conform to specific formats depending on business rules, integration needs, or compliance with external standards. |
| **Artifact**         | The ID generation module responsible for creating unique Lending and Author IDs within the system.                                                                                                                                                                |
| **Response**         | The system will generate Lending and Author IDs in multiple formats based on configuration, allowing the formats to vary depending on the specifications provided (e.g., 24 characters hexadecimal, sequential). The system should enable ID format changes through configuration without modifying the application logic, ensuring that the ID generation rules can be updated dynamically to meet new requirements. |
| **Response Measure** | The system must support generating IDs in at least 2 different formats (e.g., 24 characters hexadecimal, sequential). Configuring the ID format for Lending and Author IDs must be done through a configuration file or interface without requiring code changes, and it should take less than 30 minutes to set up a new format. The generated IDs must be unique across all instances, ensuring no duplication of Lending or Author IDs, with an error rate of 0% in ID generation. |


### Technical Memo

**Problem**  
How to generate unique Lending and Authors IDs in multiple formats according to specific requirements, such as 24-character hexadecimal and 20-character alphanumeric hashes, while ensuring flexibility, modifiability, and uniqueness across formats. The system must allow switching between these formats based on configuration or runtime conditions without affecting the core business logic.

**Summary of Solution**  
Adopt the Factory Pattern, utilizing several modifiability tactics, to dynamically create and select the appropriate ID generation strategy based on external configuration. This pattern leverages encapsulation, use of an intermediary, and defer binding to ensure flexibility and scalability. As an alternative, the Strategy Pattern can be considered for more runtime-based switching of behaviors.

**Factors**  

- **Required ID Formats**  
  The system requires two specific ID formats:
  - 24-character hexadecimal format.
  - 20-character alphanumeric hash based on business entity logic.

- **Configurability**  
  The ID generation logic must ensure uniqueness and be configurable based on runtime conditions or configuration files (e.g., application.yml or application.properties).

- **Defer Binding Requirement**  
  The design should enable defer binding to allow selection of the ID format at runtime without requiring changes to the core business logic.

**Solution**  
Adopt the following tactics:

- **Encapsulate**  
  The factory encapsulates the creation of ID generators, preventing the client code from being tightly coupled to specific implementations. The client interacts only with the factory, reducing direct dependencies on the specific ID generation logic.

- **Use an Intermediary**  
  The factory acts as an intermediary between the client (e.g., AuthorService) and the actual ID generator classes. This shields the client from knowing the details of ID generation.
  
  - **Restrict Dependencies**: The client depends only on the factory and the IDGenerator interface, limiting dependencies on specific classes and improving modularity.

- **Defer Binding**  
  The factory defers the decision of which IDGenerator to use until runtime, based on external configuration. This allows the system to dynamically adapt to different environments or business needs without hardcoding logic into the application.

- **Increase Cohesion**  
  Increase semantic coherence by centralizing the ID generation logic in the factory, ensuring that all decisions about ID formats are handled in a single place. This improves the cohesion of the system, as the responsibility of generating IDs is isolated in the factory.

- **Abstract Common Services**  
  The factory abstracts the common task of generating IDs, ensuring that the client code does not need to know the details of how IDs are generated or which specific format is being used. The client simply interacts with the factory to generate the appropriate ID.

**Motivation**  
The solution provides flexibility in generating IDs in different formats (hexadecimal or alphanumeric hash) by encapsulating the creation logic in a factory, leveraging defer binding for runtime flexibility. By decoupling the business logic from ID generation specifics, the system becomes more maintainable and scalable, allowing new ID formats to be added without extensive changes.

**Alternatives**  

- **Strategy Pattern**  
  The Strategy Pattern allows the client to select and switch between ID generation strategies dynamically. While providing more flexibility at runtime, this approach would introduce more complexity into the client code.

- **Manually Switch Between Formats**  
  Using conditionals or switch statements directly in the business logic to select the ID format would increase coupling and make the system harder to maintain or extend.

**Pending Issues**  

1. **Handling Configuration and Runtime Changes**  
   Ensure that configuration changes (e.g., switching ID formats) are reflected without service disruption.

2. **Validation and Uniqueness**  
   Guarantee that generated IDs are unique across formats and business entities.

3. **Supporting Future Formats**  
   The factory should be easily extendable to support new ID formats as they arise.

4. **Performance Considerations**  
   Ensure the factory and the ID generators are performant in high-traffic scenarios.



***

## Funcionality 4 - Recommending Lendings

### Quality Attribute Scenario

| **Element**          | **Statement**                                                                                                                                                                                                                                                       |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Stimulus**         | A librarian, user, or external system requests book or material recommendations for lending based on specific criteria such as genre popularity, user age, or borrowing history.                                                                                     |
| **Stimulus Source**  | A request is made to provide personalized lending recommendations according to criteria such as user preferences, past borrowing history, current trends, or recommendations based on predefined rules.                                                              |
| **Environment**      | The system is operating in a live, production environment where it manages multiple users, lending data, and material availability. Recommendations must dynamically adapt based on user profiles, preferences, and system rules or external factors such as genre popularity and availability.                |
| **Artifact**         | The recommendation engine responsible for generating lending suggestions for users or librarians.                                                                                                                                                                    |
| **Response**         | The system will generate lending recommendations by switching between configurable criteria, such as popular genres, user demographics, and borrowing history. The criteria for generating recommendations must be configurable, enabling the system to dynamically switch between different recommendation strategies without changes to the core application logic. |
| **Response Measure** | The system must support switching between at least 2 different recommendation criteria (e.g., popular books in popular genres, genre or borrowing history based on user demographics) through configuration. Switching between different recommendation criteria must be done via configuration, without requiring code changes, and the setup and configuration process should take less than 1 hour. |


### Technical Memo

**Problem**  
How to support generating lending recommendations based on different configurable criteria, including reader demographics and popular genres, in a flexible and scalable way. The recommendation type must be configurable at system startup via a configuration file.

**Summary of Solution**  
Adopt the following tactics to provide a flexible and scalable recommendation system:

- **Defer Binding**  
  Defer the choice of which recommendation strategy to use until runtime by using configuration settings.

- **Abstract Common Services**  
  Abstract recommendation logic into distinct services to decouple business logic from recommendation specifics.

- **Use an Intermediary**  
  Develop a centralized recommendation engine to manage the selection and execution of different recommendation strategies, reducing direct dependencies between components.

**Factors**  

1. **Adaptable Recommendation Logic**  
   The system needs to be adaptable to different types of recommendation logic, driven by a configuration file.

2. **Reader Characteristics**  
   The recommendation categories are highly dependent on reader characteristics (e.g., age, previous borrowing patterns).

3. **Configurable Age Boundaries**  
   The recommendation logic must be flexible enough to accommodate configurable age boundaries.

4. **Scalability**  
   Scalability is important, as the system may need to handle large numbers of readers and frequent changes in recommendation criteria.

5. **Maintainability**  
   The system must be maintainable with minimal modifications when switching or extending the recommendation models.

**Solution**  

- **Use an Intermediary Layer**  
  Introduce a centralized recommendation engine that acts as an intermediary between the core business logic and the different recommendation strategies. This intermediary dynamically chooses the appropriate recommendation logic based on runtime configuration settings.

  - **Why**: Reduces the coupling between the core business logic and specific recommendation strategies, allowing for easier integration of new strategies or changes to existing ones without extensive code modifications.

- **Abstract Common Services**  
  Abstract the common recommendation functionalities (e.g., age-based or genre-based recommendations) behind a shared interface that can be implemented by each specific recommendation strategy, such as AgeBasedRecommendation or PopularGenreRecommendation.

  - **Why**: Keeps the core business logic independent of specific recommendation details, which simplifies the process of extending or modifying the recommendation system and ensures maintainability and scalability.

- **Defer Binding**  
  Defer the selection of the appropriate recommendation strategy until runtime by using configuration files or environment settings. This allows the system to dynamically choose which strategy to apply depending on the current environment or customer requirements.

  - **Why**: By deferring binding, we provide the system with runtime flexibility to change recommendation strategies without requiring redeployment, allowing rapid adaptation to new or changing client needs.

**Motivation**  
The solution provides flexibility in generating recommendations using different criteria by encapsulating the recommendation logic and leveraging defer binding for runtime flexibility. By decoupling the business logic from recommendation specifics, the system becomes more maintainable and scalable, allowing new recommendation strategies to be added without extensive changes.

**Alternatives**  
- None explicitly detailed.

**Pending Issues**  

1. **Scaling the Recommendation Engine**  
   Investigate if further optimization is needed for high scalability, especially for a large number of readers.

2. **Data Consistency**  
   Ensure that data used for generating recommendations is up-to-date and consistent across all readers.
