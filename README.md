
# 🍰 BakeCommerce – Bakery E-Commerce Website

**BakeCommerce** is a full-stack bakery e-commerce web application developed using **Spring Boot, PostgreSQL, HTML, CSS, Bootstrap, and JavaScript**.

The application allows users to browse bakery products based on categories, while administrators can manage products using CRUD operations.

## 📌 Project Overview

BakeCommerce provides an online platform where users can explore different bakery products in an organized and user-friendly interface.

Products are categorized into:

* 🍕 Pizza
* 🍔 Burgers
* 🥐 Puffs
* 🍫 Chocolates
* 🍦 Ice Creams
* 🎂 Cakes

Administrators can manage the product catalog by adding, updating, modifying, and deleting products.

## ✨ Features

### 👤 User Features

* Browse bakery products
* View products by category
* Explore different bakery items
* User-friendly and responsive interface
* Category-based product organization

### 👨‍💼 Admin Features

* Add new products
* Update product details
* Modify existing products
* Delete products
* Manage products according to categories

## 🛠️ Technologies Used

### Frontend

* HTML
* CSS
* Bootstrap
* JavaScript

### Backend

* Java
* Spring Boot

### Database

* PostgreSQL

### Tools

* Maven
* Git
* GitHub
* VS Code

## 🏗️ Application Architecture

```text
User / Admin
     ↓
Frontend
HTML + CSS + Bootstrap + JavaScript
     ↓
Spring Boot Backend
     ↓
Business Logic
     ↓
PostgreSQL Database
```

## 🗄️ Database

The application uses **PostgreSQL** for storing and managing product-related data.

Product information can include:

* Product ID
* Product Name
* Category
* Price
* Description
* Product Image

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Alladi390/ecommerceproject.git
```

### 2. Open the Project

Open the project using **VS Code, Eclipse, or IntelliJ IDEA**.

### 3. Configure PostgreSQL

Create a PostgreSQL database and configure the database connection in:

```text
src/main/resources/application.properties
```

> Do not commit your actual database password or other sensitive credentials to GitHub.

### 4. Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

Or run the main Spring Boot application class from your IDE.

## 📂 Project Structure

```text
ecommerceproject
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.project.ecommerceproject
│   │   │       ├── controller
│   │   │       ├── service
│   │   │       ├── repository
│   │   │       └── entity
│   │   │
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│
├── pom.xml
├── .gitignore
├── mvnw
├── mvnw.cmd
└── README.md
```

## 🔮 Future Enhancements

* User registration and login
* Shopping cart functionality
* Order management
* Product search and filtering
* Online payment integration
* Order tracking
* Admin dashboard

## 👩‍💻 Developer

**Alladi Akshitha**

---

⭐ If you find this project useful, feel free to explore the repository.
