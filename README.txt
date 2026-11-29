DiDi Profit Assistant Android - proyecto fuente v1.2

IMPORTANTE:
- Este ZIP es un PROYECTO FUENTE de Android Studio, no un APK ya compilado.
- No se conecta a DiDi ni lee ofertas reales. Es un simulador offline.
- No requiere permiso de internet y no descarga mapas, anuncios ni bibliotecas.
- El historial se almacena localmente en el WebView del dispositivo.

Cómo generar el APK:
1. En una computadora, instala Android Studio.
2. Abre Android Studio y selecciona "Open".
3. Elige la carpeta DiDiProfitAssistant (la carpeta que contiene settings.gradle).
4. Espera a que Gradle termine la sincronización.
5. Selecciona Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio generará app-debug.apk dentro de app/build/outputs/apk/debug/.
7. Pasa ese APK a tu Android e instálalo. Puede pedir autorización para instalar desde esa fuente.

Requisitos orientativos: Android Studio reciente, JDK 17 y Android SDK Platform 35.
El proyecto usa Android WebView integrado y solo archivos locales.
