# 👥 Usuarios y Roles

El sistema **La Taberna del Gnomo Errante** implementa un esquema básico de roles para distinguir entre usuarios clientes y administradores. Esta separación garantiza el acceso controlado a funcionalidades según el perfil del usuario autenticado.

---

## 🧑‍💼 Usuario Cliente

Los usuarios que se registran a través del sitio público se clasifican como **clientes**.

### Funcionalidades disponibles:
- Registro e inicio de sesión
- Navegación por el catálogo de productos
- Agregado de productos al carrito
- Proceso de compra guiado (checkout)
- Consulta de pedidos realizados desde su perfil
- Edición de datos personales (nombre, apellido, mail, contraseña)

---

## 🛡️ Usuario Administrador

El administrador tiene acceso total al panel de gestión del sistema.

### Funcionalidades adicionales:
- Acceso al panel de administración
- Gestión de productos (alta, edición, eliminación)
- Gestión de categorías
- Gestión de usuarios registrados
- Visualización completa de pedidos
- Visualización de alertas e informes del sistema

---

## 🔐 Control de Acceso

El sistema implementa restricciones mediante:

- **Sesiones activas:** se verifica si el usuario inició sesión correctamente.
- **Roles diferenciados:** se utiliza un campo `role` en la tabla de usuarios (por ejemplo: `cliente` / `admin`).
- **Filtros de seguridad:** rutas como `/admin` están protegidas y solo accesibles por usuarios con rol administrador.

---

## 🧪 Cuentas preconfiguradas para pruebas

Para facilitar la validación del sistema, se incluyen cuentas ya cargadas en la base de datos:

### 👑 Administrador
- **Correo:** `admin@gmail.com`
- **Contraseña:** `admin`

### 🙋 Cliente de prueba
- **Correo:** `cliente@cliente.com`
- **Contraseña:** `cliente123`

> Las contraseñas están almacenadas de forma segura utilizando el algoritmo **bcrypt**.

---

Este sistema de roles garantiza una experiencia adecuada a cada tipo de usuario, asegurando al mismo tiempo la seguridad y organización interna del sitio.

