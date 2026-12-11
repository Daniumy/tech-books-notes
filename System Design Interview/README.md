# System Design Interview — Alex Xu

<p align="center">
  <img src="cover.jpg" alt="Portada de System Design Interview: An Insider's Guide, de Alex Xu" width="250">
</p>

> **Antes de nada:** esto es una versión "bonita" de mis notas reales. El texto original,
> con las prisas, las faltas y las ideas a medio cocinar, está en [`my_notes.md`](my_notes.md).
> Aquí he pasado todo por AI para ordenarlo y que se lea bien en GitHub, pero las opiniones,
> los ejemplos y los _"esto es muy nicho, me lo salto"_ son míos. Si algo suena demasiado
> pulido, desconfía: probablemente no lo escribí así la primera vez.

Notas de *System Design Interview: An Insider's Guide* de **Alex Xu**, en español y en mis
propias palabras, mientras iba leyendo. No están todos los capítulos, solo los que me
parecieron interesantes o los que quería recordar.

Una carpeta por libro. De momento solo he leído el volumen 1; si algún día leo el 2, lo
meto en su propia subcarpeta.

| Cap. | Tema |
| --- | --- |
| [1](#capítulo-1--de-cero-a-millones-de-usuarios) | De cero a millones de usuarios |
| [2](#capítulo-2--estimaciones-de-capacidad) | Estimaciones de capacidad |
| [3](#capítulo-3--cómo-es-la-entrevista-leído-por-encima) | Cómo es la entrevista |
| [4](#capítulo-4--diseño-de-un-limitador-de-tráfico) | Rate limiter |
| [5](#capítulo-5--hash-consistente) | Hash consistente |
| [6](#capítulo-6--almacén-clave-valor) | Almacén clave-valor |
| [7](#capítulo-7--generador-de-ids-únicos) | Generador de IDs únicos |
| [8](#capítulo-8--acortador-de-urls) | Acortador de URLs |
| [9](#capítulo-9--rastreadores-web) | Rastreadores web |
| [10](#capítulo-10--sistema-de-notificaciones) | Sistema de notificaciones |
| [14](#capítulo-14--youtube) | YouTube |

---

## Capítulo 1 — De cero a millones de usuarios

- **DNS** traduce el dominio a una IP y a esa IP se le pide un `GET` HTTP de la página.
- Cuando crecen los usuarios, separas la **capa web** de la **base de datos** en servidores distintos.
- **SQL** = base de datos relacional (Postgres, MySQL, Oracle). Permite `JOIN`, cosa que las
  NoSQL tipo MongoDB no hacen.
- **¿Cuándo tiene sentido una NoSQL?**
  - Cuando necesitas latencia ultrabaja.
  - Cuando los datos no son estructurados ni relacionales: por ejemplo, un objeto usuario que
    a veces tiene `rol` y otras no. En SQL eso te obliga a tablas extra o a tocar el esquema.
  - Cuando tienes muchísimos datos y necesitas escalar en horizontal. Comprar otro servidor de
    1 TB es más fácil que subir el actual a 2 TB. En SQL también se puede, pero a gran escala
    la comunicación entre tablas repartidas en servidores distintos se complica mucho.
- **Balanceador de carga:** reparte a los usuarios entre servidores y, si uno cae, el resto sigue.
- Las bases de datos también escalan: **replicación** con una maestra que recibe los `write` y
  varias esclavas que sirven los `read`. Ganas rendimiento, seguridad (réplicas en sitios
  distintos) y uptime. El balanceador decide: si cae la maestra, una esclava asciende; si cae
  una esclava, se reparten las peticiones entre las demás mientras se repone.
- **Caché** para mejorar los tiempos de respuesta. Los modelos típicos:
  - **Cache-aside:** en un *cache miss* la DB responde a la app y es la app la que escribe en caché.
  - **Read-through:** es la propia caché la que va a la DB y se rellena.
  - Ambos funcionan bien con muchas lecturas. Para cargas de escritura pesadas hay otros
    modelos, pero aquí no los toca.
- El caché brilla cuando **lees mucho y escribes poco**. Buena práctica: política de caducidad.
  Un único servidor de caché es un punto único de fallo, así que mejor varios. Si una caché se
  llena, hay que expulsar algo: normalmente el **menos usado recientemente (LRU)**, aunque
  también existen LFU y FIFO.
- **CDN:** red de servidores repartidos geográficamente para servir contenido estático
  (imágenes, vídeo, `.css`, `.js`). Pides `https://mysite.cloudfront.net/logo.jpg`, se busca en
  la CDN más cercana y, si no está en su caché, la CDN pide el archivo al origen y lo guarda
  según el TTL.
- Con centros de datos en varias zonas hay herramientas como **GeoDNS** que mandan cada usuario
  al centro más cercano.
- **Colas de mensajes:** la arquitectura preferida para apps escalables y fiables, sobre todo
  por el desacoplamiento: el emisor puede publicar aunque el suscriptor no esté disponible.
- Al crecer los datos toca **escalar la DB**: vertical (más caro, con techo y punto único de
  fallo) u horizontal. Aquí entra el **sharding**: eliges una clave de fragmentación, p. ej.
  `userid % 4`, para decidir a qué shard va cada usuario y a cuál van sus peticiones. Ojo con
  las celebridades: generan muchísimos más *fetches* que un usuario normal.

![Diagrama del sistema final del capítulo 1](image.png)

- **Conclusión:** este capítulo asienta las bases para pasar del millón de usuarios. Si no
  entiendes esto bien, las complicaciones de los capítulos siguientes no se entienden.

## Capítulo 2 — Estimaciones de capacidad

- En las entrevistas a veces te piden calcular requisitos de capacidad o rendimiento, así que
  conviene tener los órdenes de magnitud en la cabeza:
  - caché L1 ≈ **1 ns**
  - caché L2 ≈ **7 ns**
  - disco ≈ **milisegundos**
  - leer 2 KB de red a 1 Gbps ≈ **50 ns**
  - California → Holanda ≈ **150 ms** (una punta a otra del mundo)
- La mayoría de servicios van entre **99 % y 100 %** de disponibilidad. Amazon, Google y
  Microsoft exigen un **99.9 %** de uptime.
- El capítulo te enseña a calcular rápido y de cabeza. Ejemplo con un tweet: 140 caracteres ≈
  140 bytes, más el ID (64 bytes), y si lleva archivo, 1 MB. Con 150 millones de tweets al día
  estimas una media y te salen unos **30 TB de escrituras al día**. A partir de ahí decides.
  Lo importante no es el número exacto, es tener un **proceso mental lógico**.
- Otro ejemplo, Twitter: 300 M de usuarios activos, 150 M entran a diario y suben 2 posts de
  media. `150M × 2 / 24 / 3600 ≈ 3500 QPS`. En un día movido, el pico puede ser **2× ≈ 7000 QPS**.

## Capítulo 3 — Cómo es la entrevista (leído por encima)

> Lo leo muy por encima: no pretendo preparar una entrevista, solo aprender bases de diseño.

- Casi nunca hay una única respuesta correcta.
- El entrevistado **debe preguntar**: cuántos usuarios tiene el producto, a qué ritmo crece la
  empresa, qué stack usan hoy. Ejemplo: "diseña un sistema de suscripción a noticias" →
  ¿móvil, web o ambas?, ¿la característica más importante?, ¿orden cronológico u otro?,
  ¿cuántos amigos máximo por usuario?, ¿tráfico diario?, ¿las noticias son solo texto?
- Trata al entrevistador como a un **compañero** con el que diseñas. Dibuja los componentes
  clave: API, servidor web, almacenamiento de datos, caché, CDNs, cola de mensajes…

## Capítulo 4 — Diseño de un limitador de tráfico

- Limitar el tráfico sirve para: evitar quedarte sin recursos (por ejemplo, por un DDoS),
  reducir costes y no sobrecargar los servidores.
- **¿Dónde va el limitador?** En el cliente no: se puede *bypasear*. En el servidor sí, o como
  middleware. Un sitio habitual es el **API Gateway**, que ya limita velocidad, gestiona SSL,
  auth, whitelists de IPs…
- ¿API Gateway o dentro del servidor? Depende de:
  1. si el stack permite implementarlo de forma eficaz en el servidor;
  2. qué necesita el negocio (el gateway tiene opciones más limitadas; en tu servidor tienes
     libertad total);
  3. si ya hay microservicios con APIs montadas (p. ej. de autenticación), añadir el limitador
     ahí es más sencillo;
  4. hacer uno propio cuesta tiempo y gente, según los recursos de la empresa.
- **Algoritmos:**
  - **Token bucket:** un cubo que permite X peticiones. Normalmente hay un cubo por
    funcionalidad: 1 tweet/seg, 150 amigos/día, X me gusta…
  - **Ventana fija:** p. ej. 3 peticiones/segundo. Intuitivo, pero se le dan mal los picos
    repentinos: con 6 req/min, 3 pueden llegar en el segundo 59 y 3 en el 01, o sea 6 en dos
    segundos aunque caigan en "minutos distintos".
  - **Ventana deslizante** (variante que guarda el timestamp de la última petición): más
    precisa, pero consume más memoria, porque guarda la marca de tiempo incluso de las
    peticiones rechazadas.
- **¿Dónde guardo los contadores?** En disco/DB ni de broma. **Redis** es lo popular.
- Habrá condiciones de carrera. Hay soluciones (scripts de Lua, sorted sets en Redis), pero no
  indago en ellas.
- Y como un solo limitador también es punto único de fallo, habrá **varios**, todos apoyados en
  el mismo almacén de datos centralizado (Redis) para llevar el contador por usuario/función.

## Capítulo 5 — Hash consistente

- Para escalar en horizontal hay que repartir peticiones de forma **uniforme** entre servidores.
  Lo típico es `hash MOD N`: con 4 servidores, `hash % 4` te da el índice. Funciona bien si el
  número de servidores es fijo y los datos están bien repartidos. Si de 4 cae uno y pasan a 3,
  el reparto deja de ser uniforme. Para eso está el **hash consistente**.
- El hash consistente es un **anillo** de números, p. ej. de 0 a `2^160 − 1`. Con una función
  como SHA-1 calculas un punto en ese reloj para cada servidor (según su IP o nombre) y otro
  para cada petición: se la queda el servidor más cercano en el anillo. Si cae un servidor, sus
  datos pasan al siguiente; si entra uno nuevo, se queda con los datos más cercanos.
- **Problema:** por puro azar, algunos servidores pueden acumular demasiados datos.
- **Solución:** **nodos virtuales**, que son referencias al servidor original repartidas en
  zonas aleatorias del anillo. Reducen mucho la aleatoriedad: si un dato cae cerca de una
  referencia, es como si hubiera caído cerca del nodo original.

## Capítulo 6 — Almacén clave-valor

- Es el diseño que hay detrás de las bases de datos no relacionales. Se usa por rendimiento, y
  las claves cortas son preferibles.
- No existe el diseño perfecto: todo diseño cede en lectura, escritura o memoria. Además hay
  que buscar el equilibrio entre consistencia y disponibilidad.
- **Requisitos:** pares clave-valor muy pequeños (máx. 10 KB), muchísimos datos, prioridad a
  **alta disponibilidad** (responder rápido incluso con fallos, añadiendo servidores de forma
  automática), consistencia ajustable y baja latencia.
- **Teorema CAP:** en un sistema distribuido no puedes tener las tres a la vez:
  - **Consistencia:** los mismos datos en todos los nodos.
  - **Disponibilidad:** siempre hay respuesta, aunque haya nodos caídos.
  - **Tolerancia a particiones:** el sistema sigue funcionando si se corta la comunicación
    entre dos nodos.
- Ejemplo: 3 servidores, el 3 no puede hablar con el 1 y el 2 (partición). Si priorizas
  consistencia, bloqueas escrituras en 1 y 2 (un banco necesita esto). Si priorizas
  disponibilidad, el sistema sigue aceptando lecturas aunque devuelva datos obsoletos, porque lo
  que se cambió en el 3 no llegó a propagarse.
- Ajustando cuántas escrituras/lecturas deben confirmar distintos nodos, el sistema va más
  rápido o es más consistente. Si necesitas `N` confirmaciones por escritura pero `1` por
  lectura, está pensado para lecturas rápidas. Si `W + R > N`, hay **consistencia fuerte**.
- La réplica da alta disponibilidad, pero puede dar inconsistencias entre réplicas. Se resuelve
  con **versionado**: cada modificación de un dato es una versión.

## Capítulo 7 — Generador de IDs únicos

- **Requisitos que confirma el entrevistador:** ID único y ordenable, que crezca con el tiempo
  (no necesariamente de 1 en 1), solo números, 64 bits, y capaz de generar **10 000 IDs/seg**.
- **Replicación multi-maestro:** usa el autoincremento de la propia DB, pero sumando `n` (el
  número de servidores DB) en vez de 1. Servidor 1: 1, 4, 7…; servidor 2: 2, 5, 8…; servidor 3:
  3, 6, 9… **Problema:** no crece con el tiempo, y nos lo han pedido.
- **UUID:** identificador de 128 bits, sencillo y sin coordinación entre servidores. Con mil
  millones de UUIDs por segundo, haría falta el 50 % de probabilidad de duplicado tras 100 años.
  **Problemas:** no crece con el tiempo, se pasa de los 64 bits y es alfanumérico.
- **Servidor de tickets:** un único servidor que reparte los IDs. **Problema:** cuello de botella.
- **Snowflake** (el bueno):
  - 1 bit reservado a 0
  - 41 bits de timestamp
  - 5 bits de ID de centro de datos → `2^5 = 32` centros
  - 5 bits de ID de máquina → `2^5 = 32` máquinas por centro
  - 12 bits de número de serie, que se incrementa en 1 por máquina y vuelve a 0 cada segundo
  - **Duda que me queda:** ¿qué pasa cuando se agoten los 69 años del timestamp en
    milisegundos? ¿Entra en juego el bit reservado, se cambia el epoch? ¿Y los IDs antiguos?

## Capítulo 8 — Acortador de URLs

- **Requisitos:** 100 M de URLs nuevas al día, cuanto más cortas mejor, combinación alfanumérica,
  sin poder borrar ni actualizar. 100 M/día ≈ **1160 escrituras/seg**; con 10 lecturas por link,
  **11 600 lecturas/seg**. Si el servicio dura 10 años: **365 mil millones** de registros. Con
  una URL media de 100 caracteres, unos **365 TB** de almacenamiento.
- **Diseño de alto nivel:** un `POST` crea la URL corta y un `GET` la resuelve. El `GET` puede
  responder con:
  - **301 (permanente):** el navegador cachea y va directo a la URL larga. Malo para analytics:
    dejas de ver clics, origen, etc.
  - **302 (temporal):** no se cachea, así que todas las visitas pasan por tu servidor.
- Sería tentador tratarlo todo como una **tabla hash**, pero es caro en memoria y el espacio es
  limitado. Mejor guardar la relación URL larga ↔ corta en una **base de datos relacional**.
- **Longitud del hash:** queremos hasta 365 mil millones de URLs y el alfabeto alfanumérico
  tiene 62 caracteres. `62^6 = 56 mil millones` (no llega), `62^7 = 3,5 billones` (de sobra).
  Así que hacen falta **7 caracteres**.
- Funciones conocidas como **crc32, md5 o sha-1** generan más de 7 caracteres. Podrías quedarte
  con los 7 primeros, pero entonces hay riesgo de **colisiones**.
- **Conversión a base62:** útil para transformar el ID autoincremental de cada entrada. Por
  ejemplo, `ejemplo.com` → id `125421344` en la DB → en base62 → `8ufOU`.

## Capítulo 9 — Rastreadores web

- El propósito típico es **indexar para un buscador**. El rastreador recoge **mil millones de
  páginas al mes**, solo HTML, y guarda el HTML un máximo de **5 años**.
- Números: **400 páginas/seg** (pico de 800 = 2×), páginas de **500 KB** de media →
  **500 TB al mes** → **30 PB** de contenido en 5 años.

![Diseño del rastreador web](image-1.png)

- El diseño de la imagen es bastante intuitivo: el contenido más popular se guarda en memoria y
  el resto en disco.
- **Aquí paro.** Lo he leído, pero la mayoría del texto es muy nicho: menciona por encima DFS
  vs. BFS para recorrer el grafo de la web y detalles muy específicos de cómo explorar URLs.

> A partir de aquí hay 5 capítulos más. Solo voy a leer los que me parecen más interesantes.

## Capítulo 10 — Sistema de notificaciones

- **Requisitos:** en tiempo real, lo más rápido posible. iOS, Android y PC. Se disparan desde
  las apps cliente o se programan en el servidor, y el usuario puede darse de baja. Volumen:
  **10 M push/día**, **1 M SMS/día** y **5 M emails/día**.
- **Alto nivel:**
  - **iOS:** un provider crea la solicitud y la manda a **APNs** de Apple, que la entrega al
    dispositivo.
  - **Android:** igual pero con **Firebase Cloud Messaging (FCM)**.
  - **SMS:** normalmente servicios de terceros, que ocupan el lugar del intermediario del
    sistema operativo.
  - **Email:** también de terceros (SendGrid, Mailchimp…) o servidores propios, según la empresa.

![Diseño inicial del sistema de notificaciones](image-2.png)

- La clave del diseño son las **colas de mensajes**.
- **Fiabilidad:** las notificaciones no pueden perderse. Pueden retrasarse o reordenarse, pero
  no desaparecer. Por eso los workers que consumen de la cola deben:
  - registrar (loguear) la notificación en una base de datos, y
  - implementar un sistema de **reintentos**.
- **Duplicados:** en sistemas distribuidos es normal generarlos. Cuando llega una petición de
  notificación se comprueba su **ID** para intentar evitarlos.

![Diseño final del sistema de notificaciones](image-3.png)

## Capítulo 14 — YouTube

- **Alcance:** solo subir y ver vídeos, en móvil, navegador y smart TV. **5 M de usuarios
  activos diarios** que ven 5 vídeos al día; un **10 %** sube un vídeo al día, de **300 MB** de
  media. Usuarios internacionales, la mayoría de resoluciones y formatos, cifrado obligatorio y
  **1 GB** de tamaño máximo por vídeo.
- **Almacenamiento:** ~**150 TB de vídeos al día**. Como se ven en todo el mundo, hace falta una
  **CDN**. Con precios de CDN de Amazon: `5M × 5 vídeos × 300 MB × 0,02 $` ≈ **150 000 $/día**.
- La "entrevista" pedía centrarse en **subir** y **transmitir** vídeo. Empiezo por la subida:

![Flujo de subida de vídeo](image-4.png)

- De la imagen destaco: hay caché y base de datos de **metadatos** de los vídeos, y servidores
  dedicados a la **transcodificación**.
- **Flujo de subida:**
  1. El vídeo se sube y se guarda **en crudo** en disco.
  2. El servidor de transcodificación lo recupera y lo transcodifica.
  3. Al terminar, se avisa y se distribuye el vídeo a la **CDN**, y se actualizan la base de
     datos de metadatos y la caché.
  4. Se notifica al cliente que el vídeo se ha subido correctamente.
- **Transmisión:** cuando clicas un vídeo suele empezar al instante, ¿cómo funciona realmente?
  … y a partir de aquí el capítulo se vuelve **MUY** nicho y no me interesa. *Skip*.

---

## Aviso

No tengo relación con el autor ni la editorial. Son notas personales y pueden contener
malentendidos. Si te estás preparando una entrevista, lee el libro.
