# Altis

Simulador de vuelo 3D en el navegador.

Jugar: https://mario96-png.github.io/simulador-aviones/

## Archivos

- `index.html` — el juego completo (código, estilos y tipografías).
- `models/avioneta.b64`, `models/caza.b64`, `models/jet.b64` — los tres aviones (modelos CC0 de tevy.dev).
- `models/basis_transcoder.js.b64`, `models/basis_transcoder.wasm.b64` — descompresor de texturas.

El juego ya no descarga nada de otras webs: todo sale de esta carpeta.
`models/modelo-32589.b64` y `models/modelo-32595.b64` ya no se usan y se pueden borrar.

## Controles principales

Flechas o WASD para pilotar · Mayús/Ctrl potencia · Espacio turbo (frenos en tierra) ·
Z flaps · X tren · K clima · U estación · C cámara · `.` repetición · P menú · H todos los controles.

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
