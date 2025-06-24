# ⚙️ Funcionalidades del Sistema

El sistema **La Taberna del Gnomo Errante** presenta una experiencia completa de comercio electrónico, tanto para usuarios clientes como para administradores. A continuación se detallan las funcionalidades implementadas.

---

## 👤 Funcionalidades del Usuario Cliente

- **Registro y autenticación**
  - Registro con validación de datos
  - Inicio de sesión con persistencia de sesión
  - Recuperación de errores por credenciales incorrectas

- **Gestión de perfil**
  - Visualización de datos personales
  - Edición de nombre, apellido, mail y contraseña

- **Navegación del catálogo**
  - Listado de productos por categoría
  - Vista de detalles de cada producto
  - Visualización de precio, imagen, descripción y stock disponible

- **Carrito de compras**
  - Agregado y eliminación de productos
  - Modificación de cantidades
  - Cálculo dinámico de subtotal

- **Proceso de compra guiado (checkout)**
  - Paso 1: Confirmación de datos de contacto
  - Paso 2: Selección del método de envío
  - Paso 3: Método de pago (simulado)
  - Paso 4: Revisión final
  - Paso 5: Confirmación del pedido

- **Historial de pedidos**
  - Visualización de compras anteriores
  - Detalle completo de cada factura (productos, envío, impuestos, totales)

---

## 🛡️ Funcionalidades del Usuario Administrador

- **Panel de administración**
  - Acceso mediante sesión con privilegios de administrador
  - Menú de navegación interno para secciones clave

- **Gestión de productos**
  - Alta, edición y eliminación de productos
  - Subida de imágenes
  - Control de stock y precios

- **Gestión de categorías**
  - Creación y edición de categorías
  - Visualización de cantidad de productos por categoría

- **Gestión de usuarios**
  - Listado completo de usuarios registrados
  - Asignación visual de roles (cliente / admin)
  - Bloqueo o edición de cuentas

- **Gestión de pedidos**
  - Visualización de todas las facturas del sistema
  - Detalle de cada pedido: productos, totales, estado

- **Informes y alertas**
  - Notificaciones del sistema (stock bajo, nuevos pedidos)
  - Métricas básicas del panel (productos activos, pedidos totales, usuarios registrados)

---

## 📲 Compatibilidad y experiencia de usuario

- Diseño completamente **responsive** (adaptado a PC, tablets y móviles)
- Uso de **Bootstrap 5** para una estética moderna y uniforme
- Navegación fluida y rápida mediante estructura modular

---

Esta sección representa el núcleo funcional del proyecto, diseñado para simular un ecommerce real desde el frontend hasta el backend administrativo.

