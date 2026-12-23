# El Fogón de Piura — Sistema Web de Restaurante

Sistema de gestión para restaurantes con carta digital y pedidos en línea, control de mesas, POS con caja y cupones, pantalla de cocina (KDS), comprobantes PDF, reservas y reportes.

**Tecnologías:** Spring Boot 3.3 · Spring Security 6 · Thymeleaf · Bootstrap 5 · JPA/Hibernate · Flyway · MySQL · iText 7 (PDF)


## 📸 Screenshots

![Pantalla 1]()
![Pantalla 2]()
![Pantalla 3]()
---

## Requisitos

- JDK 17 o superior (probado con Java 21)
- MySQL 8.x o MariaDB 10.x (XAMPP sirve para desarrollo)
- Maven (incluido mediante wrapper)

## Cómo ejecutar

**Windows (recomendado):** doble clic en `iniciar.bat`. El script levanta MySQL si es necesario, detecta el JDK instalado y elige el puerto libre (8080 o 8091).

**Manual:**

```powershell
.\mvnw.cmd spring-boot:run
```

Luego abrir **http://localhost:8080** (o el puerto que indique la consola).

> En el primer arranque, Flyway crea la base de datos `el_fogon_piura` y carga datos de ejemplo.

## Módulos

| Módulo | Descripción |
|---|---|
| Carta digital | Pedidos en línea para delivery o recojo en tienda |
| Mesas y zonas | Mapa de mesas con su pedido activo |
| Cocina (KDS) | Comandas en tiempo real: recibido → preparación → listo |
| Caja | Apertura de turno, cobros, arqueo y cierre |
| Pedidos y comprobantes | Cobro con propina y vuelto; boleta/factura en PDF correlativa |
| Cupones | Descuentos fijos o porcentuales con vigentes y topes |
| Reservas | Con validación de capacidad por zona |
| Reportes | Ventas por día, modalidad y método de pago; exportación CSV |
| Administración | Platos, categorías, usuarios con roles y datos del negocio |

## Usuarios de demostración

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@elfogon.pe` | `admin123` |
| Cajero | `caja@elfogon.pe` | `caja123` |
| Mozo | `mozo@elfogon.pe` | `mozo123` |
| Cocinero | `cocina@elfogon.pe` | `cocina123` |

> Cambiar estas contraseñas antes de usarlo en un restaurante real.

## Pruebas

```powershell
.\mvnw.cmd test
```

33 pruebas automáticas (JUnit 5 + MockMvc) con base de datos en memoria: reglas de negocio, operación del restaurante y seguridad (login, roles, CSRF y API).

## Interfaz

Tema *Cálido premium* (tipografías Fraunces + Plus Jakarta Sans, paleta brasa/dorado/crema) con navegación lateral en PC y menú deslizante en celular/tablet.
