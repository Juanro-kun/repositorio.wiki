# 🧱 Estructura del Proyecto

Esta sección describe la organización interna del proyecto **La Taberna del Gnomo Errante**, siguiendo el patrón MVC (Modelo–Vista–Controlador) propuesto por CodeIgniter 4.

---

## 📁 Organización general de carpetas

El proyecto se encuentra dividido de la siguiente manera:

```
/taberna_del_gnomo/
├── app/
│   ├── Controllers/
│   ├── Models/
│   ├── Views/
│   ├── Config/
│   └── Database/
├── public/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
├── writable/
├── .env
├── composer.json
├── spark
```

---

## 📂 app/

Contiene toda la lógica principal del sistema.

- **Controllers/**  
  Controladores que manejan la lógica del frontend y el backend administrativo (clientes, productos, checkout, login, admin, etc.).

- **Models/**  
  Acceden a la base de datos para realizar operaciones con las distintas entidades: usuarios, productos, pedidos, etc.

- **Views/**  
  Archivos de interfaz divididos por secciones:
  - `carrito/`  
  - `checkout/`  
  - `perfil/`  
  - `admin/`  
  - `static/`  
  - `templates/`

- **Config/**  
  Configuraciones globales del sistema: rutas, filtros, conexión a base de datos.

- **Database/**  
  Scripts y migraciones opcionales (si se usa con `php spark migrate`).

---

## 🌐 public/

Carpeta pública accesible desde el navegador. Contiene:

- **index.php** → punto de entrada principal
- **assets/** → recursos estáticos:
  - **css/** → estilos personalizados
  - **js/** → scripts JavaScript
  - **images/** → logos, íconos y contenido visual

---

## ⚙️ Archivos principales

- **.env** → configuración del entorno (base de datos, entorno local)
- **composer.json** → dependencias del proyecto PHP
- **spark** → interfaz de consola de CodeIgniter

---

## 🧭 Patrón de arquitectura

El proyecto respeta la estructura MVC:

- **Modelo:** encapsula el acceso a datos y reglas de negocio (`Models/`)
- **Vista:** define la presentación de datos al usuario (`Views/`)
- **Controlador:** coordina las acciones entre vista y modelo (`Controllers/`)

---

Esta estructura favorece la escalabilidad, el mantenimiento y la reutilización del código fuente.

