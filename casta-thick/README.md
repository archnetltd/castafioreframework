# Casta-Thick: Swing Thick Client

`casta-thick` is a module for the Castafiore platform that provides a "thick client" or desktop application client for interacting with the Castafiore framework.

## Key Features

*   **Java Swing**: The client is built using Java Swing, the standard toolkit for building desktop applications in Java.
*   **Remote Facade**: It uses a `CastafioreClientFacade` to communicate with the server-side Castafiore application. This is an implementation of the Remote Facade design pattern.
*   **MDI Interface**: The client uses a Multiple Document Interface (MDI), allowing users to work with multiple windows within the main application frame.
*   **Sales Application**: The module includes a sample sales application that demonstrates how to use the thick client to interact with a Castafiore-based backend.

## Key Packages

*   **`org.castafiore.swing`**: The main package for the thick client application.
    *   **`CastafioreClientFacade`**: The remote facade for communicating with the server.
    *   **`CastafioreClientMDIController`**: The main controller for the MDI interface.
*   **`org.castafiore.swing.sales`**: The sample sales application.
