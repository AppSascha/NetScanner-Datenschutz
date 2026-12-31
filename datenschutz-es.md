---
title: Política de privacidad – NetScanner
---

# Política de privacidad – NetScanner (iPhone, iPad y Mac)

*Esta es una traducción del original en alemán, [Datenschutzerklärung](datenschutz). En caso de duda, prevalece la versión alemana.*

Última actualización: 19 de noviembre de 2026

## 1. Responsable

Sascha Z.
Wilhelmhofallee 68, 47799 Krefeld, Alemania
Correo electrónico: app.sascha@icloud.com

## 2. Principio

NetScanner no recopila, almacena ni transmite datos personales al desarrollador. No hay cuentas de
usuario, ni publicidad, ni seguimiento, ni servicios de análisis o de informes de errores de terceros.
Todos los resultados de un escaneo de red se quedan en tu dispositivo.

## 3. Qué procesa la app en tu dispositivo

- **Escaneo de red:** direcciones IP, nombres de host, tiempos de respuesta, puertos abiertos,
  direcciones MAC y datos del fabricante de los dispositivos de tu red local. Los datos se mantienen
  en memoria para mostrarlos. Además, tras un escaneo la app añade una entrada al historial de
  escaneos (ver más abajo). Si exportas resultados (CSV, PDF o JSON), tú decides adónde va el archivo.
- **Historial de escaneos y «Mis dispositivos»:** tras cada escaneo, la app guarda en tu dispositivo
  qué dispositivos (dirección IP, dirección MAC, nombre, fabricante) se encontraron en qué red y a qué
  hora, para poder detectar dispositivos nuevos y desaparecidos. También guarda títulos, notas y
  marcas («fijado», «dispositivo conocido»), así como los nombres y notas de dispositivos que tú
  introduces. Se conservan los últimos 50 escaneos por red y como máximo 200 en total; los escaneos
  fijados se conservan siempre. Los datos solo están en la carpeta protegida de la app en tu
  dispositivo (sin sincronización con iCloud, sin transmisión). Puedes borrar escaneos sueltos, el
  historial de una red y entradas de dispositivos en la app; al eliminar la app se borra todo.
- **Red local:** la app necesita el permiso «Red local» (iOS o macOS) para encontrar dispositivos en
  tu red doméstica. El escaneo envía solicitudes ping, TCP y UDP (por ejemplo, mDNS, NetBIOS, SSDP) a
  direcciones de tu propia red para encontrar dispositivos activos, nombres y fabricantes. Estas
  solicitudes no salen de tu red.
- **Herramientas de red:** ping, consulta DNS, traceroute (también por IPv6), comprobación de
  puertos, comprobación web, comprobación de correo, navegador Bonjour, Wake-on-LAN, calculadora de
  subredes, test de velocidad e «IP pública» solo se ejecutan cuando tú las inicias. Sus resultados
  (por ejemplo, tiempos de respuesta, ruta, certificado, puertos) solo se mantienen en memoria para
  mostrarlos. La excepción es el test de velocidad: la app guarda sus resultados (hora, descarga,
  subida, latencia, tipo de conexión, ubicación del servidor de medición) como historial de tests de
  velocidad en tu dispositivo (hasta 200 entradas, que puedes borrar una a una o todas a la vez), así
  como el estilo de visualización elegido (indicador o barras).
- **Estado de servicios (iPhone, iPad y Mac):** la app guarda en tu dispositivo las direcciones que
  añades tú mismo (incluida la dirección de un feed RSS o Atom) y tu selección de proveedores
  adicionales. Los resultados (accesibilidad, avisos de los proveedores) solo se mantienen en memoria
  para mostrarlos. Puedes eliminar tus propias direcciones en cualquier momento.
- **Widgets y controles (iPhone y iPad):** el widget de red y el widget de test de velocidad muestran
  la última dirección IP pública conocida, la hora y el número de dispositivos del último escaneo y
  la última medición del test de velocidad. Para ello, la app guarda estos valores en un archivo de la
  carpeta compartida (App Group) de la app y el widget en tu dispositivo. Otras apps no pueden acceder
  a él. Los controles del Centro de control solo abren la app. La sección 4 describe cómo los widgets
  envían solicitudes a internet.
- **Siri y Atajos:** las acciones de la app (por ejemplo, escaneo, ping, test de velocidad,
  traceroute, IP pública) se ejecutan en tu dispositivo. La app devuelve su resultado a Siri o a la
  app Atajos; lo que hagas con él depende de ti.
- **Información Wi-Fi y ubicación (iPhone, iPad y Mac):** para mostrar el nombre de la red Wi-Fi y la
  calidad de la conexión, el sistema (iOS o macOS) exige el permiso «Ubicación» (mientras se usa la
  app). La app no lee coordenadas de ubicación y no guarda ni transmite ninguna ubicación.
- **Acceso al router (opcional, iPhone, iPad y Mac):** si introduces la dirección, el nombre de
  usuario y la contraseña de tu router, la app lee la lista de dispositivos directamente de tu router.
  Los datos de acceso solo se guardan en tu dispositivo (las contraseñas en el llavero de iOS o macOS)
  y solo se envían a tu propio router.
- **Versión para Mac:** la app para Mac ofrece las mismas funciones que la app para iPhone y iPad
  (escaneo de red, herramientas de red, indicador Wi-Fi, acceso al router), sin widgets, pero con un
  icono en la barra de menús que muestra la dirección IP pública, el último escaneo y acciones
  rápidas. Al abrirlo, la app consulta la dirección IP pública (ver sección 4). A petición, la app se
  abre al iniciar sesión (interruptor en el icono de la barra de menús; macOS la muestra en «Ítems de
  inicio», donde puedes desactivarla en cualquier momento) y sigue funcionando en segundo plano para
  que el icono de la barra de menús siga visible. La app se ejecuta en el sandbox de apps de macOS.
  Obtiene las direcciones MAC de Bonjour, UPnP, NetBIOS o de la lista de dispositivos del router; no
  lee la tabla ARP del Mac.

## 4. Solicitudes a servicios externos

Para las funciones «IP pública» (incluida la indicación del proveedor), «Test de velocidad» y «Estado
de servicios», y para los widgets, la app envía solicitudes a servicios de internet. Por motivos
técnicos, estos servicios ven tu dirección IP pública:

| Servicio | Finalidad |
|---|---|
| ipify.org (api.ipify.org, api6.ipify.org) | Determinar tu dirección IPv4/IPv6 pública |
| ipwho.is, con ipinfo.io como alternativa | Asignar la IP pública a un proveedor (ISP), número AS y ubicación aproximada |
| Measurement Lab (M-Lab): locate.measurementlab.net y el servidor de medición asignado desde allí | Test de velocidad: encontrar el servidor más cercano y medir descarga, subida y latencia con el test abierto NDT7 |
| Páginas de estado y servicios de los proveedores del estado de servicios (ver más abajo) | Obtener avisos de estado y comprobar la accesibilidad |

Estas solicitudes se producen cuando abres o actualizas la herramienta «IP pública» (también con el
botón de actualizar del widget de red o al abrir el icono de la barra de menús en el Mac) o tocas
«Iniciar» en el test de velocidad o «Iniciar test» en el widget de test de velocidad. **Excepción,
widget de red:** mientras tengas el widget de red en la pantalla de inicio, en la pantalla bloqueada o
en la vista Hoy, consulta tu dirección IPv4 pública en ipify.org aproximadamente cada 30 minutos (iOS
decide el momento exacto), incluso sin que la app esté abierta, para mantenerla actualizada. Esta
solicitud en segundo plano solo va a ipify.org, no a ipwho.is, ipinfo.io ni Measurement Lab. Termina
cuando eliminas el widget. No se envían otros datos (nombre, ID del dispositivo, datos de red). Los
servicios son operados por terceros. A su tratamiento de datos se aplican sus propias políticas de
privacidad.

**Estado de servicios (iPhone, iPad y Mac):** la herramienta obtiene, directamente desde tu
dispositivo, las páginas de estado e interfaces públicas de los proveedores de la lista y comprueba si
sus servicios están accesibles. En la selección fija son Microsoft (Microsoft 365, Azure), Apple,
Google (Workspace, Cloud), Amazon Web Services, Cloudflare, Slack, Zoom, Cisco Webex, TeamViewer,
GoTo, Atlassian, Dropbox, GitHub, GitLab, Docker, Anthropic, OpenAI, 1Password y Bitwarden. La app
solo consulta otros proveedores del catálogo «Añadir más proveedores», así como direcciones y
direcciones de feeds que introduces tú mismo, cuando los activas o los introduces. Además, la app usa
una solicitud a gstatic.com (Google) y otra a apple.com para comprobar si tu dispositivo tiene
internet. Las solicitudes se producen cuando abres la herramienta por primera vez, tocas «Comprobar
ahora» o añades un proveedor o una dirección. Por motivos técnicos, los proveedores ven tu dirección
IP pública y la solicitud de la app (identificador «NetScanner»). No se envían otros datos (nombre, ID
del dispositivo, datos de red) y el desarrollador no recibe nada de ello. Los textos de los avisos
proceden del proveedor correspondiente y solo se muestran. Los proveedores operan sus servicios ellos
mismos; a su tratamiento de datos se aplican sus propias políticas de privacidad.

**Test de velocidad y Measurement Lab:** un test de velocidad transfiere datos de prueba durante unos
10 segundos en descarga y otros tantos en subida. Según tu conexión, son varios cientos de megabytes;
en una red móvil puede consumir tu volumen de datos. Según su propia política de privacidad,
Measurement Lab conserva los resultados de sus mediciones de forma indefinida y los publica como datos
de investigación abiertos. Esto incluye tu dirección IP y la fecha y hora de la medición. El test de
velocidad solo se inicia cuando tocas o haces clic en «Iniciar» o tocas «Iniciar test» en el widget de
test de velocidad, y la app indica esta publicación en la ventana del test de velocidad. El widget de
test de velocidad realiza la misma medición; nunca la inicia por sí solo. Si no lo deseas, no inicies
el test de velocidad. Encontrarás detalles e información sobre el ejercicio de tus derechos en
<https://www.measurementlab.net/privacy/>.

**Ping, consulta DNS, traceroute, comprobación de puertos, comprobación web y comprobación de
correo:** con estas herramientas, la app envía solicitudes al destino que introduces (la comprobación
web abre una conexión y lee el certificado TLS y las cabeceras HTTP) y, en el caso de traceroute, a los
routers del camino. La resolución de nombres la realiza el servidor DNS de tu red. Estas solicitudes
van directamente desde tu dispositivo al destino correspondiente y no al desarrollador.

**Comprobación de correo:** la app consulta los registros DNS del dominio que introduces (MX, SPF,
DKIM, DMARC, MTA-STS, TLS-RPT y BIMI). Estas consultas pasan por el servidor DNS de tu red, que puede
verlas; el desarrollador no puede verlas. Si el dominio tiene una política MTA-STS, la app la descarga
por HTTPS de la dirección `mta-sts.<dominio>` del dominio introducido. No se transmiten otros datos y
los resultados solo se mantienen en memoria para mostrarlos.

La base jurídica es el art. 6, apartado 1, letra b) del RGPD (prestación de la función que has
solicitado o configurado, por ejemplo el widget).

## 5. Sin cesión, sin seguimiento

El desarrollador no recibe datos de la app. No hay seguimiento en el sentido de la transparencia de
seguimiento de apps (App Tracking Transparency) de Apple.

## 6. Tus derechos

Como el desarrollador no trata datos personales, no puede darte información sobre ellos. Puedes
revocar en cualquier momento los permisos concedidos en los ajustes de iOS o macOS y eliminar la app,
lo que borra todos los datos guardados localmente. Tienes los derechos que establece el RGPD (acceso,
rectificación, supresión, limitación, oposición, reclamación ante una autoridad de control).

## 7. Cambios

Si la app se amplía con funciones que transmitan datos, esta política se adaptará previamente.

## 8. Aviso legal

Identificación del proveedor: [Aviso legal](impressum-es).
