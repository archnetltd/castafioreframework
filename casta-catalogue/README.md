# Casta-Catalogue: E-commerce Catalogue

`casta-catalogue` is a module for the Castafiore platform that provides product catalogue and e-commerce functionality.

## Key Features

*   **Product Management**: The module defines a `Product` data model, with support for product options (e.g., size, color).
*   **Catalogue Service**: A `CatalogueService` for managing the products in the catalogue.
*   **Product Importer**: A utility for bulk-importing products from external sources.
*   **Point of Sale (POS)**: The module includes a `PointOfSale` class, suggesting that it can be used for both online and in-person sales.
*   **UI Components**: `casta-catalogue` provides a set of UI components for displaying products, product details, and a shopping cart. These components are designed to be used with the `casta-ui` and `casta-studio` frameworks.

## Key Classes

*   **`org.castafiore.catalogue.Product`**: The data model for a product.
*   **`org.castafiore.catalogue.CatalogueService`**: The main service for managing the catalogue.
*   **`org.castafiore.catalogue.ProductImporter`**: For bulk-importing products.
*   **`org.castafiore.shop.ui.EXCart`**: The UI component for the shopping cart.
*   **`org.castafiore.catalogue.ui.EXProductDetail`**: The UI component for displaying the details of a single product.
