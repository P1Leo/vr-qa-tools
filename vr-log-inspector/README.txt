VR Log Inspector
================

CÓMO ARRANCARLO
  Windows:  doble clic en "Start VR Log Inspector.bat"
  macOS:    doble clic en "Start VR Log Inspector.command"
  Linux:    ./start_vr_log_inspector.sh

Se abre el navegador con la herramienta. Deja abierta la ventana de la terminal
mientras la uses; al cerrarla, la herramienta se detiene. Exporta antes los logs
que necesites: solo se guardan en memoria.

LA PRIMERA VEZ
  1. Python 3.8 o superior. Si no lo tienes, el lanzador te lo indica y abre la
     página de descarga. El paquete portable para Windows (el que trae una
     carpeta "python") ya lo incluye y no necesita nada más.
  2. adb. Si no lo tienes instalado, la página muestra un aviso arriba con el
     botón "Download adb": lo descarga de Google y lo guarda en una carpeta
     "platform-tools" junto a estos archivos. Sin permisos de administrador ni
     cambios en el PATH. Si ya tienes adb instalado, se usa ese.
  3. El visor, en modo desarrollador y con la depuración USB activada.
     Los pasos para Quest 3 y Pico 4 Ultra Enterprise están en la página de Notion.

SI EL SISTEMA LO BLOQUEA
  Windows: si aparece "Windows protegió su PC", pulsa "Más información" y
           después "Ejecutar de todas formas".
  macOS:   si dice que no se puede abrir porque es de un desarrollador no
           identificado, ve a Ajustes del Sistema > Privacidad y seguridad y
           pulsa "Abrir igualmente".

USAR EL VISOR POR WI-FI
  Botón "Wi-Fi" de la barra superior:
  1. Con el visor conectado por cable, pulsa "Switch to Wi-Fi". La herramienta
     obtiene la IP del visor, activa la depuración por Wi-Fi y se conecta.
  2. Ya puedes desenchufar el cable. Si estabas capturando, la captura sigue
     sola por Wi-Fi.
  3. El visor queda en "Known headsets": la próxima vez pulsa "Connect". Si el
     router le ha dado otra IP, la herramienta lo encuentra sola en tu red.
  El modo Wi-Fi se desactiva cuando el visor se reinicia; entonces hay que
  conectarlo otra vez por cable y repetir el paso 1. El PC y el visor deben
  estar en la misma red.

INTENTOS Y MOMENTOS MARCADOS
  - "Nuevo intento" (o la tecla N) marca dónde empieza cada prueba. En la pestaña
    "Intentos" puedes ver uno por separado, marcarlo como OK o Fallido y ver qué
    errores aparecen solo en los fallidos.
  - Si grabas la pantalla en el visor, la grabación es un intento: abarca justo
    lo que se ve en el vídeo, de principio a fin.
  - Con el visor puesto, haz una captura de pantalla con el mando: queda marcada
    en el log, en su momento exacto y con la imagen.
  - Tu propia app también puede marcar un momento escribiendo en el log una línea
    que empiece por QA_MARK, por ejemplo: Debug.Log("QA_MARK puerta atascada");

BUSCAR Y MENÚ
  - Ctrl+F busca en el log sin ocultar nada: Intro y Mayús+Intro pasan de un
    resultado a otro. El buscador del panel izquierdo, en cambio, filtra.
  - Clic derecho en una línea para copiarla, marcarla, ignorarla o ver su contexto.

SESIONES GUARDADAS
  Cada captura se guarda sola en la carpeta "sessions" mientras la haces. Si
  cierras la herramienta, se cuelga o se actualiza, al volver a abrirla te
  ofrece recuperar la última sesión, con sus marcadores y notas. Las sesiones
  anteriores están en "Recent sessions", en el panel izquierdo. Se guardan las
  15 más recientes de los últimos 14 días.

ACTUALIZACIONES
  Si este paquete tiene un archivo update.json, la herramienta comprueba al
  arrancar si hay una versión nueva y muestra un aviso con el botón
  "Update now": se descarga, se verifica, se instala y se reinicia sola,
  continuando la captura. También puedes comprobarlo en Appearance > Check for
  updates. Si las actualizaciones vienen de un repo privado de GitHub, añade a
  update.json tu token de solo lectura:
      {"source": "github:USUARIO/REPO", "github_token": "github_pat_..."}

NO BORRES
  - La carpeta "python" (paquete portable): es el Python que usa la herramienta.
  - La carpeta "platform-tools" una vez descargada: es adb. Si la borras, la
    herramienta te ofrecerá descargarla otra vez.
  - update.json: indica dónde buscar actualizaciones.

Para actualizar a una versión nueva, sustituye vr_log_inspector.py (o el
paquete entero). Tus preferencias se guardan en el navegador y se conservan.
