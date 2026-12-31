---
title: Soporte – NetScanner
---

# Soporte – NetScanner

NetScanner para iPhone, iPad y Mac. Si tienes preguntas, encuentras un error o tienes un deseo,
escribe a **app.sascha@icloud.com** (en alemán o inglés si es posible). Indica el dispositivo, la
versión de iOS o macOS y la versión de la app (aparece en la pantalla «Acerca de» de la app).

Aquí encontrarás la [política de privacidad](datenschutz-es) y el [aviso legal](impressum-es). (Versión en inglés: [Support](support-en).)

## Preguntas frecuentes

### El escaneo no encuentra ningún dispositivo.
La app necesita el permiso **«Red local»**. Sin él, el sistema descarta las solicitudes a los
dispositivos de tu red doméstica. Comprueba en *Ajustes → Privacidad y seguridad → Red local* si
NetScanner está activado. El dispositivo también debe estar en la misma red Wi-Fi que los
dispositivos que buscas.

### ¿Por qué faltan algunos dispositivos?
- Los dispositivos en reposo profundo (por ejemplo, cerraduras con batería) no responden y no pueden
  aparecer.
- Las redes Wi-Fi de invitados o de IoT suelen estar en otra red o separadas de la red principal. Sus
  dispositivos no son accesibles desde la red escaneada.
- Un escaneo puede tardar más porque la app también busca dispositivos que no responden al ping.
  Espera a que termine el escaneo.
- Con el acceso al router (solo FRITZ!Box), la app muestra también los dispositivos de la lista de
  la FRITZ!Box.

### ¿Por qué falta el fabricante en algunos dispositivos?
Los iPhone, iPad y muchos otros dispositivos usan una dirección Wi-Fi aleatoria («privada»). Para ella
no hay información del fabricante. Si un dispositivo comunica un nombre o modelo por otra vía (por
ejemplo, Bonjour), la app lo usa para deducirlo. iOS no facilita a las apps las direcciones MAC de
otros dispositivos; la app las obtiene de Bonjour, UPnP, NetBIOS o de la lista de dispositivos del
router.

### ¿Por qué necesita la app la ubicación?
Solo para que el sistema facilite el **nombre y la calidad de la señal de la red Wi-Fi**. La app no
lee coordenadas de ubicación y no guarda ni transmite ninguna ubicación.

### ¿Qué pasa con mis datos en el test de velocidad?
El test de velocidad usa el servicio de medición abierto de Measurement Lab (M-Lab). Según tu
conexión, la app transfiere varios cientos de megabytes; con datos móviles puede consumir tu volumen
de datos. M-Lab publica los resultados de la medición, incluida la dirección IP, como datos abiertos.
El test solo se inicia cuando tocas «Iniciar».

### ¿Qué pasa con mis datos en el estado de servicios?
El estado de servicios obtiene las páginas de estado públicas de los proveedores de la lista
directamente desde tu dispositivo y comprueba si sus servicios responden. Los proveedores ven tu
dirección IP; no se envía nada al desarrollador. Las solicitudes se producen cuando abres la
herramienta por primera vez, tocas «Comprobar ahora» o añades un proveedor o una dirección. La app
solo consulta otros proveedores y tus propias direcciones cuando los activas o los introduces. Tus
propias direcciones se eliminan deslizando hacia la izquierda.

### El estado de servicios muestra «Accesible», pero el proveedor tiene problemas.
Para una dirección que añades tú mismo, la app al principio solo puede comprobar si la página
responde. Reconoce automáticamente muchas páginas de estado y muestra sus avisos. Para otras,
introduce además la dirección de un feed RSS o Atom de la página de estado (solo `https`). La app
estima por el texto de un aviso si se trata de una interrupción, por lo que una indicación puede ser
a veces demasiado prudente o faltar. Para los proveedores de la lista, el icono junto al servicio
abre la página de estado del proveedor.

### ¿Cómo funciona el acceso al router?
Es opcional y está pensado para routers FRITZ!Box. Introduces la dirección, el nombre de usuario y la
contraseña. La app los usa para leer la lista de dispositivos directamente de tu FRITZ!Box. La
contraseña se guarda en el llavero de tu dispositivo y solo se envía a tu propio router. En la
FRITZ!Box debe estar permitido el acceso para aplicaciones (TR-064).

### La app se cierra o muestra algo incorrecto.
Cuéntanos qué hiciste justo antes del cierre. El informe de errores ayuda:
*Ajustes → Privacidad y seguridad → Análisis y mejoras → Datos de análisis*, entrada «NetScanner».
