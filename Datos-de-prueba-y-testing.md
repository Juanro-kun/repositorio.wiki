# 🧪 Datos de prueba y testing

El sistema **La Taberna del Gnomo Errante** incluye una base de datos precargada con datos de prueba, pensados para facilitar las pruebas funcionales, la revisión de funcionalidades clave y la defensa del proyecto.

---

## 📋 Datos precargados

Al importar el archivo `taberna_del_gnomo.sql`, se cargan automáticamente:

| Entidad        | Cantidad aprox. | Detalles                                |
|----------------|------------------|-----------------------------------------|
| Usuarios       | 11               | Incluye 1 administrador y 10 clientes    |
| Productos      | 17               | Con stock, imagen, categoría y precio   |
| Categorías     | 5–7              | Temáticas: dados, pócimas, miniaturas…  |
| Pedidos        | 27               | Con fecha, impuestos, envío y detalle   |
| Ítems por pedido | Variable        | Asociados mediante tabla `invoice_items` |

---

## 👥 Cuentas listas para probar

### 🛡️ Administrador
- Correo: `admin@gmail.com`
- Contraseña: `admin`

### 🙋 Cliente de prueba
- Correo: `cliente@cliente.com`
- Contraseña: `cliente123`

> ⚠️ Las contraseñas están encriptadas con bcrypt, pero las credenciales funcionan directamente tras importar la base.

---

## 🧾 Ejemplos de prueba sugeridos

### ✔️ Usuario cliente
- Iniciar sesión como cliente
- Agregar productos al carrito
- Completar un pedido pasando por los 3 pasos del checkout
- Visualizar historial de pedidos desde el perfil
- Editar datos personales

### ✔️ Usuario administrador
- Acceder al panel admin
- Crear un nuevo producto con imagen
- Editar stock y precio de productos existentes
- Revisar el listado de pedidos
- Consultar informes del sistema
- Crear una nueva categoría

---

## ✅ Casos límite a probar

- Acceder a `/admin` como cliente → debe redirigir o bloquear
- Eliminar una categoría usada → debe impedirlo o confirmarlo
- Intentar registrar con un mail ya existente → debe validarse
- Editar un producto con valores inválidos → debe rechazarse

---

## 🧰 Herramientas recomendadas

- **phpMyAdmin** para inspeccionar y depurar datos
- **DevTools (F12)** para testear responsive y errores de consola
- **Postman** (opcional) para simular peticiones si se desea ampliar la API

---

Este entorno de datos permite validar completamente las funcionalidades del sistema sin necesidad de registrar nuevos usuarios ni cargar productos desde cero.
