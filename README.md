## API REST Segura para Gestión de Productos y Usuarios

• Objetivo: Desarrollar una API REST con Spring Boot y H2 que gestione productos, registre y autentique usuarios, proteja operaciones con JWT y utilice variables de entorno para su configuración.

## Contexto
Desarrollo de una API REST con Spring Boot y H2 que permita registrar y autenticar usuarios con JWT, gestionar productos con soft delete, proteger rutas con Spring Security, y configurar la aplicación mediante variables de entorno usando un archivo application.yaml

## Requerimientos
Recursos (modelos)
• Usuario: Con campos: id, nombre, apellido, rut, correo (único), password (encriptada), active.
• Producto: Con campos: id, nombre, descripción, imagen(se omite), stock, precio, active.

Repositorios:
• Repositorio JPA para cada entidad que incluya un método personalizado, por ejemplo:
o findByCorreoAndActiveTrue(String correo) para usuarios.
o findAllByActiveTrue() para productos.

Servicios:
• Lógica de negocio para registrar y autenticar usuarios, generando un JWT en el login.
• CRUD para productos con soft delete (no eliminar físicamente, marcar active = false).

Controladores:
• Endpoints públicos para /api/v1/auth/register y /api/v1/auth/login.
• Endpoints protegidos para /api/v1/productos.

Seguridad:
• Configuración de Spring Security para exponer las rutas de autenticación sin token y proteger el resto.
• Implementar UserDetailsService en una clase (por ejemplo, UsuarioDetailsService) para integrar tus
usuarios con Spring Security.

• Configuración de JWT en una clase de utilidad (por ejemplo, JwtUtil), leyendo la clave secreta desde
variables de entorno (por ejemplo, usando un .env y una clase EnvLoader).

Variables de entorno:
• Configurar un archivo .env (en la raíz del proyecto, junto con pom.xml) que contenga las variables
necesarias. 

**Tecnologias Aplicadas**

- Java 17
- Spring Boot 3 (spring-boot-starter)
- Spring Web (spring-boot-starter-web) — MVC / REST
- Spring Data JPA (spring-boot-starter-data-jpa) con Hibernate
- H2 Database (in-memory) para desarrollo y pruebas
- Spring Validation (spring-boot-starter-validation)
- Spring Security (spring-boot-starter-security)
- JWT (com.nimbusds:nimbus-jose-jwt) para tokens de autenticación
- Logging configurado para Hibernate/SQL (niveles en `application.yaml`)
- Spring Boot Test y Spring Security Test para pruebas (`spring-boot-starter-test`, `spring-security-test`)




