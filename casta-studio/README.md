# Casta-Studio: The Castafiore Visual Designer

`casta-studio` is a web-based visual designer and Integrated Development Environment (IDE) for building applications on the Castafiore platform. It enables Rapid Application Development (RAD) by providing a drag-and-drop interface for creating and configuring applications.

## Key Features

*   **Visual Page Designer**: A drag-and-drop interface for designing web pages and applications by assembling components from a palette.
*   **Design-Time Components**: The studio uses "Designable" versions of the standard UI components, which have extra capabilities for being manipulated in a visual environment.
*   **Property Editor**: A comprehensive property editor for configuring the attributes, styles, and events of each component.
*   **Data Environment**: A powerful feature that allows developers to define data sources (e.g., from a database, a file, or another application) and bind them to UI components.
*   **Scripting**: An integrated script editor for writing Groovy scripts for custom logic and event handling.
*   **Wizards**: The studio includes wizards for creating new pages, portals, and entire websites, which simplifies the development process.
*   **Portal Management**: Built-in support for creating and managing portals, which are a common type of web application.
*   **Serialization**: The designer can save the complete state of an application (the component tree, its configuration, and associated scripts) into a file-based format, which is then rendered by the Castafiore framework at runtime.

## Key Packages

*   **`org.castafiore.designer`**: The main package for the designer application.
    *   **`designable`**: Contains the `...DesignableFactory` classes that create the design-time instances of the UI components.
    *   **`config`**: The UI for the property sheets and configuration panels.
    *   **`dataenvironment`**: The data binding and data source management framework.
    *   **`marshalling`**: For serializing and deserializing the application design.
    *   **`script`**: The integrated script editor.
    *   **`wizard`**, **`newpage`**, **`newportal`**: The wizards for creating new applications.

## Developer Workflow

The typical workflow for a developer using Casta-Studio is:

1.  Create a new page or portal using one of the wizards.
2.  Drag and drop components from a palette onto the design surface.
3.  Select a component and use the property editor to configure its appearance and behavior.
4.  Use the data environment to define data sources and bind them to the UI components.
5.  Write Groovy scripts to implement custom business logic and event handling.
6.  Save the application, which serializes the design into a file.
7.  The Castafiore framework can then render this saved application at runtime.
