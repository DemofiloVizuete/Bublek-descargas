# Bublek

Lee tus cómics en tu idioma. Bublek guarda y traduce al español los cómics que tienes en tu PC, y te deja leerlos desde el navegador, el móvil o la app de Windows.

Aquí están los instaladores. **Bublek funciona por invitación:** puedes descargarlo, pero para usar la app o leer desde fuera de casa necesitas una cuenta.

| Descarga | Para qué | Dónde se instala |
|---|---|---|
| [**Bublek Server**](https://github.com/DemofiloVizuete/Bublek-descargas/releases/latest/download/Bublek-Server.exe) | Guarda y traduce tus cómics | En el PC donde los tienes |
| [**Bublek**](https://github.com/DemofiloVizuete/Bublek-descargas/releases/latest/download/Bublek.exe) | Leer, también sin conexión | En cualquier PC donde quieras leer |

Los dos son para Windows 10 (versión 1809) o Windows 11 de 64 bits. No piden permisos de administrador.

## Cómo empezar

1. **Crea tu cuenta** con el enlace de invitación que te han enviado. Caduca a los 7 días.
2. **Instala Bublek Server** en el PC de los cómics. Se abre en el navegador; añade la carpeta donde los guardas. Lee PDF, CBZ, CBR y EPUB sin protección anticopia.
3. **Vincúlalo con tu cuenta:** en «Carpetas y ajustes», pulsa «Vincular con mi cuenta» y confirma el código.
4. **Lee donde quieras:** en [bublek.demofilo.net](https://bublek.demofilo.net) o con la app. El PC del servidor tiene que estar encendido, salvo para lo que hayas descargado en la app.

## Para traducir

Solo hace falta en el PC del servidor. Las traducciones las hace [Claude Code](https://claude.com/claude-code) con tu propia cuenta de Claude, que debe ser de un plan de pago. Para instalarlo, abre PowerShell y escribe:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Después escribe `claude` e inicia sesión. Cada traducción gasta uso de tu plan, y Bublek solo traduce cuando se lo pides.

## Windows dice que no reconoce la aplicación

Es normal: los instaladores no están firmados. Pulsa **Más información → Ejecutar de todas formas**.

Si quieres asegurarte de que el archivo es el original, compara su huella con la que aparece en la [última versión](https://github.com/DemofiloVizuete/Bublek-descargas/releases/latest):

```powershell
Get-FileHash .\Bublek-Server.exe
```

## Qué sale de tu PC

- **Tus cómics** se quedan en tu PC. Cuando lees desde fuera, viajan cifrados por un túnel de Cloudflare.
- **Al traducir**, las páginas se envían a Claude, de Anthropic, con tu cuenta.
- **Las traducciones validadas** (los textos, no las páginas) se comparten con los demás usuarios de Bublek. Puedes desactivarlo en «Carpetas y ajustes».

Todos los detalles, en la [política de privacidad](https://bublek.demofilo.net/privacidad).

## Actualizar y desinstalar

Bublek se actualiza solo: la app, al cerrarla; el servidor, cuando nadie está leyendo ni traduciendo. Solo instala versiones firmadas por nosotros.

Si tienes la app 0.1 o el servidor 0.6, instala la versión nueva a mano por última vez, encima de la que tienes: se conservan tus datos.

Para quitarlo, usa «Aplicaciones instaladas» de Windows. Tus cómics no se borran.
