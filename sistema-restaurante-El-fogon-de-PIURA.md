# El Fogón de Piura — Sistema Web de Restaurante (v3.1)

<p align="center">
  <img src="docs/logo-el-fogon.jpg" alt="Logo El Fogón de Piura" width="260"/>
</p>

Sistema web para restaurante: carta digital, pedidos en línea, mesas, caja, cocina (KDS), cupones, comprobantes PDF, reservas y reportes.

---

## 🚀 Inicio rápido

**Windows:** `iniciar.bat`  
**PowerShell:** `.\mvnw.cmd spring-boot:run`  
**Docker:** `docker compose up --build`

App: **http://localhost:8080** (o 8091 si el 8080 está ocupado)

---

## 👤 Usuarios de prueba

| Rol | Correo | Contraseña |
|-----|--------|------------|
| Administrador | admin@elfogon.pe | admin123 |
| Cajero | caja@elfogon.pe | caja123 |
| Mozo | mozo@elfogon.pe | mozo123 |
| Cocinero | cocina@elfogon.pe | cocina123 |

---

## 🛠️ Tecnologías

Spring Boot 3, Spring Security, Thymeleaf, Bootstrap 5, JPA, Flyway, MySQL/MariaDB, iText 7.

---

## 📋 Requisitos

- JDK 17+
- MySQL 8.x o MariaDB 10.x
- Maven (`mvnw` incluido)

---

Desarrollado para el curso *Marcos de Desarrollo Web (UTP)* — El Fogón de Piura.