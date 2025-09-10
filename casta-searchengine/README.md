# Casta-SearchEngine: Shopping Mall and Search

`casta-searchengine` is a comprehensive e-commerce module for the Castafiore platform. While its name suggests a focus on search, it contains a full-fledged shopping mall application with multi-merchant support.

## Key Features

*   **Multi-Merchant Shopping Mall**: The module is designed as a marketplace that can host multiple merchants, each with their own products and storefront.
*   **Complete E-commerce Lifecycle**: It provides all the features needed for an online store, including:
    *   Product management
    *   Shopping cart
    *   Checkout process
    *   Order management
    *   Payment processing
    *   Shipping and delivery
*   **Customer Relationship Management (CRM)**: The module includes CRM features like newsletters and subscription management.
*   **Backend Management**: It provides a suite of tools for managing the business side of the shopping mall, including accounting, employee management, reports, and a Point of Sale (POS) system.
*   **Search**: The module includes search functionality, likely for searching products across all merchants in the mall.

## Key Packages

*   **`org.castafiore.shoppingmall`**: The main package for the shopping mall application.
    *   **`merchant`**: For managing merchants and their stores.
    *   **`product`**, **`cart`**, **`checkout`**, **`orders`**, **`payment`**, **`delivery`**: The core e-commerce workflow.
    *   **`crm`**: Customer relationship management features.
    *   **`accounting`**, **`employee`**, **`reports`**, **`pos`**: Backend management tools.
*   **`org.castafiore.searchengine`**: The core search functionality and the main UI for the shopping mall application.
