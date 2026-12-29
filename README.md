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
| Potencia | Mayús / Ctrl | + / − |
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

También funciona con mando: palanca izquierda para pilotar y gatillos para la potencia.

Desde el menú, además: **Misiones del día**, **Carrera**, **Modo instructor**, **Piloto**
(Cuaderno de vuelo, Logros, Hangar) y **Ajustes** (Asistencia, Música, Voz de torre, Controles,
Repetición, Idioma).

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
en un enlace: `?lang=en` o `?lang=es`.

Están traducidos el menú, los desafíos, los avisos, la radio de torre (texto y voz), la cabina, la
lista de controles, los logros y los resultados. La pantalla de diagnóstico se queda en español.

En `index.html` el español es el idioma del código; el diccionario inglés es el objeto `EN` y los
textos pasan por la función `T`.

## Móvil y pantalla táctil

En pantallas táctiles aparecen una palanca (izquierda) y botones (derecha): Flaps, Tren, Vista,
Humo, Soltar, Radio, − y + de potencia y Turbo/Freno. Los avisos nombran esos botones en vez de las
teclas. En móvil en horizontal la cabina, la radio y los avisos se encogen para no taparse.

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
  lluvia, viento, otra estación u otra hora. Hay que empezarlas desde su botón. Cada una da 250 XP y
  las tres juntas 300 XP más.
- **Cuaderno de vuelo** (Menú → Piloto). Apunta cada vuelo: fecha, avión, duración, modo o desafío
  y resultado (aterrizaje, accidente, medalla…). Guarda los últimos 100 y los totales.

Los tiempos de medalla de las misiones de carrera están puestos a partir de vuelos de prueba
automáticos, no de jugadores reales: conviene ajustarlos cuando haya datos.

## Preparado para CrazyGames (sin publicar)

El juego **no está subido** a CrazyGames ni se ha aceptado ningún contrato. Queda listo para
enviarlo cuando se decida. Requisitos de un lanzamiento básico
([requisitos técnicos](https://docs.crazygames.com/requirements/technical/)) y cómo está el juego:

| Requisito | Estado |
| --- | --- |
| Rutas relativas | Sí: `index.html` solo pide `models/*.b64`. |
| Descarga inicial ≤ 50 MB (≤ 20 MB para la portada móvil) | Sí: todo el juego pesa unos 8,6 MB en 6 archivos. |
| Funciona en Chrome y Edge | Probado en Chrome. **Edge no se ha podido probar** (usa el mismo motor). |
| Teclado y ratón; táctil si se admite móvil | Sí: teclado, mando y controles táctiles. |
| Sin anuncios | Sí: no hay ninguno. |
| Sin enlaces a tiendas ni enlaces externos | Sí: la página no tiene enlaces. |
| Sin peticiones a otros servidores | Sí: comprobado, cero peticiones externas. |
| Selección de texto desactivada en móvil | Sí (`user-select: none`). |

Para subirlo: comprimir `index.html` y la carpeta `models/` en un zip (sin `README.md`) y usar la
vista previa del portal de desarrolladores antes de enviarlo.

### Cómo integrar después el SDK de CrazyGames

El adaptador ya está escrito en `index.html` y **apagado**: busca `CRAZYGAMES`. Mientras valga
`enabled: false` no se carga nada de CrazyGames.

1. Cambiar `var CRAZYGAMES = { enabled: !1, …` por `enabled: !0`. Solo en la copia que se sube a
   CrazyGames: fuera de su plataforma el SDK no hace falta.
2. Con eso el juego carga `https://sdk.crazygames.com/crazygames-sdk-v3.js`, llama a
   `SDK.init()` y avisa de:
   - `game.loadingStart()` / `game.loadingStop()` al cargar los modelos;
   - `game.gameplayStart()` al empezar o reanudar un vuelo y `game.gameplayStop()` al abrir el
     menú, pausar, ver resultados o estrellarse;
   - `game.happytime()` al ganar un oro;
   - el ajuste `muteAudio` de la plataforma, que silencia el juego y manda sobre el botón de sonido.
3. Probarlo en la vista previa del portal. Aquí solo se ha probado con un SDK simulado, no con el
   real.

Para un lanzamiento completo CrazyGames pide además cosas que **no están hechas**:

- Guardar el progreso con el módulo `data` del SDK (hoy se guarda en `localStorage`).
- Que el jugador nuevo entre directamente a volar (hoy el juego abre en el menú).
- No llamar al módulo de anuncios hasta que ellos lo activen. El adaptador no lo llama nunca.

Documentación: [SDK HTML5 v3](https://docs.crazygames.com/sdk/html5-v3/intro) ·
[eventos de juego](https://docs.crazygames.com/sdk/game/).

## Hangar y cobro futuro (hoy no se cobra nada)

**Menú → Piloto → Hangar** enseña los tres aviones actuales marcados como gratis, dos huecos de
avión y tres pinturas marcados como «próximamente». No hay precios, botones de pago, anuncios ni
suscripciones. El valle, los tres aviones, los desafíos y la escuela son gratis.

Lo que queda preparado en `index.html` (busca `HANGAR`):

- La lista de huecos y pinturas, para rellenarla más adelante.
- `applyPaint`, que cambia solo el color de los materiales del avión. La potencia, el peso y la
  física salen de otra tabla (`Yg`) y una pintura no puede tocarlos. Hoy no se usa desde el menú.
- Un comentario que recuerda que una compra futura necesitará una cuenta de jugador y una pasarela
  de pago de un tercero.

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

## Qué se ha comprobado y qué no

Comprobado en Chrome (sin pantalla, con gráficos por software) sobre esta versión:

- El menú carga en español y en inglés, por idioma del navegador y con el selector.
- Despegue y aterrizaje con la avioneta, hechos por un piloto automático de pruebas en simulación
  acelerada (no a mano en tiempo real).
- Escuela, emergencia y bomberos aparecen y arrancan; los diez desafíos de siempre arrancan.
- El cuaderno guarda un vuelo y lo muestra al recargar.
- Las misiones del día aparecen y cambian con la fecha.
- En 740 × 360 con pantalla táctil se ven la palanca y los once botones.
- `?diag=1` muestra los eventos de medición.
- Sin errores en la consola y sin peticiones a otros servidores.
- Clima, estaciones, cabina, radio, tren, flaps y repetición siguen funcionando.

No comprobado: Edge, Safari, móviles reales, sonido y voz (no se pueden oír en las pruebas), mando
físico, rendimiento en equipos reales y el SDK real de CrazyGames (solo uno simulado). La lección
del modo instructor se ha completado entera con la avioneta; con el caza y el jet se han probado
los avisos, no un aterrizaje completo.
