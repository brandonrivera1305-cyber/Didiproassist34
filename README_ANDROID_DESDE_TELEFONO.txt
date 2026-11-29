DiDi Profit Assistant — compilación APK desde Android (sin PC)

Este paquete contiene el proyecto Android y una automatización de GitHub Actions
que compila el APK en la nube. No es un APK ya compilado.

PASOS DESDE TU TELÉFONO ANDROID
1. Descarga y extrae este ZIP con Files / Archivos de Google o el administrador
   de archivos del teléfono.
2. En Chrome abre https://github.com y crea una cuenta gratuita o inicia sesión.
3. Crea un repositorio nuevo, por ejemplo: DiDiProfitAssistant.
   Puedes dejarlo privado. No agregues README, .gitignore ni licencia.
4. Dentro del repositorio usa Add file > Upload files.
5. Sube TODOS los archivos y carpetas de este proyecto extraído. Es importante
   incluir la carpeta oculta .github/workflows. Si el selector no muestra
   archivos ocultos, crea el archivo del workflow desde GitHub con esta ruta:
   .github/workflows/build-apk.yml
   y pega el contenido del archivo build-apk.yml incluido en este paquete.
6. Pulsa Commit changes. El workflow se ejecuta automáticamente al subir a main.
7. En el repositorio abre la pestaña Actions.
8. Abre el proceso "Build Android APK" más reciente y espera a que aparezca
   el indicador verde de éxito.
9. En la parte inferior de los detalles del proceso busca Artifacts y descarga
   DiDi-Profit-Assistant-APK.
10. Extrae el ZIP descargado. Dentro estará app-debug.apk.
11. Toca app-debug.apk para instalarlo. Android puede pedir permiso para
    instalar aplicaciones desde Chrome o Archivos; autorízalo solo para esa
    instalación y continúa.

SI FALLA
- Abre Actions, entra al proceso con una X roja y consulta el primer error.
- No compartas tokens, contraseñas ni claves de GitHub.
- La compilación puede tardar varios minutos.
- El artefacto de GitHub Actions caduca a los 14 días; descarga el APK.

PRIVACIDAD Y FUNCIONES
- El APK se construye con los archivos del proyecto.
- La app no solicita permiso de internet y carga HTML local en Android WebView.
- Es un simulador: no se conecta a DiDi, no lee pedidos reales ni navega rutas.
- El historial se guarda localmente dentro de los datos de la app.

NOTA DE SEGURIDAD
Configura y consulta la aplicación solo cuando estés detenido en un lugar seguro.
