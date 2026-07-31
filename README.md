# 📦OrderInventory

<p align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-green?style=for-the-badge&logo=springboot)
![Maven](https://img.shields.io/badge/Maven-Build-blue?style=for-the-badge&logo=apachemaven)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

</p>

---

# 📖 About

OrderInventory is a Java Spring Boot application designed to manage products, inventory, and customer orders.

The goal of this project is to provide a scalable inventory management system where businesses can manage stock, process orders, and monitor inventory efficiently.

This project is currently under active development.

---

# 🚀 Tech Stack

- Java 21
- Spring Boot 4
- Spring MVC
- Spring Data JPA
- Thymeleaf
- MySQL
- Maven

---

# 📂 Project Structure

```
order-inventory
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.spring.order_inventory
│   │   │       └── OrderInventoryApplication.java
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│
├── pom.xml
├── mvnw
└── README.md
```

---

# ✨ Planned Features

- Product Management
- Inventory Management
- Customer Management
- Order Processing
- Stock Tracking
- Dashboard
- Reports
- Authentication
- Admin Panel
- Search & Filters
- Responsive UI

---

# ⚙️ Requirements

- Java 21+
- Maven 3.9+
- MySQL 8+

---

# 🔧 Installation

Clone the repository

```bash
git clone https://github.com/Maxreigns/cg-order-inventory.git
```

Go to project

```bash
cd cg-order-inventory/order-inventory
```

Build

```bash
mvn clean install
```

Run

```bash
mvn spring-boot:run
```

Application starts at

```
http://localhost:8080
```

---

# 🗄 Database Configuration

Update

```
src/main/resources/application.properties
```

Example

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/order_inventory

spring.datasource.username=root

spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true
```

---

# 📌 Current Status

✅ Spring Boot Project Initialized

✅ Maven Configured

✅ MySQL Dependency Added

✅ Thymeleaf Configured

🚧 CRUD Operations (In Progress)

🚧 Authentication (Planned)

🚧 Dashboard (Planned)

🚧 Inventory Module (Planned)

---

# 📈 Future Roadmap

- Product CRUD
- Order CRUD
- Customer CRUD
- Supplier Management
- Invoice Generation
- Sales Reports
- Inventory Analytics
- Barcode Support
- QR Code Support
- REST APIs
- JWT Authentication
- Docker Deployment

---

# 🤝 Contributing

1. Fork the repository

2. Create a branch

```
git checkout -b feature-name
```

3. Commit changes

```
git commit -m "Added feature"
```

4. Push

```
git push origin feature-name
```

5. Create a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Mayank Yadav**

GitHub: https://github.com/Maxreigns

---

⭐ If you like this project, don't forget to star the repository!
