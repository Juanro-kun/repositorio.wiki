# 🛠️ Guía de instalación

Esta sección describe paso a paso cómo instalar y ejecutar el sistema **La Taberna del Gnomo Errante** en un entorno de desarrollo local utilizando XAMPP y CodeIgniter 4.

---

## 📋 Requisitos previos

Antes de comenzar, asegurate de tener instalado lo siguiente:

- [XAMPP](https://www.apachefriends.org/index.html) (versión con PHP 8 o superior)
- Navegador web (recomendado: Google Chrome o Firefox)
- Editor de código (Visual Studio Code, Sublime, etc.)
- Composer (gestor de dependencias PHP)
- Git (opcional, para clonar el repositorio)

---

## 📦 Pasos de instalación

### 1. Clonar o descargar el repositorio

```bash
git clone https://github.com/Juanro-kun/repositorio.git
```

También podés descargarlo como `.zip` desde la pestaña **Code** de GitHub.

### 2. Ubicar el proyecto en XAMPP

Copiá la carpeta del proyecto dentro de:

```
C:\xampp\htdocs\
```

Quedaría algo como:

```
C:\xampp\htdocs\taberna_del_gnomo\
```

### 3. Instalar dependencias con Composer

Abrí una terminal en la raíz del proyecto y ejecutá:

```bash
composer install
```

Esto descargará todas las dependencias necesarias para CodeIgniter.

### 4. Configurar el entorno

Renombrá el archivo `.env.example` a `.env` y configurá la conexión a la base de datos:

```dotenv
database.default.hostname = localhost
database.default.database = taberna_del_gnomo
database.default.username = root
database.default.password =
```

> Si tu contraseña de MySQL no está vacía, completala donde corresponde.

### 5. Crear y poblar la base de datos

1. Ingresá a [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
2. Creá una nueva base de datos con el nombre:

```
taberna_del_gnomo
```

3. Importá el archivo `taberna_del_gnomo.sql` incluido en el repositorio.

> Este script ya contiene usuarios, productos, pedidos y configuración básica para pruebas.

### 6. Iniciar el servidor

Desde la terminal, dentro del proyecto, ejecutá:

```bash
php spark serve
```

Y accedé al sistema desde tu navegador en:

```
http://localhost:8080
```

> Si usás directamente Apache de XAMPP, también podés ingresar a:  
> `http://localhost/taberna_del_gnomo/public`

---

## ✅ Instalación completada

Ya podés comenzar a explorar el sistema desde la página principal.  
Recordá que podés iniciar sesión con una de las cuentas preconfiguradas:

**Administrador**  
📧 `admin@gmail.com`  
🔐 `admin`

**Cliente de prueba**  
📧 `cliente@cliente.com`  
🔐 `cliente123`

---

¿Querés que continúe ahora con la sección **Estructura del Proyecto** o preferís otra?
