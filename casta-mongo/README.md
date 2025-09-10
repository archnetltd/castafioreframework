# Casta-Mongo: MongoDB JCR Implementation

`casta-mongo` is a module for the Castafiore platform that provides an implementation of the Java Content Repository (JCR, JSR-170) API using MongoDB as the backend data store.

## Key Features

*   **JCR API**: The module implements the standard JCR API, allowing developers to use a familiar, standard API for content management.
*   **MongoDB Backend**: It uses MongoDB for storing the content repository, which provides a scalable and flexible data store.
*   **Node Types**: The module defines a set of node types for the repository, such as `MongoNode`, `MongoNodeType`, and `MongoProperty`.
*   **Query Support**: `casta-mongo` includes an implementation of the JCR query API, allowing for powerful querying of the content repository.

## Key Packages

*   **`javax.jcr`**: The standard JCR API interfaces.
*   **`org.castafiore.mongo`**: The core implementation of the JCR API over MongoDB.
    *   **`MongoRepository`**, **`MongoSession`**, **`MongoWorkspace`**: The main JCR implementation classes.
    *   **`nodetype`**: The implementation of the JCR node type system.
    *   **`query`**: The implementation of the JCR query API.

## How it Works

The `casta-mongo` module provides a `MongoRepository` that can be used by any application to access a JCR-compliant content repository stored in MongoDB. It acts as a bridge between the standard JCR API and the MongoDB data store, allowing developers to leverage the power of both technologies.
