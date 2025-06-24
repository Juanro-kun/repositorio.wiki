# 🛡️ Panel de Administración

El sistema cuenta con un **panel exclusivo para administradores**, desde donde se centraliza la gestión de productos, usuarios, categorías, pedidos e informes del sistema.

Este módulo está protegido mediante control de acceso por rol y solo es accesible por usuarios autenticados con perfil **administrador**.

---

## 📂 Secciones principales del panel

### 1. **Dashboard / Inicio**
- Vista general del sistema con métricas clave:
  - Cantidad de productos activos
  - Total de usuarios registrados
  - Cantidad de pedidos confirmados
- Acceso rápido a secciones clave mediante tarjetas o íconos
- Alertas visuales por:
  - Productos con stock bajo
  - Nuevos pedidos recibidos

---

### 2. **Gestión de productos**
- Listado completo de productos
- Alta de nuevos productos con imagen, descripción, stock y precio
- Edición de productos existentes (mediante formulario o modal)
- Eliminación de productos con confirmación
- Filtros por categoría

---

### 3. **Gestión de categorías**
- Creación y edición de categorías
- Visualización de cantidad de productos asociados a cada categoría
- Eliminación controlada de categorías (si no tienen productos)

---

### 4. **Gestión de usuarios**
- Listado de usuarios registrados
- Visualización de rol (cliente o administrador)
- Acciones rápidas:
  - Editar nombre, apellido, mail
  - Bloquear cuentas o cambiar rol
- Indicadores visuales con badges de colores según rol

---

### 5. **Gestión de pedidos**
- Listado completo de facturas generadas
- Acceso al detalle de cada pedido:
  - Productos comprados
  - Subtotal, envío, impuestos y total
  - Usuario asociado y fecha de compra

---

### 6. **Sección de informes**
- Visualización de notificaciones y eventos importantes:
  - Pedidos realizados
  - Productos mas vendidos
  - Ventas por categoria
  - Mejores Clientes
- Organización cronológica para trazabilidad

---

## 🔒 Acceso seguro

- El panel solo es accesible para usuarios con rol “admin”
- Las rutas internas están protegidas mediante filtros y sesiones
- Las acciones sensibles (editar/eliminar) solicitan confirmación

---

Este panel fue diseñado para brindar control total sobre la operación de la tienda y facilitar su administración de forma clara, ágil y segura.

