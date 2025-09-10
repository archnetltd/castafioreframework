# Casta-UI: The Castafiore UI Framework

`casta-ui` is the core UI framework for the Castafiore platform. It is a stateful, server-side, component-based framework for building rich web applications in Java.

## Key Concepts

*   **Component Tree**: The framework uses a hierarchical component model, similar to desktop UI frameworks like Swing or JavaFX. The base for all components is the `org.castafiore.ui.Container` interface.
*   **Server-Side Logic**: All UI logic is executed on the server in Java. The framework manages the state of the components and sends updates to the client's browser as needed.
*   **Client-Side Rendering**: The framework renders standard HTML, CSS, and JavaScript. It uses a `ClientProxy` mechanism to send JavaScript to the client for dynamic updates and behaviors.
*   **Event System**: User interactions on the client-side (like clicks or form submissions) are sent to the server as events, which are then handled by server-side event listeners.
*   **Layout Management**: The framework includes a layout management system for arranging components within containers.
*   **Extensible Component Library**: `casta-ui` provides a set of core UI components in the `org.castafiore.ui.ex` package, including forms, tables, panels, and more.

## Key Technologies

*   **Java**: The framework is written entirely in Java.
*   **Spring Framework**: Used for dependency injection and application lifecycle management.
*   **Jericho HTML Parser**: For server-side manipulation of HTML templates.
*   **Groovy**: The framework has built-in support for executing Groovy scripts, which can be used for templating and event handling.
*   **jQuery**: Used on the client-side for DOM manipulation and effects.

## How it Works

1.  An application is defined as a tree of `Container` components.
2.  The `CastafioreController` (a Spring MVC controller) receives a web request and dispatches it to the appropriate `Application` instance.
3.  The framework renders the component tree into an HTML representation.
4.  During rendering, components can use the `ClientProxy` to send JavaScript code to the client. This is used to initialize jQuery plugins, attach event handlers, and perform other dynamic operations.
5.  When a user interacts with the UI, a client-side JavaScript function sends an event back to the server.
6.  The server-side event is dispatched to the target component, which then executes its logic, potentially modifying the component tree.
7.  The framework re-renders the modified parts of the component tree and sends the updated HTML to the client.
