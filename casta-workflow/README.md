# Casta-Workflow: Workflow Engine

`casta-workflow` is a module for the Castafiore platform that provides a simple but powerful workflow engine.

## Key Features

*   **State Machine**: The engine is a state machine that allows developers to model and automate business processes.
*   **XML-based Configuration**: Workflows are defined in an XML file, which specifies the states, actions, and actors for the process.
*   **Actors and Actions**: The engine has a concept of `Actors`, which are the users or roles that can perform `Actions` to move the workflow from one `State` to another.
*   **Workflow Manager**: The `WorkflowManager` service is used to start, manage, and query workflow instances.
*   **UI Components**: The module includes a visual workflow designer (`EXWorkflowDesigner`) that can be used in the `casta-studio` to create and edit workflow definitions.

## Key Packages

*   **`org.castafiore.workflow`**: The core workflow engine API, including the `Workflow`, `State`, `Action`, and `Actor` interfaces.
*   **`org.castafiore.workflow.ui`**: The UI components for the workflow designer and for interacting with workflows at runtime.

## How it Works

1.  A workflow is defined in an XML file, which is then loaded by the `WorkflowManager`.
2.  An application can start a new instance of a workflow by calling the `WorkflowManager`.
3.  The engine manages the state of the workflow and determines which actions are available to which actors.
4.  When an actor performs an action, the engine transitions the workflow to a new state.
5.  The `casta-workflow` module provides UI components that can be used to display the current state of a workflow and to allow users to perform actions.
