## Instalación
* **Fuente de descarga:** Descargado desde el sitio web oficial [git-scm.com](https://git-scm.com/).
* **Versión instalada:** `git version 2.54.0.windows.1` (verificada ejecutando `git --version` en la terminal).
* **Opciones elegidas durante la instalación:** Se mantuvo la configuración recomendada por defecto, incluyendo la herramienta Git Bash, la selección de `main` como nombre predeterminado para la rama inicial y Visual Studio Code como editor predeterminado.

## Configuración
Los principales comandos de configuración inicial aplicados en la terminal fueron:

* `git config --global user.name "Tu Nombre"`: Define el nombre de usuario que aparecerá asociado a todos los commits que realice.
* `git config --global user.email "tu_email@ejemplo.com"`: Registra el correo electrónico vinculado a la cuenta de GitHub para identificar las contribuciones.
* `git config --global init.defaultBranch main`: Establece `main` como el nombre por defecto de la rama principal al inicializar nuevos repositorios.
* `git config --global core.editor "code --wait"`: Configura Visual Studio Code como el editor predeterminado para escribir mensajes de commit o resolver 

## Uso

| Comando | Descripción / Función |
| :--- | :--- |
| `git init` | Inicializa un nuevo repositorio Git local en la carpeta actual. |
| `git clone <url>` | Crea una copia local de un repositorio remoto existente en GitHub. |
| `git status` | Muestra el estado actual del proyecto (archivos modificados, rastreados o en staging). |
| `git add <archivo>` | Agrega cambios de un archivo específico al área de preparación (*staging area*). |
| `git add .` | Agrega todos los archivos modificados y nuevos al área de preparación. |
| `git commit -m "mensaje"` | Guarda los cambios del área de preparación en el historial local con un mensaje explicativo. |
| `git push` | Envía los commits locales guardados a la rama correspondiente en el repositorio remoto de GitHub. |
| `git pull` | Descarga y aplica los últimos cambios del repositorio remoto a la copia local. |
| `git branch` | Lista todas las ramas locales del proyecto e indica en cuál te encuentras. |
| `git log` | Muestra el historial completo de commits realizados (autor, fecha y mensaje). |

## Mi flujo de trabajo
1. Realizo los cambios necesarios o creo nuevos archivos dentro del proyecto usando **VSCode**.
2. Añado los archivos modificados al área de preparación mediante `git add .` usando la terminal de **VSCode**.
3. Confirmo los cambios ejecutando `git commit -m "Mensaje descriptivo del cambio"`.
4. Subo los cambios actualizados al repositorio de GitHub con el comando `git push`.
5. Compruebo en la web de GitHub que los cambios y commits se hayan publicado correctamente.

## Un problema que tuve
* **Descripción del problema:** Al intentar subir mis commits con `git push`, la consola mostró un error de rechazo indicando que la rama remota contenía trabajo que no tenía en mi equipo local (`non-fast-forward`).
* **Solución:** Ejecuté el comando `git pull` para sincronizar los cambios remotos con mi copia local. Tras revisar que no existían conflictos que sobrescribieran mi código, volví a lanzar `git push origin main` y los cambios se subieron correctamente.



