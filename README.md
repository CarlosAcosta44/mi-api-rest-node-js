# 🚀 Mi API REST Node.js

Una API REST robusta construida con **Node.js**, **Express** y **TypeScript**. Este proyecto sigue las mejores prácticas para el desarrollo de servicios web modernos.

---

## 🛠️ Requisitos Previos

Asegúrate de tener instalado:
- [Node.js](https://nodejs.org/) (Versión recomendada: LTS)
- [npm](https://www.npmjs.com/) (Viene incluido con Node.js)

---

## 📥 Instalación

Clona el repositorio o descarga los archivos y luego ejecuta el siguiente comando en la terminal dentro de la carpeta del proyecto para instalar todas las dependencias necesarias:

```bash
npm install
```

---

## 🚀 Ejecución

### 👨‍💻 Modo Desarrollo
Para ejecutar la aplicación en modo desarrollo con recarga automática (usando `nodemon` y `ts-node`):

```bash
npm run dev
```

### 🏗️ Construcción (Build)
Para compilar el código TypeScript a JavaScript:

```bash
npm run build
```

### 🏁 Modo Producción
Para iniciar la aplicación una vez compilada:

```bash
npm start
```

---

## ⚙️ Configuración (.env)
Asegúrate de configurar las variables de entorno en un archivo `.env` en la raíz del proyecto. Puedes basarte en el siguiente ejemplo:

```env
PORT=3000
# Agrega otras variables necesarias aquí
```

---

## 📂 Estructura del Proyecto

- `src/index.ts`: Punto de entrada de la aplicación.
- `src/routes/`: Definición de las rutas de la API.
- `src/models/`: Modelos de datos.
- `dist/`: Carpeta generada después de compilar (build).

---

## 📝 Notas Adicionales
- La API utiliza TypeScript para garantizar la seguridad de tipos.
- Se utiliza `cors` para permitir peticiones desde diferentes orígenes.
- Las variables de entorno se gestionan con `dotenv`.
