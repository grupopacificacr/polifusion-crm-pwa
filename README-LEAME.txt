POLIFUSION CRM — PAQUETE PWA INICIAL
=====================================

IMPORTANTE
Este paquete crea una aplicación instalable que abre el CRM actual dentro de una ventana.
No modifica Código.gs, index.html del CRM original, usuarios, contraseñas ni Google Sheets.
No es una conversión completa del backend a una API: conserva el funcionamiento del CRM
actual cargándolo desde su dirección de Google Apps Script.

PASO 1 — CONFIGURAR LA DIRECCIÓN
1. Abra config.js con un editor de texto.
2. Busque: PEGAR_AQUI_URL_WEB_APP
3. Sustituya ese texto por la URL completa del despliegue actual de Apps Script,
   por ejemplo: https://script.google.com/macros/s/IDENTIFICADOR/exec
4. Guarde el archivo. No pegue contraseñas ni tokens.

PASO 2 — PUBLICAR GRATIS
Se necesita un alojamiento estático con HTTPS. No hace falta comprar dominio.
Una opción gratuita es GitHub Pages:
1. Cree/inicie sesión en GitHub.
2. Cree un repositorio nuevo, por ejemplo polifusion-crm-pwa.
3. Suba TODO el contenido de esta carpeta, manteniendo la carpeta icons.
4. En Settings > Pages, active la publicación desde la rama principal (root).
5. GitHub le dará una dirección HTTPS. Esa será la dirección instalable de la PWA.

No publique este repositorio como público si luego agrega archivos privados. Este paquete
no contiene credenciales ni datos de clientes.

PASO 3 — INSTALAR EN IPHONE
1. Abra la dirección HTTPS de GitHub Pages en Safari.
2. Toque Compartir.
3. Seleccione Añadir a pantalla de inicio.
4. Confirme Añadir.

PASO 4 — INSTALAR EN ANDROID
1. Abra la dirección HTTPS en Chrome.
2. Abra el menú de Chrome.
3. Seleccione Instalar aplicación o Añadir a pantalla principal.

NOTAS Y LIMITACIONES
- La PWA necesita internet para usar el CRM. No ofrece trabajo offline.
- El service worker solo guarda los archivos públicos de la carcasa; no guarda datos,
  contraseñas, sesiones ni respuestas del CRM.
- En iPhone, Safari puede aplicar restricciones a cookies o ventanas incrustadas.
  Hay que probar inicio de sesión, navegación, cámara y sesión persistente en el dispositivo.
- Si el CRM no inicia sesión dentro de la ventana, no cambie permisos ni base de datos:
  deténgase y comparta una captura para ajustar el método de apertura.
- Mantenga intacto el despliegue actual y su hoja de cálculo. Este paquete es independiente.
