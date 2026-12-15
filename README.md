# Mi Jornada

Aplicación personal para registrar jornadas, horas extra, vacaciones y documentos.
La versión Android de esta rama es 2.7 (código 18), con paquete `es.mijornada.app`.

## Datos y copias

Los registros se guardan en el dispositivo. La sección Mi nube permite guardar y
recuperar una copia de las jornadas con una cuenta de Firebase. Comprueba el
estado de sincronización y exporta también una copia JSON antes de actualizar.
Los documentos adjuntos se guardan en el espacio privado de la aplicación y
no forman parte de la copia JSON ni de la copia de las jornadas en la nube.
Conserva una copia independiente de los documentos originales.

## Compilación y firma

El flujo «Mi Jornada - preparar versión Android» de GitHub Actions compila la
versión de distribución y guarda un APK alineado junto con la herramienta
pública apksigner. La clave privada se utiliza únicamente en el equipo donde se
firma el APK. El artefacto de compilación todavía necesita esa firma antes de
instalarse.

Para actualizar una instalación existente, el APK debe conservar el paquete,
usar la misma clave de firma y tener un código de versión superior. Verifica
la huella del certificado con apksigner antes de instalar. No desinstales la
aplicación si quieres conservar sus datos.
