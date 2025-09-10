# Casta-Beans: Java Beans and Designer Support

`casta-beans` is a module for the Castafiore platform that provides support for using Java Beans as data models and for integrating them with the `casta-studio` designer.

## Key Features

*   **Bean Introspection**: The module provides a `BeanInfoService` for introspecting Java Beans and discovering their properties.
*   **Designer Integration**: `casta-beans` allows the `casta-studio` designer to use Java Beans as data sources for UI components.
*   **Data Environment**: The module includes a data environment for managing data sets and data sources based on Java Beans.
*   **UI Components**: `casta-beans` provides UI components for displaying and editing Java Bean properties.

## Key Packages

*   **`org.castafiore.beans.info`**: The `BeanInfoService` and related classes for bean introspection.
*   **`org.castafiore.beans.ui`**: UI components for displaying bean information, such as `EXBeanInfo`.
*   **`org.castafiore.designable`**: Support for "Designable" components that can be used in the `casta-studio` designer.
*   **`org.castafiore.designer.dataenvironment`**: The data environment for managing bean-based data sources.
