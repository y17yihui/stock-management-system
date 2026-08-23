# Stock Management System

A desktop-based **Stock Management System** developed using **JavaFX**. The system allows users to manage products and perform basic inventory operations such as viewing products, adding stock, deducting stock, and discontinuing products.

The application provides a simple graphical user interface with multiple scenes designed to guide the user through the stock management process.

## Features

### 🔐 User Login

The system starts with a login page where users can enter their credentials to verify access before using the stock management functions.

### 📦 Add Product

Users can add new products to the system by entering the required product information.

The system supports different types of products, including:

* Refrigerators
* Televisions
* Washing Machines
* Air Conditioners

### 📋 View Product

Users can view the products that have been added to the stock management system.

### ➕ Add Stock

Users can increase the quantity of an existing product when new stock is received.

### ➖ Deduct Stock

Users can reduce the quantity of an existing product when stock is issued or sold.

### 🚫 Discontinue Product

Users can discontinue a product when it is no longer available or should no longer be managed as an active product.

### 🚪 Exit

The system provides an exit screen after the user finishes their session. The exit page displays information about the logged-in operator and confirms that the session has been closed.

---

## System Workflow

The system follows a four-scene user journey:

```text
                    ┌───────────────┐
                    │  Login Page   │
                    └───────┬───────┘
                            │
                            ▼
                  ┌───────────────────┐
                  │  Add Product Page │
                  └─────────┬─────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │  Menu Page   │
                    └──────┬───────┘
                           │
          ┌────────────────┼─────────────────┐
          │                │                 │
          ▼                ▼                 ▼
   View Product        Add Stock       Deduct Stock
          │                │                 │
          └────────────────┼─────────────────┘
                           │
                           ▼
                  Discontinue Product
                           │
                           ▼
                    ┌──────────────┐
                    │  Exit Page   │
                    └──────────────┘
```

---

## Main Scenes

### Scene 1 — User Login Page

The login page is the entry point of the application.

It provides:

* User authentication
* Login validation
* User clearance before accessing the stock management functions

The interface uses a split-pane design with a visual section and a login form.

### Scene 2 — Add Product Page

The Add Product page allows users to create product records.

Users can select the product type and enter the relevant product details.

Supported product categories include:

```text
Refrigerator
Television
Washing Machine
Air Conditioner
```

### Scene 3 — Menu Page

The Menu page acts as the main inventory management dashboard.

It provides five main operations:

1. View Product
2. Add Stock
3. Deduct Stock
4. Discontinue Product
5. Exit

### Scene 4 — Exit Page

The Exit page confirms the end of the user's session.

It displays information about the logged-in operator, including the operator's name and ID.

---

## Technologies Used

| Technology                  | Purpose                                 |
| --------------------------- | --------------------------------------- |
| Java                        | Main programming language               |
| JavaFX                      | Graphical User Interface                |
| FXML                        | User interface layout, where applicable |
| CSS                         | Interface styling, where applicable     |
| Object-Oriented Programming | Program structure and data management   |

The project is implemented as a JavaFX desktop application.

---

## Project Structure

```text
stock-management-system/
│
├── src/
│   └── [Java source files]
│
├── README.md
│
└── ...
```

The current repository contains the main Java source-code directory under `src`.

---

## Requirements

To run this project, you will need:

* Java Development Kit (JDK)
* JavaFX SDK
* An IDE that supports Java development

Recommended development environment:

* **JDK 21 or later**
* **IntelliJ IDEA / Eclipse / NetBeans**
* JavaFX SDK

> The JavaFX version should be compatible with the installed JDK version.

---

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/y17yihui/stock-management-system.git
```

Navigate into the project:

```bash
cd stock-management-system
```

### 2. Open the Project

Open the project using a Java-compatible IDE.

Make sure the JavaFX libraries are correctly configured.

### 3. Configure JavaFX

If JavaFX is not included with your JDK installation, download and configure the JavaFX SDK.

Add the JavaFX libraries to the project and configure the required VM options.

For example:

```text
--module-path "path/to/javafx-sdk/lib" --add-modules javafx.controls,javafx.fxml
```

Replace the path with the location of your JavaFX SDK.

### 4. Run the Application

Run the project's main Java class from your IDE.

The application should start with the **Login Page**.

---

## How to Use

### Step 1 — Login

Enter the required user credentials and log into the system.

### Step 2 — Add a Product

Navigate to the Add Product page.

Select the appropriate product type and enter the product information.

### Step 3 — Manage Stock

After adding products, use the Menu page to perform inventory operations.

Available operations include:

```text
View Product
Add Stock
Deduct Stock
Discontinue Product
Exit
```

### Step 4 — Exit

Select the Exit option when finished.

The system will display the exit screen and information about the logged-in operator.

---

## Stock Management Operations

| Operation           | Description                                    |
| ------------------- | ---------------------------------------------- |
| Add Product         | Creates a new product record                   |
| View Product        | Displays existing product information          |
| Add Stock           | Increases the quantity of a product            |
| Deduct Stock        | Decreases the quantity of a product            |
| Discontinue Product | Removes a product from active stock management |
| Exit                | Ends the current user session                  |

---

## Product Types

The system currently supports the following product types:

| Product Type    | Example                     |
| --------------- | --------------------------- |
| Refrigerator    | Home refrigerator           |
| Television      | Household television        |
| Washing Machine | Household washing machine   |
| Air Conditioner | Residential air conditioner |

---

## Design

The application uses a graphical user interface designed around separate scenes for different stages of the stock management workflow.

The main design focuses on:

* Simple navigation
* Clear inventory operations
* User-friendly product management
* Separation of login, product entry, management, and exit functions

---

## Project Objectives

The main objectives of this project are:

* To develop a functional stock management application.
* To practise Java programming.
* To apply object-oriented programming concepts.
* To develop a graphical user interface using JavaFX.
* To implement basic inventory management operations.
* To provide a simple workflow for managing products and stock.

---

## Possible Future Improvements

The system can be further improved by adding:

* Database integration using MySQL or SQLite
* Multiple user roles and permissions
* Password hashing
* Search and filtering for products
* Low-stock notifications
* Stock transaction history
* Product editing functionality
* Product deletion functionality
* Sales management
* Supplier management
* Report generation
* Exporting stock information to CSV or Excel
* Dashboard with stock statistics
* Improved input validation
* Automatic stock alerts

---

## Limitations

The current version is designed primarily as a stock management application prototype.

Potential limitations include:

* Limited product categories
* Basic user authentication
* No full database-backed inventory system
* Limited reporting functionality
* No online or multi-user access
* Desktop application rather than a web-based system

---

## Learning Outcomes

Through this project, the following programming and software development concepts can be practised:

* Java programming
* JavaFX GUI development
* Object-oriented programming
* Event-driven programming
* User input validation
* Product and stock management
* Application navigation
* Basic software architecture

---

## Author

**Yi Hui**

GitHub: [y17yihui](https://github.com/y17yihui)

---

## Repository

[View the Stock Management System on GitHub](https://github.com/y17yihui/stock-management-system)

