#  Proyecto Base DevOps

Este repositorio contiene la estructura inicial de un proyecto web, desarrollado como parte de la materia de **DevOps**.
El objetivo es aplicar buenas prácticas desde la creación del repositorio, organización de archivos y control de versiones.

---

##  Estructura del proyecto

```
mi-proyecto/
│
├── src/
│   ├── index.html
│   ├── styles.css
│   └── script.js
│
├── README.md
└── .gitignore
```

---

##  Descripción de archivos

* **src/**: Carpeta principal que contiene el código fuente del proyecto.

  * `index.html`: Estructura base de la aplicación web.
  * `styles.css`: Estilos visuales del proyecto.
  * `script.js`: Lógica básica en JavaScript.
* **README.md**: Documentación del proyecto.
* **.gitignore**: Archivos y carpetas que Git debe ignorar.

---

##  Tecnologías utilizadas

* HTML
* CSS
* JavaScript
* Git

---

##  Paso a paso para crear el repositorio

### 1. Crear carpeta del proyecto

```bash
mkdir mi-proyecto
cd mi-proyecto
```

---

### 2. Crear estructura de archivos

En **PowerShell (Windows)**:

```bash
mkdir src

ni src/index.html
ni src/styles.css
ni src/script.js

ni README.md
ni .gitignore
```

---

### 3. Inicializar repositorio Git

```bash
git init
```

---

### 4. Agregar archivos al repositorio

```bash
git add .
git commit -m "Estructura inicial del proyecto DevOps"
```

---

### 5. (Opcional) Subir a GitHub

```bash
git remote add origin https://github.com/tu-usuario/mi-proyecto.git
git branch -M main
git push -u origin main
```

---

##  Estado actual del proyecto

Actualmente el proyecto cuenta con:

* Estructura base organizada
* Archivos iniciales de desarrollo
* Control de versiones con Git

---

##  Objetivo

Este proyecto servirá como base para aplicar prácticas de **DevOps**, incluyendo:

* Control de versiones
* Integración continua (CI)
* Despliegue continuo (CD)
* Automatización de procesos

---

##  Autor

Jesús Emiliano Gaspar Cisneros
Estudiante de Ingeniería de Software
