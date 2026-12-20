# Instalar Visual Studio Code en Windows
 
Visual Studio Code (VS Code) es un editor de código gratuito. En este proyecto lo usamos para escribir los programas del Zumo 32U4 y para trabajar con el repositorio a través de Git. Al terminar esta guía tendrás VS Code instalado y conectado con Git.
 
---
 
- **Tiempo estimado:** 10 minutos
 
- **Sistema operativo:** Windows 10/11
 
- **Probado con:** Visual Studio Code versión `1.151.1` (fecha: `2026-12-18`)
 
---
<br>
 
## 0. Antes de empezar
 
| Requisito | Obligatorio | Notas |
|---|---|---|
| Computador con Windows 10 u 11 | Sí | Vas a usar PowerShell, que ya viene instalado en Windows. |
| Git instalado y configurado | Sí | Sigue primero la guía [Instalar Git en Windows](01-git.md). |
| Conexión a internet | Sí | Para descargar el instalador y, más adelante, las extensiones. |
| Permisos de administrador | No | El instalador recomendado (*User Installer*) se instala solo para tu usuario y no los requiere. |
| Cuenta en GitHub | No | No se necesita para instalar ni para usar VS Code. |
 
---
<br>

## 1. Descargar el instalador
 
- Abre el navegador y entra a <https://code.visualstudio.com/download>.
- Haz clic en el botón **Windows**, como se muestra en la **Figura 1**. Se descargará el instalador para tu usuario (*User Installer*).
 
<p align="center">
  <b>Figura 1.</b> <i>Página de descarga de Visual Studio Code.</i><br>
  <img src="../img/02-vs-code-01-descarga.png" alt="Página de descarga de Visual Studio Code con el botón para Windows" width="800"><br>
  <sub><i>Nota.</i> Captura de pantalla de code.visualstudio.com, <a href="https://code.visualstudio.com/download">https://code.visualstudio.com/download</a>.</sub>
</p>
 
---
<br>
 
## 2. Ejecutar el instalador
 
Abre el archivo descargado (por ejemplo, `VSCodeUserSetup-x64-1.xx.x.exe`).
 
El instalador tiene pocas pantallas. En casi todas basta con dejar la opción por defecto y hacer clic en **Next**. Solo hay dos pantallas en las que vamos a cambiar algo:
 
| Pantalla | Opción | Notas |
|---|---|---|
| **License Agreement** | Selecciona **I accept the agreement**. | Es obligatorio para continuar. |
| **Select Additional Tasks** | Marca **todas** las casillas (**Figura 2**). | Ver la explicación de cada una más abajo. |
 
En la pantalla **Select Additional Tasks**, cada casilla sirve para lo siguiente:
 
| Casilla | Para qué sirve |
|---|---|
| **Create a desktop icon** | Crea un acceso directo en el escritorio. |
| **Add "Open with Code" action to Windows Explorer file context menu** | Permite abrir un archivo en VS Code con clic derecho. |
| **Add "Open with Code" action to Windows Explorer directory context menu** | Permite abrir una carpeta completa (por ejemplo, el repositorio) con clic derecho. |
| **Register Code as an editor for supported file types** | Asocia archivos de código, como `.md` o `.cpp`, con VS Code. |
| **Add to PATH (requires shell restart)** | Permite usar el comando `code` en PowerShell. Viene marcada por defecto; **no la desmarques**. |
 
<p align="center">
  <b>Figura 2.</b> <i>Pantalla de tareas adicionales del instalador.</i><br>
  <img src="../img/02-vs-code-02-tareas-adicionales.png" alt="Instalador de VS Code con todas las casillas de la pantalla Select Additional Tasks marcadas" width="600"><br>
  <sub><i>Nota.</i> Captura de pantalla del instalador de Visual Studio Code.</sub>
</p>
 
Al final haz clic en **Install** y, cuando termine, deja marcada la casilla **Launch Visual Studio Code** y haz clic en **Finish**.
 
---
<br>
 
## 3. Primer inicio
 
Al abrirse por primera vez, VS Code muestra una pestaña de bienvenida (**Welcome**). Puedes cerrarla.
 
Si tu Windows está en español, es posible que aparezca un aviso en la esquina inferior derecha que ofrece instalar el paquete de idioma español. Te recomendamos **no instalarlo** y cerrar el aviso.
 
> ℹ️ Las guías de este proyecto usan los nombres de los menús en inglés, tal como aparecen por defecto en VS Code. Si cambias el idioma, los nombres no coincidirán con las instrucciones.
 
<p align="center">
  <b>Figura 3.</b> <i>Página de bienvenida de VS Code.</i><br>
  <img src="../img/02-vs-code-03-bienvenida.png" alt="Página de bienvenida de Visual Studio Code." width="500"><br>
  <sub><i>Nota.</i> Captura de pantalla de Visual Studio Code.</sub>
</p>
 
---
<br>
  
## 4. Verificar la instalación
 
- En el menú Inicio de Windows, escribe **PowerShell** y abre una nueva ventana. Si tenías una abierta desde la guía de Git, ciérrala y ábrela de nuevo.
- Escribe el siguiente comando y presiona <kbd>Enter</kbd>:
 
   ```powershell
   code --version
   ```
 
3. Vas bien si aparecen tres líneas: el número de versión, un código largo y la arquitectura, como en el siguiente ejemplo y en la **Figura 4**.
 
   ```text
   1.xx.x
   a1b2c3d4e5f6...
   x64
   ```
 
<p align="center">
  <b>Figura 4.</b> <i>Verificación de la versión de VS Code en PowerShell.</i><br>
  <img src="../img/02-vs-code-04-verificacion.png" alt="Ventana de PowerShell con el resultado del comando code --version" width="500"><br>
  <sub><i>Nota.</i> Captura de pantalla de Windows PowerShell.</sub>
</p>
 
> 🔴 Si aparece un mensaje como *"code no se reconoce como nombre de un cmdlet"*, revisa la sección [Problemas comunes](#problemas-comunes).
 
---
<br>
 
## 5. Conectar VS Code con Git
 
### 5.1 Comprobar que VS Code detecta Git
 
1. En VS Code, haz clic en el ícono **Source Control** de la barra lateral izquierda, o presiona <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd>.
2. Vas bien si aparecen los botones **Open Folder** y **Clone Repository**, como en la Figura 5.
 
<p align="center">
  <b>Figura 5.</b> <i>Panel Source Control con Git detectado.</i><br>
  <img src="../img/02-vs-code-05-source-control.png" alt="Panel Source Control de VS Code con los botones Open Folder y Clone Repository" width="500"><br>
  <sub><i>Nota.</i> Captura de pantalla de Visual Studio Code.</sub>
</p>
 
> 🔴 Si en lugar de esos botones aparece **Download Git**, VS Code no encontró Git. Revisa la sección [Problemas comunes](#problemas-comunes).
 
### 5.2 Usar VS Code como editor de Git
 
En la guía de Git ([Instalar Git en Windows](01-git.md)) elegimos el Bloc de notas como editor, porque VS Code aún no estaba instalado. Ahora lo cambiamos a VS Code.
 
1. En PowerShell, escribe:
 
   ```powershell
   git config --global core.editor "code --wait"
   ```
 
2. Para comprobar el cambio, escribe:
 
   ```powershell
   git config --global core.editor
   ```
 
3. Vas bien si aparece:
 
   ```text
   code --wait
   ```
 
---
<br>
 
## Problemas comunes
 
| Síntoma | Causa probable | Solución |
|---|---|---|
| `code no se reconoce como nombre de un cmdlet` | La ventana de PowerShell estaba abierta antes de instalar VS Code. | Cierra PowerShell y ábrelo de nuevo. Si persiste, reinicia el computador. |
| El problema anterior sigue después de reiniciar | La casilla **Add to PATH** quedó desmarcada durante la instalación. | Vuelve a ejecutar el instalador y verifica que la casilla esté marcada (Figura 2). |
| El panel **Source Control** muestra **Download Git** | VS Code estaba abierto cuando se instaló Git, o Git no está instalado. | Cierra y abre VS Code. Si persiste, ejecuta `git --version` en PowerShell; si falla, sigue la guía [Instalar Git en Windows](01-git.md). |
| No aparece **Open with Code** al hacer clic derecho en una carpeta | Las casillas del menú contextual quedaron desmarcadas. | Vuelve a ejecutar el instalador y márcalas (Figura 2). En Windows 11, búscala también en **Mostrar más opciones**. |
| Instalé el paquete de idioma español y los menús no coinciden con las guías | VS Code quedó en español. | Presiona <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>, escribe `Configure Display Language`, elige `en` y reinicia VS Code. |
  
