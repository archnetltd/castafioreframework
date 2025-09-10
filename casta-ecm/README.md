# Casta-ECM: Enterprise Content Management

`casta-ecm` is the Enterprise Content Management (ECM) module for the Castafiore platform. It provides a powerful and flexible content repository for storing and managing structured and unstructured content.

## Key Features

*   **Hierarchical Content Repository**: The ECM is built around a hierarchical content model, similar to a file system or a Java Content Repository (JCR).
*   **Web File System (WFS) API**: The core of the ECM is the `wfs` (Web File System) API, which provides a rich set of services for managing content, including CRUD operations, versioning, locking, and security.
*   **Structured Content Types**: The repository supports a variety of content types, including:
    *   `File` and `Directory`: For standard file system objects.
    *   `BinaryFile`: For storing binary data like images and documents.
    *   `Article`, `Comment`, `Message`: For structured web content.
    *   `Drive`, `Shortcut`, `Link`: For file system abstractions.
*   **Metadata**: The ECM allows for storing arbitrary metadata with any content object.
*   **WebDAV Support**: The module includes a WebDAV (Web-based Distributed Authoring and Versioning) interface, allowing users to interact with the repository as if it were a network drive.
*   **File Explorer Application**: `casta-ecm` includes a full-featured, web-based file explorer for managing the content in the repository.
*   **Persistence**: The module uses Hibernate for persisting the content repository to a relational database.

## Key Packages

*   **`org.castafiore.wfs`**: The core Web File System API.
    *   **`types`**: Defines the content types in the repository.
    *   **`service`**: The main `RepositoryService` for interacting with the repository.
    *   **`security`**: Access control and permission management.
    *   **`search`**: For querying the repository.
*   **`org.castafiore.ecm`**: The main ECM application and UI components.
    *   **`ui`**: The UI components for the file explorer and other ECM features.
    *   **`dav`**: The WebDAV implementation.
*   **`org.castafiore.persistence`**: The Hibernate-based persistence layer.

## How it Works

The `casta-ecm` module provides a `RepositoryService` that applications can use to interact with the content repository. All operations are performed within a `Session`. The repository is composed of `File` objects, which can be of various types (e.g., `Directory`, `Article`). The UI for the ECM is built using the `casta-ui` framework, and the data is persisted to a database via Hibernate.
