# Instalar Git en Windows

Git es un sistema de control de versiones: guarda el historial de cambios de tus archivos y te permite sincronizarlos con GitHub si así lo deseas. Al terminar esta guía tendrás Git instalado y configurado con tu nombre y correo. Posteriormente, Git te permitirá descargar el repositorio del Zumo 32U4 a tu computador desde Visual Studio Code (VS Code).

---

- **Tiempo estimado:** 10 minutos

- **Sistema operativo:** Windows 10/11

- **Probado con:** Git for Windows versión `2.56.1.2-64-bit` (fecha: `2026-11-30`)

---
<br>

## 0. Antes de empezar

| Requisito | Obligatorio | Notas |
|---|---|---|
| Computador con Windows 10 u 11 | Sí | Vas a usar PowerShell, que ya viene instalado en Windows. |
| Permisos de administrador | Sí | Son necesarios para ejecutar el instalador. |
| Conexión a internet | Sí | Para descargar el instalador. |
| Cuenta en GitHub | No | No se necesita para instalar Git ni para descargar el repositorio del Zumo 32U4 a tu computador. |

---
<br>

## 1. Descargar el instalador

- Abre el navegador y entra a <https://git-scm.com/download/win>.
- Descarga el instalador **Git for Windows/x64 Setup**.

<img src="../img/01-git-01-descarga.png" alt="Página de descarga de Git" width="700">

---
<br>

## 2. Ejecutar el instalador

Abre el archivo descargado (por ejemplo, `Git-2.xx.x-64-bit.exe`). Si Windows pregunta si deseas permitir que la aplicación haga cambios, responde **Sí**.

El instalador tiene varias pantallas. En casi todas basta con dejar la opción por defecto y hacer clic en `Next`. Solo hay dos pantallas en las que vamos a cambiar algo:

| Pantalla | Opción | Notas |
|---|---|---|
| Choosing the default editor used by Git | **Use Notepad as Git's default editor** | Más adelante cambiaremos el editor a VS Code. |
| Adjusting the name of the initial branch in new repositories | Selecciona **Override the default branch name** y escribe **main** | Así coincide con el nombre que usa GitHub. |

<br>

<img src="../img/01-git-02-editor.png" alt="Pantalla de selección de editor" width="500">

<br>

<img src="../img/01-git-03-rama-main.png" alt="Pantalla de nombre de rama inicial" width="500">

En el resto de las pantallas (ruta de instalación, componentes, PATH, SSH, HTTPS, finales de línea, terminal, `git pull`, administrador de credenciales y opciones extra) deja lo que viene marcado y continúa con `Next`.

Al final haz clic en **Install** y, cuando termine, en **Finish**.

---
<br>

## 3. Verificar la instalación

- En el menú Inicio, escribe **PowerShell** y ábrelo.
- Escribe el siguiente comando y presiona `Enter`:

   ```powershell
   git --version
   ```

- Vas bien si aparece algo como lo siguiente:

  ```
  git version 2.xx.x.windows.1
  ```

<img src="../img/01-git-04-verificacion.png" alt="Verificación en PowerShell" width="600">

🔴	Si aparece un mensaje como *"El término 'git' no se reconoce como nombre de un cmdlet…"*, revisa la sección [Problemas comunes](#problemas-comunes).

---
<br>

## 4. Configurar tu nombre y correo

Cada cambio que guardes en Git queda firmado con tu nombre y correo. Esto se configura una sola vez por computador.

En la misma ventana de PowerShell, escribe (cambiando los datos por los tuyos):

```powershell
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

> 💡 No necesitas una cuenta de GitHub, pero si ya tienes una, usa el mismo correo de tu cuenta; así, tus cambios aparecerán vinculados a tu perfil.

Para comprobar que quedó bien, escribe:

```powershell
git config --global --list
```

Si ves tus datos en las líneas `user.name` y `user.email`, la configuración es correcta.

---
<br>

## Problemas comunes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `git no se reconoce como un comando` | La ventana de PowerShell estaba abierta antes de instalar Git. | Cierra PowerShell y ábrelo de nuevo. Si persiste, reinicia el computador. |
| El problema anterior sigue después de reiniciar | Git no quedó agregado al PATH. | Desinstala Git y vuelve a instalarlo dejando la opción recomendada en la pantalla **Adjusting your PATH environment**. |
| Me equivoqué al escribir el nombre o el correo | — | Ejecuta de nuevo el comando correspondiente del paso 4 [Configurar tu nombre y correo](#4-configurar-tu-nombre-y-correo) con el dato correcto; el nuevo valor reemplaza al anterior. |
| En un computador de sala o laboratorio, no puedo instalar | Falta de permisos de administrador. | Solicita la instalación al área de soporte técnico. |
