# 🗃️ Base de Datos y Script SQL

El sistema **La Taberna del Gnomo Errante** utiliza una base de datos relacional **MySQL**, diseñada para reflejar las entidades y relaciones clave del proceso de compra, gestión de usuarios, productos y pedidos.

---

## 🧱 Modelo general

La base de datos sigue una estructura coherente y normalizada, alineada al flujo del sistema. Algunas de las tablas más importantes incluyen:

| Tabla             | Descripción                                  |
|-------------------|----------------------------------------------|
| `users`           | Almacena datos personales, mail y rol        |
| `products`        | Contiene los productos disponibles            |
| `categories`      | Clasifica los productos en grupos temáticos  |
| `cart_items`      | Registra productos agregados al carrito      |
| `invoices`        | Encabezados de pedidos confirmados           |
| `invoice_items`   | Detalle de productos de cada pedido          |
| `roles`  | Define permisos (admin/cliente)          |

---

## 📥 Script de importación

Para facilitar pruebas y demostraciones, el proyecto incluye un archivo llamado:

```
taberna_del_gnomo.sql
```

Este archivo permite importar una base completa con datos de ejemplo ya precargados:

- ✅ Productos con stock, descripción, imagen y precio
- ✅ Categorías predeterminadas
- ✅ Usuarios cliente y admin
- ✅ Pedidos confirmados (facturas)
- ✅ Historiales de compra

---

## ▶️ Pasos para importar

1. Abrí **phpMyAdmin** desde XAMPP o tu gestor de bases de datos.
2. Creá una nueva base de datos con el nombre:

```
taberna_del_gnomo
```

3. Importá el archivo `taberna_del_gnomo.sql` incluido en el repositorio.

> Podés encontrar el archivo en la raíz del proyecto o en una carpeta específica `/database/` si fue organizada así.

---

## 🧪 Datos de prueba incluidos

- **Usuarios:** 11 (incluye 2 admin y 9 clientes de prueba)
- **Productos:** 17, distribuidos en múltiples categorías
- **Pedidos:** 27, con envío, impuestos y totales reales
- **Stock:** valores reales asignados por producto
- **Cuentas:** credenciales predefinidas para testing

---

## 📌 Notas

- Las contraseñas se encuentran hasheadas con **bcrypt**.
- Los datos precargados están preparados para simular una experiencia real de compra.
- El sistema es compatible con futuras migraciones si se desean generar desde CodeIgniter.

