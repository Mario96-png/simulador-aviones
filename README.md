# Altis

Simulador de vuelo 3D en el navegador: un valle, tres aviones, desafíos con medallas, escuela,
emergencia, bomberos, clima, estaciones, cabina, radio y repetición.

Jugar: https://mario96-png.github.io/simulador-aviones/

No hay cuentas, pagos ni anuncios. El progreso se guarda en el navegador (`localStorage`).

## Archivos

- `index.html` — el juego completo (código, estilos y tipografías). Es el único archivo de código.
- `models/avioneta.b64`, `models/caza.b64`, `models/jet.b64` — los tres aviones (modelos CC0 de tevy.dev).
- `models/basis_transcoder.js.b64`, `models/basis_transcoder.wasm.b64` — descompresor de texturas.

El juego no descarga nada de otras webs: todo sale de esta carpeta, con rutas relativas.

## Controles

| Acción | Teclado | Pantalla táctil |
| --- | --- | --- |
| Morro arriba / abajo, alabeo | Flechas o W A S D | Palanca izquierda |
| Timón | Q / E | Botones Q y E |
| Potencia | Mayús / Ctrl, o + / − | + / − |
| Turbo en vuelo · frenos en tierra | Espacio | Turbo Freno |
| Flaps (tres posiciones) | Z | Flaps |
| Tren de aterrizaje (caza y jet) | X | Tren |
| Cámara (exterior, lejana, cabina, libre) | C | Vista |
| Humo acrobático | V | Humo |
| Soltar carga o agua | B | Soltar |
| Radio de torre | Y | Radio |
| Clima · estación | K · U | Menú → Mundo |
| Viento · hora | G · N | Menú → Mundo |
| Avión | 1 · 2 · 3 | Menú → Avión o Hangar |
| Reiniciar · pista · aproximación | R · T · L | Menú → Vuelo libre |
| Repetición de los últimos 40 s | . (punto) | Menú → Ajustes → Repetición |
| Menú / pausa · lista de controles | P o Esc · H | Botones de arriba |
| Sonido · música · pantalla completa · modo foto | M · J · F · O | Botones de arriba / Ajustes |

En el navegador, Ctrl + W cierra la pestaña: si bajas potencia con Ctrl mientras picas con W, usa
la tecla − para la potencia. En modo CrazyGames no hay tecla F ni botón de pantalla completa (la
pone la plataforma) y Escape no se usa.

También funciona con mando: palanca izquierda para pilotar y gatillos para la potencia.

El menú, de arriba abajo: **Misiones del día**, **Vuelo libre**, **Misiones cortas**,
**Desafíos**, **Carrera**, **Modo instructor**, **Piloto** (Cuaderno de vuelo, Logros, Hangar),
**Avión**, **Mundo** y **Ajustes** (Asistencia, Música, Voz de torre, Controles, Repetición, Idioma).

## Primer vuelo

Quien entra por primera vez no ve el menú: ve una tarjeta con un botón, **Volar ahora**. Con ese
único clic empieza en el aire con un objetivo corto —pasar tres anillos valle abajo, menos de un
minuto— y con la ayuda de controles en pantalla (teclas o botones táctiles, según el dispositivo),
que se quita con «Saltar ayuda». Al pasar el tercer anillo no hay panel: gana el distintivo
«Primer vuelo» y sigue en vuelo libre. La tarjeta también tiene «Ver el menú».

Quien ya ha jugado (tiene progreso guardado, o abrió el menú alguna vez) ve el menú de siempre al
abrir, con las misiones del día arriba y marcadas si ya están hechas.

## Medición anónima

El juego apunta, **solo en el navegador del jugador**, seis tipos de evento:

| Evento | Cuándo se apunta |
| --- | --- |
| `visit` | Al cargar la página. |
| `flight_start` | Al empezar un vuelo (pista, aire, aproximación o un desafío). |
| `challenge_start` | Al empezar un desafío. |
| `challenge_end` | Al terminar un desafío (`ok`) o fallarlo (`fail`). |
| `crash` | En cada choque, con su causa (`tierra`, `agua`, `globo`, `velocidad`, `trafico`). |
| `abandon` | Al cerrar la página sin haber llegado a volar: `menu` (no empezó) o `runway` (en pista sin despegar). |

No se pide ni se guarda nombre, correo ni ningún identificador de jugador. Con cada evento solo va
la fecha y datos del juego (avión, desafío, causa). La visita apunta además el idioma del navegador
(dos letras), el tamaño de la ventana y si la pantalla es táctil.

- **Dónde está:** `localStorage`, clave `altis.metrics.v1` (últimos 500 eventos y totales).
- **Cómo verlo:** abre el juego con `?diag=1` al final de la dirección
  (`https://mario96-png.github.io/simulador-aviones/?diag=1`). La pantalla muestra totales,
  porcentajes, desgloses y los últimos eventos, y permite descargar un JSON o borrar los datos.
  Abrir esa pantalla no cuenta como visita.
- **Envío a un servidor: apagado.** El código está preparado en `index.html` (busca
  `METRICS_REMOTE`): hoy vale `{ enabled: false, endpoint: "" }` y el juego no hace ninguna
  petición. Para activarlo habría que poner una dirección propia en `endpoint` y `enabled: true`;
  antes de hacerlo hay que avisar al jugador en la página y, donde la ley lo exija, pedir su
  consentimiento.

## Idiomas

El juego está en **español** e **inglés**. El idioma inicial sigue al navegador (español si el
navegador está en español; inglés en los demás casos). Se cambia en **Menú → Ajustes → Idioma**; la
elección se guarda en `localStorage` (`altis.lang`) y la página se recarga. Para forzar un idioma
en un enlace: `?lang=en` o `?lang=es`. En modo CrazyGames el idioma inicial no sale del navegador
sino del `locale` del SDK y, si no lo hay, es inglés.

Están traducidos el menú, los desafíos, los avisos, la radio de torre (texto y voz), la cabina, la
lista de controles, los logros y los resultados. La pantalla de diagnóstico se queda en español.

En `index.html` el español es el idioma del código; el diccionario inglés es el objeto `EN` y los
textos pasan por la función `T`.

## Móvil y pantalla táctil

En pantallas táctiles aparecen una palanca (izquierda) y botones (derecha): Flaps, Tren, Vista,
Humo, Soltar, Radio, − y + de potencia y Turbo/Freno. Los avisos nombran esos botones en vez de las
teclas. En móvil en horizontal la cabina, la radio y los avisos se encogen para no taparse.

## Misiones cortas y fantasma

Cuatro misiones de unos 3 a 5 minutos (Menú → Misiones cortas), todas con la avioneta, en el
mismo valle y con mecánicas que ya existían. Cada una guarda su mejor marca y su medalla.

| Misión | Qué hay que hacer | Marca |
| --- | --- | --- |
| Correo del valle | Despegar, soltar una saca en cada uno de los tres destinos y volver a aterrizar. | Tiempo |
| Rescate en el lago | Pasar rozando el agua sobre tres balsas y aterrizar en la pista. | Tiempo |
| Reportaje del valle | Cinco encuadres: puente, faro, lago norte, torre y lago sur. Puntúa lo centrado que pasas. | Puntos |
| Aterrizaje con viento | Rodear el faro y aterrizar con viento cruzado de 12 m/s. Puntúa la toma. | Puntos |

**Fantasma.** En los circuitos de anillos ya había un avión translúcido que repetía tu mejor
vuelta. Ahora sale también en las cuatro misiones cortas: en cuanto hay una marca guardada, el
siguiente intento se vuela contra ese vuelo.

La física de vuelo no cambia. El viento de «Aterrizaje con viento» es el nivel fuerte que ya se
podía elegir en Menú → Mundo. Los tiempos y puntos de medalla salen de vuelos de prueba
automáticos, no de jugadores: habrá que ajustarlos con datos reales. Con el piloto de pruebas,
Reportaje duró unos 2 min 45 s y Aterrizaje con viento unos 2 min 30 s; Correo, casi 5 minutos.

## Recompensas: distintivos y pinturas

Nada se compra. No hay precios, botones de pago, anuncios ni suscripciones.

- **Distintivos** (se ven en Menú → Piloto → Hangar): uno por el primer vuelo, uno por completar
  cada misión corta y tres por misiones del día cumplidas (1, 5 y 15). Al ganar uno sale un aviso.
- **Pinturas.** Las tres que decían «próximamente» ahora se ganan con medallas y se ponen en el
  hangar: *Rojo acrobático* (medalla en 3 misiones cortas), *Azul noche* (8 medallas entre
  desafíos y misiones) y *Amarillo rescate* (plata u oro en «Rescate en el lago»). Solo cambian
  colores: la potencia, el peso y la física salen de otra tabla (`Yg`) y `applyPaint` no la toca.
- El valle, los tres aviones, los desafíos y la escuela siguen abiertos para todos. Los dos huecos
  de avión del hangar siguen como «próximamente», sin contenido. Un comentario junto a `HANGAR`
  recuerda que una venta futura necesitaría cuenta de jugador y pasarela de pago.

## Carrera, misiones del día y cuaderno de vuelo

Todo se guarda en `localStorage` (clave `altis.save.v2`) y se ve desde el menú.

- **Carrera.** El jugador gana experiencia (XP) con los desafíos: medallas nuevas, cada desafío
  terminado, logros, globos y misiones del día. La XP sube el rango (seis rangos, de «Pasajero con
  ínfulas» a «Leyenda con alas») y cada rango desbloquea una misión de carrera: *Valle a
  contracorriente*, *Aterrizaje nocturno*, *Slalom bajo la lluvia*, *Emergencia en la nieve* y
  *Carrera a reacción, de vuelta*. Son variantes de desafíos que ya existían (otro sentido, noche,
  lluvia o nieve). Los diez desafíos de siempre, sus medallas y los logros siguen como estaban.
- **Misiones del día.** Tres cada día, distintas según la fecha del dispositivo, hechas con los
  desafíos de siempre: una de «completar», una de «bronce o más» y una de «plata o más», a veces con
  lluvia, viento, otra estación u otra hora. Están arriba del menú y se ven al abrir el juego, con
  las hechas marcadas. Hay que empezarlas desde su botón. Cada una da 250 XP, las tres juntas 300 XP
  más, y cuentan para los distintivos de constancia.
- **Cuaderno de vuelo** (Menú → Piloto). Apunta cada vuelo: fecha, avión, duración, modo o desafío
  y resultado (aterrizaje, accidente, medalla…). Guarda los últimos 100 y los totales.

Los tiempos de medalla de las misiones de carrera están puestos a partir de vuelos de prueba
automáticos, no de jugadores reales: conviene ajustarlos cuando haya datos.

## Modo instructor (un jugador, sin red)

**Menú → Modo instructor → Lección: despegue y aterrizaje.** Se vuela con el avión que esté
elegido. El «instructor» es el propio juego; no hay servidor, multijugador ni control compartido.

1. Despegue por la pista 36 (hacia el norte).
2. Subida recta hasta la altitud de circuito, siguiendo la flecha.
3. Media vuelta por la derecha, sobre el lago, hasta rumbo sur.
4. Ir al punto de aproximación y bajar.
5. Final y toma en la pista (hacia el sur).
6. Frenar hasta parar.

Durante el vuelo avisa, con texto, sonido y —si está activada— voz, cuando el alumno va
**demasiado bajo**, **demasiado rápido** o **sin tren** en la final (el tren solo cuenta con el
caza y el jet; la avioneta lo lleva fijo). Al terminar enseña un resumen: despegue, avisos de cada
tipo, toma, velocidad al tocar, tiempo, una nota de 0 a 10 y un comentario. La lección se apunta
en el cuaderno de vuelo.

## CrazyGames

**No se ha subido nada a CrazyGames, no se ha aceptado ningún contrato y no hay anuncios.**

### Qué dice la documentación oficial (consultada el 29 de diciembre de 2026)

Todo lo de esta lista sale de docs.crazygames.com, con su página. Donde la documentación no dice
nada, se indica.

1. **Lanzamiento básico y completo** — [requirements/intro](https://docs.crazygames.com/requirements/intro/)
   - Básico: el juego puede salir sin adaptarlo; el SDK es opcional y la monetización está
     desactivada. Descarga inicial ≤ 50 MB, tamaño total ≤ 250 MB (50 MB si no lleva SDK), como
     mucho 1500 archivos, revisión visual básica y PEGI 12. Sin anuncios externos ni inicios de
     sesión externos.
   - Completo (solo si eligen el juego): SDK con el evento de inicio de partida y ajuste de
     silencio, revisión visual completa, entrar directamente a jugar, anuncios solo por su SDK y
     que funcione con bloqueador, y progreso ligado a la cuenta de CrazyGames cuando aplique.
   - Para enviar hacen falta descripción, controles y portadas (imágenes y vídeo).
2. **Requisitos técnicos** — [requirements/technical](https://docs.crazygames.com/requirements/technical/)
   - Rutas relativas; no se admiten absolutas. Para la portada móvil el límite inicial es 20 MB.
     Sin SDK se cuenta el tamaño total; con SDK, lo descargado hasta el primer inicio de partida.
   - Debe funcionar en Chrome y Edge. En Safari se desactiva si va mal. En Chromebook se
     desactiva si no va fluido con 4 GB de RAM.
   - Si se admite móvil: ratón, teclado y táctil. El tipo de dispositivo debe salir de la
     información de sistema del SDK, no de detectar pantalla táctil.
   - `user-select: none` en `body` (con prefijos) y reanudar el audio en iOS dentro de un gesto.
   - Esta página no habla de iframe, texto mínimo ni pantalla completa: eso está en la de
     jugabilidad.
3. **Jugabilidad** — [requirements/gameplay](https://docs.crazygames.com/requirements/gameplay/)
   - Texto legible con al menos 11 px en el iframe mínimo de 800 × 450.
   - Inglés obligatorio; el idioma debe salir del `locale` del SDK y, si falta, inglés.
   - La pantalla completa la pone CrazyGames; los botones propios de pantalla completa están
     prohibidos.
   - Sin promoción de otros juegos ni enlaces a tiendas dentro del juego. Público de 13 años o más
     y PEGI 12.
   - Completo: el jugador nuevo cae directamente en la partida; si no se puede, un clic como máximo.
4. **Guía del lanzamiento básico** — [resources/basic-launch-metrics](https://docs.crazygames.com/resources/basic-launch-metrics/)
   - Dura de 7 a 21 días: acaba con 7 días y 500 partidas, o a los 21 días.
   - Tiempo medio de partida: los juegos que funcionan suelen pasar de 10 minutos.
   - Retención del día 1: los buenos llegan al 10–15 %.
   - Conversión: visitas que acaban en una partida de al menos 1 minuto; los mejores superan el
     80 %, cargan en menos de 10 segundos y pesan menos de 20 MB.
   - Portada: mide los clics; recomiendan un vídeo de 15–20 segundos y no prometer lo que el juego
     no da.
5. **SDK HTML5 v3** — [sdk/intro](https://docs.crazygames.com/sdk/intro/), [sdk/game](https://docs.crazygames.com/sdk/game/), [sdk/user](https://docs.crazygames.com/sdk/user/)
   - Script `https://sdk.crazygames.com/crazygames-sdk-v3.js` y `await window.CrazyGames.SDK.init()`.
   - `SDK.environment`: `local` (localhost o `?useLocalSdk=true`), `crazygames` o `disabled`. Fuera
     de sus dominios `init()` espera unos 7 segundos, queda en `disabled` y todo método da error.
   - `game.loadingStart()` / `loadingStop()`, `game.gameplayStart()` / `gameplayStop()` (no hay que
     llamarlos al perder el foco) y `game.happytime()` para logros grandes.
   - `game.settings.muteAudio` manda sobre el botón de sonido del juego.
   - `user.systemInfo`: `locale` (por ejemplo `en-US`), `countryCode`, `device.type`
     (`desktop`, `tablet` o `mobile`).
6. **Guardado de progreso** — [sdk/data](https://docs.crazygames.com/sdk/data/), [other/aps](https://docs.crazygames.com/other/aps/), [requirements/account-integration](https://docs.crazygames.com/requirements/account-integration/)
   - Módulo Data: misma API que `localStorage`, límite de 1 MB, hay que marcar la opción de
     guardado al enviar el juego y no mezclarlo con guardado local. Es la opción que prefieren.
   - Automatic Progress Save (APS): copia y restaura `localStorage` sin programar nada. No se
     permite en juegos con compras.
   - **Para Altis**, que no tiene servidor ni compras y ya guarda en `localStorage`, encaja APS:
     no exige cambios. El módulo Data sería el paso siguiente si lo piden para el lanzamiento
     completo; ojo con el límite de 1 MB, porque los fantasmas ocupan decenas de KB cada uno.
7. **Anuncios** — [requirements/ads](https://docs.crazygames.com/requirements/ads/), [sdk/video-ads](https://docs.crazygames.com/sdk/video-ads/)
   - Básico: anuncios desactivados y sin reparto de ingresos; solo se admiten anuncios pedidos por
     su SDK.
   - Después (completo): anuncios intermedios en pausas naturales, nunca en botones de navegación;
     recompensados opcionales y fuera de la partida; pausar y silenciar el juego mientras se ven;
     no penalizar a quien usa bloqueador. **No se ha implementado nada de esto.**
8. **Portadas y vídeo** — [requirements/game-covers](https://docs.crazygames.com/requirements/game-covers/)
   - Tres portadas: 1920 × 1080 (16:9), 800 × 1200 (2:3) y 800 × 800 (1:1). Sin bordes, sin más
     texto que el título, sin logos de tiendas.
   - Vídeo: 15–20 segundos, hasta 50 MB, sin sonido, en horizontal 1080p 16:9 y en vertical 1080p
     2:3; sin cursor, sin barras negras, sin «Play now».
   - La página no dice formatos de archivo ni detalla los metadatos del envío.
9. **Teclas restringidas** — [requirements/quality](https://docs.crazygames.com/requirements/quality/) (recomendaciones, no obligatorias)
   - Escape sale de la pantalla completa. Ctrl/Cmd + W cierra la pestaña.
   - Recomiendan una introducción jugable y saltable que enseñe los controles.

### Modo CrazyGames: el interruptor

En `main` está **apagado**. En `index.html`, busca `CRAZYGAMES`:

```js
var CRAZYGAMES = { enabled: !1, src: "https://sdk.crazygames.com/crazygames-sdk-v3.js" };
```

- **Para la copia que se suba:** cambiar `enabled: !1` por `enabled: !0`. Nada más.
- **Para probar sin tocar el archivo:** añadir `?crazygames=1` a la dirección.

Qué cambia en ese modo: no hay botón ni tecla F de pantalla completa, Escape no hace nada (el
menú sigue en P), el idioma inicial es el `locale` del SDK o inglés, y los controles táctiles
siguen al tipo de dispositivo del SDK.

El SDK solo se pide si, además, la página está en `*.crazygames.com` (o en local con
`?useLocalSdk=true`, su entorno de pruebas). En GitHub Pages o en cualquier otro sitio no se
carga y no hay ninguna petición externa, ni siquiera con `?crazygames=1`. Cuando sí está, el juego
llama a `loadingStart`/`loadingStop`, `gameplayStart`/`gameplayStop`, `happytime` (al ganar un oro)
y respeta `muteAudio`. Nunca llama al módulo de anuncios.

### Qué quedó listo para el lanzamiento básico

| Requisito | Estado |
| --- | --- |
| Rutas relativas | Sí. |
| Descarga inicial ≤ 50 MB y ≤ 1500 archivos | Sí: `index.html` + `models/` son 6 archivos y unos 8,6 MB sin comprimir (menos al comprimirlos en zip). |
| Chrome | Probado. |
| Teclado, ratón y táctil | Sí. |
| Inglés, con idioma del SDK o inglés por defecto | Sí (en modo CrazyGames). |
| Sin botón propio de pantalla completa | Sí (en modo CrazyGames). |
| Texto ≥ 11 px a 800 × 450 | Sí: comprobado en un iframe de 800 × 450, también la brújula. |
| Sin anuncios, enlaces externos ni tiendas | Sí. |
| `user-select: none` con prefijos y audio de iOS | Sí. |
| Entrar a volar con un clic como máximo | Sí, con objetivo corto y ayuda saltable. |
| Sin datos personales | Sí: no hay cuenta, correo ni nombre, y la medición no sale del navegador. |

### Qué queda para enviar el juego

- **Portadas y vídeo.** No existen: tres imágenes (1920 × 1080, 800 × 1200, 800 × 800) y un vídeo
  de 15–20 s en horizontal y en vertical.
- **Descripción y texto de controles** para el formulario de envío, en inglés.
- **Probar en su vista previa** (portal de desarrolladores) la copia con `enabled: !0`: es el
  único sitio donde se ve el SDK real.
- **Decidir el guardado** en el formulario: APS (sin cambios) o módulo Data (habría que
  programarlo).
- **Edge, Safari, Chromebook de 4 GB y móviles reales.**

### Qué queda para el lanzamiento completo

- Que acepten el juego tras el básico: depende de sus métricas (tiempo de partida, retención del
  día 1, conversión).
- Anuncios por su SDK (intermedios y, si se quiere, recompensados), con pausa y silencio.
- Guardado con el módulo Data si lo piden, cuidando el límite de 1 MB.
- Revisión visual completa por su parte.

## Cómo probar esta versión

- **Como jugador nuevo:** abrir el juego en una ventana privada (o borrar los datos del sitio).
  Debe salir la tarjeta «Volar ahora».
- **Como jugador de siempre:** abrirlo normal. Debe salir el menú con las misiones del día arriba.
- **Misión corta y fantasma:** Menú → Misiones cortas → Reportaje del valle. Terminarla y
  repetirla: en el segundo intento sale el fantasma.
- **Pintura:** conseguir medalla en tres misiones cortas y entrar en Menú → Piloto → Hangar.
- **Idioma:** Menú → Ajustes → Idioma.
- **Modo CrazyGames:** añadir `?crazygames=1`. No debe haber botón de pantalla completa y el juego
  arranca en inglés.
- **Medición:** añadir `?diag=1`.

## Qué se ha comprobado y qué no

Comprobado en Chrome sin pantalla, con gráficos por software:

- Copia sin SDK: carga, menú para quien ya jugó y cero peticiones externas.
- Jugador nuevo: un clic, objetivo de tres anillos visible, ayuda de controles y botón de saltar;
  también en pantalla táctil horizontal de 780 × 360.
- Las cuatro misiones cortas se empiezan, se terminan y guardan marca; el fantasma aparece en el
  segundo intento.
- Misiones del día arriba del menú; distintivo al cumplir una; pintura desbloqueada con medallas,
  puesta en el hangar y conservada al recargar.
- Cambio de idioma en los dos sentidos, `?diag=1`, y `?crazygames=1` (sin botón de pantalla
  completa, sin SDK fuera de CrazyGames, con un SDK simulado dentro).
- El juego dentro de un iframe de 800 × 450.
- Lo anterior sigue funcionando: clima, estaciones, cabina, radio, tren, flaps, repetición, los
  diez desafíos, la carrera, el cuaderno y el modo instructor.

Cómo se hicieron las pruebas de vuelo: con un piloto automático de pruebas en simulación
acelerada, no a mano. Reportaje y Aterrizaje con viento los voló entero. En Rescate recogió a los
tres náufragos y en Correo entregó dos sacas de tres; en esas dos el tramo final (la tercera saca
y la vuelta a la pista) se completó colocando el avión en la aproximación, porque el piloto de
pruebas se estrellaba al volver.

No comprobado: Edge (no está instalado en el entorno de pruebas), Safari, Chromebook, móviles
reales, sonido y voz, mando físico, rendimiento en equipos reales, el SDK real de CrazyGames y si
una persona completa cada misión corta en 3 a 5 minutos.
