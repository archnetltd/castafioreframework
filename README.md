# Castafiore Web Framework

Castafiore is a comprehensive, Java-based web application framework and platform for building sophisticated, data-driven web applications. It includes a rich set of modules for e-commerce, content management, social integration, and more. The platform is built on a custom UI framework and a visual designer, enabling rapid application development.

## Key Features

*   **Component-Based UI Framework (`casta-ui`)**: A stateful, server-side UI framework with a component hierarchy, event handling, and a rich set of extensible UI components.
*   **Enterprise Content Management (`casta-ecm`)**: A full-featured content repository with a hierarchical data model, support for structured content (articles, comments), and a WebDAV interface.
*   **Visual Designer (`casta-studio`)**: A drag-and-drop visual designer for building applications, with features for data binding, scripting, and property editing.
*   **Multi-Merchant Shopping Mall (`casta-searchengine`)**: A comprehensive e-commerce platform with support for multiple merchants, a full checkout process, and backend management tools.
*   **Web Operating System (`casta-mysite`)**: A "Web OS" interface with a desktop, shortcuts, and applications, showcasing the power of the framework.
*   **Extensible Module System**: The platform is divided into a set of independent modules that can be used together or separately to build custom applications.

## Module Overview

The Castafiore platform is composed of a number of modules, each providing a specific set of features:

*   **`casta-ui`**: The core UI framework.
*   **`casta-ecm`**: The enterprise content management system.
*   **`casta-studio`**: The visual designer and IDE.
*   **`casta-catalogue`**: Product catalogue and e-commerce components.
*   **`casta-searchengine`**: A full shopping mall application with multi-merchant support.
*   **`casta-finance`**: A general-purpose finance and accounting module.
*   **`casta-community`**: Community features like blogs, forums, and calendars.
*   **`casta-facebook`**: Integration with the Facebook Graph API.
*   **`casta-google`**: Integration with various Google APIs (Docs, Maps, etc.).
*   **`casta-mysite`**: A site builder and showcase application, including a Web OS.
*   **`casta-workflow`**: A workflow engine for managing business processes.
*   ... and many more.

## Getting Started

The project uses a mix of Ant and Maven for its build system. The `pom.xml` files in the `ui`, `resources`, and `framework` directories can be used to build the core parts of the framework with Maven. The other modules use Ant and have `build.xml` files.

To build the core UI framework:

```bash
cd ui/castafioreframework
mvn clean install
```

## Credits

The Castafiore framework was created by Kureem Rossaye and Humyrah Rossaye of ArchNet Ltd.