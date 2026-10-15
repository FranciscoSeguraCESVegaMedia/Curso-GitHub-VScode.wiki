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
