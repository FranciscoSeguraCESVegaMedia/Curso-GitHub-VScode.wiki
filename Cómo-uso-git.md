# 📚 Documentación del Proyecto: Guía de Git

En esta sección de la Wiki se documenta la configuración del entorno de trabajo, las herramientas de control de versiones empleadas y los comandos de Git utilizados durante el desarrollo.

---

## Instalación

* **Origen de la descarga:** Descargado directamente desde el sitio web oficial de Git en [git-scm.com](https://git-scm.com/).
* **Versión instalada:** `git version 2.53.0.windows.1` *(comprobada mediante la ejecución del comando `git --version` en la terminal)*.
* **Opciones seleccionadas durante el asistente de instalación:**
  1. **Editor por defecto:** Visual Studio Code como editor predeterminado de Git.
  2. **Nombre de la rama inicial:** Configurada como rama `master`.
  3. **Ajuste del PATH del sistema:** *Git from the command line and also from 3rd-party software* (permite invocar Git desde PowerShell, CMD o Git Bash).
  4. **Librería SSH:** *Use OpenSSH* predeterminado.
  5. **Conversión de saltos de línea (Line endings):** *Checkout Windows-style, commit Unix-style line endings* (`core.autocrlf true`).
  6. **Terminal emulator:** *Use MinTTY* (emulador de consola predeterminado de Git Bash).

---

## Configuración

Durante la preparación del entorno y este repositorio, se ejecutaron los siguientes comandos de configuración global (`git config`):

1. **Establecer el nombre de usuario:**
   ```bash
   git config --global user.name "TuNombreUsuario"
   ```
   * *Para qué sirve:* Identifica el nombre del autor en cada registro de commit realizado en el proyecto.

2. **Establecer el correo electrónico:**
   ```bash
   git config --global user.email "tuemail@ejemplo.com"
   ```
   * *Para qué sirve:* Vincula las contribuciones locales con la cuenta correspondiente en GitHub.

3. **Configurar el editor de texto por defecto:**
   ```bash
   git config --global core.editor "code --wait"
   ```
   * *Para qué sirve:* Abre Visual Studio Code automáticamente cuando Git solicita redactar un mensaje de commit o resolver un conflicto de integración.

---

## Uso

A continuación se presenta el resumen de los comandos de Git utilizados a lo largo del curso y en la construcción del proyecto:

| Comando | Descripción y Función |
| :--- | :--- |
| `git init` | Inicializa un nuevo repositorio Git local en la carpeta o directorio de trabajo actual. |
| `git clone <url>` | Clona / descarga una copia exacta de un repositorio remoto de GitHub en el equipo local. |
| `git status -s` | Muestra el estado del área de trabajo (archivos modificados, en *staging* o no rastreados). |
| `git add <archivo>` | Añade cambios o archivos específicos al área de preparación (*staging area*). |
| `git add .` | Añade todos los archivos creados o modificados del directorio actual al área de preparación. |
| `git commit -m "mensaje"` | Guarda los cambios del área de preparación en el historial del repositorio con un mensaje explicativo. |
| `git log --oneline` | Muestra el historial cronológico de commits de forma simplificada en una sola línea por registro. |
| `git push` | Suben los commits guardados desde la rama local por defecto al repositorio remoto en GitHub. |
| `git pull` | Descarga e integra en la rama local los últimos cambios subidos al repositorio remoto. |
| `git tag -a <nombre> -m "mensaje"` | Crea una etiqueta asignándole un título/mensaje descriptivo para identificar versiones del proyecto. |
| `git push --tags` | Suben al repositorio remoto en GitHub las etiquetas (tags) creadas en la rama local. |

# 📘 Wiki del Proyecto: Flujo de Trabajo con Git y GitHub

Bienvenido a la documentación técnica de nuestro flujo de trabajo. Aquí encontrarás la guía paso a paso sobre cómo gestionar los cambios en el código utilizando tanto la **consola de comandos de Git** como el editor **Visual Studio Code (VSCode)**, además de un caso práctico de resolución de conflictos de integración (*merge*).

---

## 🛠️ Mi Flujo de Trabajo

Este es el proceso estandarizado desde que se modifica un archivo localmente hasta que los cambios quedan integrados en el repositorio remoto en GitHub.

```
[ Modificación ] ➔ [ Staging ] ➔ [ Commit ] ➔ [ Sync/Pull ] ➔ [ Push a GitHub ]
```

### Paso 1: Modificar y guardar archivos
Tras editar un archivo en el proyecto, guarda los cambios (`Ctrl + S` o `Cmd + S`).

* **Consola Git:**
  Puedes verificar qué archivos han cambiado ejecutando:
  ```bash
  git status
  ```
* **VSCode:**
  Verás un indicador numérico en el icono de **Control de código fuente** (Source Control) en el menú lateral izquierdo (`Ctrl + Shift + G`). Los archivos modificados se marcarán con una letra **M** (Modified).

---

### Paso 2: Preparar los cambios (*Staging*)
El área de preparación (*staging area*) nos permite seleccionar exactamente qué cambios queremos incluir en la versión final.

* **Consola Git:**
  * Para añadir un archivo específico:
    ```bash
    git add nombre_del_archivo.ext
    ```
  * Para añadir todos los archivos modificados:
    ```bash
    git add .
    ```
* **VSCode:**
  1. Abre la pestaña **Control de código fuente**.
  2. Pasa el cursor sobre el archivo en la lista *Cambios* (Changes) y haz clic en el icono de suma **`+`** (*Stage Changes*).
  3. O haz clic en el icono **`+`** superior junto a la cabecera *Cambios* para añadir todos.

---

### Paso 3: Crear el punto de guardado (*Commit*)
Registra los cambios preparados en el historial local con un mensaje claro y descriptivo.

* **Consola Git:**
  ```bash
  git commit -m "feat: añade validación al formulario de registro"
  ```
* **VSCode:**
  1. Escribe el mensaje de commit en el cuadro de texto superior ("Mensaje...").
  2. Presiona el botón azul **Commit** (o presiona `Ctrl + Enter` / `Cmd + Enter`).

---

### Paso 4: Sincronizar con el repositorio remoto (*Pull*)
Antes de subir los cambios a GitHub, es buena práctica descargar e integrar los posibles cambios que hayan realizado otros colaboradores para evitar conflictos.

* **Consola Git:**
  ```bash
  git pull origin main
  ```
  *(Sustituye `main` por la rama activa si estás trabajando en otra).*
* **VSCode:**
  Haz clic en el botón **Sincronizar cambios** (Sync Changes) o despliega el menú de tres puntos `...` de la sección Control de código fuente y selecciona **Pull**.

---

### Paso 5: Subir los cambios a GitHub (*Push*)
Envía el commit guardado localmente hacia el repositorio en GitHub.

* **Consola Git:**
  ```bash
  git push origin main
  ```
* **VSCode:**
  Si no lo hiciste en el paso anterior, haz clic en **Sincronizar cambios** o dirígete al menú de tres puntos `...` y selecciona **Push**.

---

## ⚠️ Un problema que tuve: Resolución de un conflicto de Merge

### 📌 ¿Qué pasó?
Durante el desarrollo del proyecto, se dio una situación en la que la misma línea de un archivo (`index.js`) fue modificada de forma simultánea en dos ramas distintas:
1. En la rama **`main`**, se actualizó el mensaje de bienvenida a: `console.log("¡Bienvenido a la aplicación!");`
2. En la rama **`feature/header`**, se cambió ese mismo mensaje a: `console.log("¡Hola! Te damos la bienvenida a la App");`

Al intentar fusionar la rama `feature/header` dentro de `main` ejecutando:

```bash
git checkout main
git merge feature/header
```

Git detuvo el proceso automáticamente e informó del siguiente mensaje de error:

```text
AUTO-MERGING index.js
CONFLICT (content): Merge conflict in index.js
Automatic merge failed; fix conflicts and then commit the result.
```

---

### 🔍 ¿Cómo se identificó y analizó el conflicto?

Al abrir el archivo `index.js`, Git había insertado marcas de conflicto para delimitar ambas versiones:

```javascript
<<<<<<< HEAD
console.log("¡Bienvenido a la aplicación!");
=======
console.log("¡Hola! Te damos la bienvenida a la App");
>>>>>>> feature/header
```

* `<<<<<<< HEAD`: Indica el código que estaba en la rama actual (`main`).
* `=======`: Separa las dos versiones en conflicto.
* `>>>>>>> feature/header`: Indica el código proveniente de la rama que se intenta fusionar.

---

### 🛠️ ¿Cómo se resolvió?

#### Opción A: Desde la consola Git
1. Abrí el archivo en el editor de texto y eliminé manualmente las marcas de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`), unificando el código a la versión definitiva deseada:
   ```javascript
   console.log("¡Hola! Te damos la bienvenida a nuestra aplicación web");
   ```
2. Guardé el archivo.
3. Marqué el conflicto como resuelto añadiendo el archivo al área de staging:
   ```bash
   git add index.js
   ```
4. Completé la fusión creando el commit de merge:
   ```bash
   git commit -m "fix: resuelve conflicto de merge en index.js unificando mensaje de bienvenida"
   ```
5. Subí el resultado final a GitHub:
   ```bash
   git push origin main
   ```

#### Opción B: Desde el editor VSCode
VSCode detecta automáticamente los conflictos y muestra botones de acción rápida (*CodeLens*) sobre las marcas:

1. **Accept Current Change:** Mantiene la versión de `main`.
2. **Accept Incoming Change:** Mantiene la versión de `feature/header`.
3. **Accept Both Changes:** Mantiene ambas líneas.
4. **Compare Changes:** Mantiene una vista dividida para comparar.

En este caso, utilicé la interfaz visual de resolución de conflictos de VSCode (*Merge Editor*), ajusté el código resultante para combinar las dos ideas de forma coherente, hice clic en **Stage Changes** (`+`) y finalmente completé el **Commit** y **Push**.
