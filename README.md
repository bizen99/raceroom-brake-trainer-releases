# R3E Brake Trainer

**Entrenador de frenada, punto de gas y marchas para RaceRoom Racing Experience (R3E)**, con avisos por voz en español y HUD superpuesto. Aprende por coche y circuito tus puntos de frenada, gas, marchas y tiempos de zona, y en las vueltas siguientes te avisa y corrige.

**Versión 1.6.0** · Windows 10/11 de 64 bits · ejecutable único disponible en **[Releases](https://github.com/bizen99/raceroom-brake-trainer-releases/releases/latest)**.

> Este repositorio público contiene **solo documentación, descargas e incidencias**. El código fuente no se publica aquí.
>
> [Descargar última versión](https://github.com/bizen99/raceroom-brake-trainer-releases/releases/latest) · [Reportar una incidencia](https://github.com/bizen99/raceroom-brake-trainer-releases/issues/new?template=bug_report.yml) · [Sugerir una mejora](https://github.com/bizen99/raceroom-brake-trainer-releases/issues/new?template=feature_request.yml)

![Ventana principal](docs/main_window.png)

---

## Descarga e instalación (Windows)

1. Descarga **`R3EBrakeTrainer.exe`** (o el ZIP `R3EBrakeTrainer-v1.6.0-windows-x64.zip`, que incluye `LEEME.txt` y `capturar_sector.bat`) desde la página de **[Releases](https://github.com/bizen99/raceroom-brake-trainer-releases/releases/latest)**.
2. Copia el `.exe` a una carpeta con permisos de escritura, por ejemplo `C:\Juegos\R3EBrakeTrainer\`. **No lo pongas en `Archivos de programa`**: los perfiles, la caché de voz y los ajustes se guardan en la subcarpeta `data\` que se crea **junto al ejecutable**.
3. Haz doble clic en `R3EBrakeTrainer.exe`. La primera vez, Windows SmartScreen puede avisar de que el ejecutable no está firmado: pulsa **Más información → Ejecutar de todas formas**.
4. Arranca RaceRoom cuando quieras (el entrenador puede estar ya abierto esperando). Para actualizar a otra versión, sustituye solo el `.exe` y conserva tu carpeta `data\`.

No hace falta instalar Python, ni dependencias, ni nada dentro de RaceRoom. En un PC nuevo basta con copiar el `.exe`; la primera vez que use la voz neuronal necesitará internet (o usará automáticamente la voz de Windows sin conexión).

El ejecutable acepta parámetros opcionales: `--demo`, `--voice auto|edge|sapi`, `--no-voice`, `--data-dir RUTA`, `--diagnose`, `--capture-sector [SEG]`, `--capture-out ARCHIVO`, `--version`.

---

## Novedades de la versión 1.6.0

- **Práctica de sectores (Time Trial → Práctica de sectores)**: entrena con los sectores predefinidos **Sector 1, 2 y 3** de RaceRoom. Los sectores personalizados no se entrenan y se avisa en pantalla.
- **Mismos avisos que en vuelta completa**: al cruzar la línea de inicio del sector empiezan cuenta atrás, `¡Frena!`, `Suelta`, `Gas`, marchas, feedback, voz y HUD. En pantalla se muestra `Sector 1/2/3`, el tiempo del intento y `MEJOR` como mejor tiempo del sector.
- **Las mejoras del sector actualizan tu referencia de vuelta completa**: cuando un intento válido baja el mejor tiempo del sector, se actualizan las curvas de ese sector (frenada, gas, velocidades y marchas) conservando los demás sectores. La mejor vuelta completa no se modifica.
- **Aviso de mejora**: por voz y en el HUD/ventana se anuncia, por ejemplo, `¡Sector 1 mejorado! 14.12 s (−0.61 s) · 2 curvas actualizadas` (o `Referencia del sector 1 guardada` la primera vez).
- **Fantasmas `.gh`**: se pueden elegir desde la pestaña **Fantasma** con circuito/trazado, piloto, coche, tiempo y fecha. También funcionan en Práctica de sectores (se recorta su traza al sector) y los fantasmas sin frenadas sirven como referencia de tiempo y delta.
- Se mantienen los checks independientes de avisos, el HUD semitransparente/compacto y las mejoras de versiones anteriores.

---

## ¿Qué hace?

- **Aprende de tus vueltas limpias** (sin boxes, sin corte de pista, válidas). Guarda un perfil independiente para cada combinación de coche + circuito + trazado.
- **Por cada curva (zona de frenada) aprende**: punto de frenada (distancia, velocidad y marcha de entrada), punto de gas, reducciones y subidas con sus distancias, velocidad y marcha de paso (apex) y tiempo de la zona.
- **Mejora curva a curva**: una vuelta válida puede mejorar las curvas en las que ha sido más rápida aunque la vuelta completa no sea tu mejor vuelta.
- **Voz en español** con avisos en tiempo real:
  - cuenta atrás hablada `tres… dos… uno…` (o pitidos) y `¡Frena!` antes del punto de frenada;
  - `Suelta`, `Gas` (o `Gas, en tercera` si tu marcha no coincide) y el nombre de cada marcha en reducciones y subidas;
  - **feedback de frenada y gas**: en el HUD se ve el detalle en metros (`Frenada: 10 m tarde`, `Frenada: 8 m pronto`, `Frenada: perfecta`, `Gas: 6 m tarde`, `Gas perfecto`…) y por voz el veredicto corto (`Tarde`, `Pronto`, `Perfecta`, `Gas tarde`, `Gas perfecto`…);
  - anuncios de vuelta: referencia inicial, nueva mejor vuelta, curvas mejoradas, vuelta invalidada, etc.
- **HUD superpuesto** transparente y clicable a través, en dos tamaños: **Completo** (700 × 182 px) y **Compacto** (470 × 118 px), con fondo semitransparente ajustable y números siempre opacos.
- **Historial** de todos los perfiles guardados.
- **Voces**: neuronal opcional (Álvaro / Elvira / Ximena, cacheada en disco) con respaldo automático en la voz de Windows (SAPI, sin internet). Volumen hasta 300 %.
- **Modo demo** con circuito simulado de 4 curvas para probar todo sin abrir RaceRoom.
- **No hay que instalar nada dentro de RaceRoom**: lee la memoria compartida oficial del juego (`$R3E`).

---

## Cómo se usa con RaceRoom

1. Arranca `R3EBrakeTrainer.exe`.
2. En RaceRoom, si quieres ver el HUD, elige el modo de pantalla **«ventana sin bordes»** (*borderless*). Puedes usar **ALT+TAB** con normalidad: al volver a RaceRoom el HUD se coloca encima de nuevo.
3. Entra en **práctica, clasificación, carrera o hotlap** y conduce. El entrenador detecta circuito y coche automáticamente.
4. **Primera vez en un coche/circuito**: verás `APRENDIENDO – Sin referencia`. Da vueltas limpias; al completar la primera vuelta válida se guarda la referencia y empieza a guiarte.
5. **Vueltas siguientes**: te avisa por voz y en el HUD. Cada vuelta válida actualiza las curvas en las que hayas sido más rápido y te dice el tiempo y si has mejorado.
6. En **carrera** el guiado está activo pero por defecto no aprende (para no mezclar tráfico o banderas). Puedes activar «Aprender en carrera» en la pestaña *Aprendizaje*; la primera vuelta de cada carrera nunca se aprende.

### La voz en marcha

Con los avisos activos, en cada curva oirás algo parecido a:

> `tres… dos… uno… ¡Frena!` → `quinta` → `cuarta` → `tercera` → `segunda` → `Gas` → `tercera` → `cuarta`…

Y entre avisos, cuando hay un hueco: `Tarde` / `Pronto` / `Perfecta` (frenada) o `Gas perfecto` / `Gas tarde` / `Gas pronto` (punto de gas).

| Aproximación | ¡Frena! | Salida (¡Gas!) |
|---|---|---|
| ![Aproximación](docs/hud_approach.png) | ![Frenada con feedback](docs/hud_brake_feedback.png) | ![Gas y marcha](docs/hud_gas.png) |

Sin referencia todavía:

![Aprendiendo](docs/hud_learning.png)

---

## El HUD superpuesto

- **Cabecera**: curva actual, fase (`APROXIMACIÓN`, `FRENADA`, `CURVA`), tiempo de vuelta, **delta en vivo** contra tu mejor vuelta (verde por delante, rojo por detrás), mejor vuelta, número de vuelta y sesión.
- **Izquierda**: distancia hasta la frenada (cambia de blanco a ámbar y rojo según se acerca) o la acción del momento (`¡FRENA!`, `Suelta`, `Curva`, `¡GAS!`), con la referencia debajo (`Frena a 235 km/h · 6ª`, `Apex 82 km/h · 2ª`…).
- **Centro**: 5 LEDs que se van apagando durante la cuenta atrás; rojos al llegar al punto de frenada y verdes al punto de gas; debajo, el aviso de marcha (`→ Tercera`) o el aviso hablado.
- **Derecha**: velocidad real, marcha actual y barras de freno (F, rojo) y acelerador (A, verde).
- **Franja inferior**: feedback de la última frenada/gas, mensajes de estado o última frase dicha, y `Curva X de N`.

### Dos HUD: completo y compacto

En *Overlay → HUD* puedes elegir el tamaño:

- **Completo (700 × 182 px)**: toda la información descrita arriba.
- **Compacto (470 × 118 px)**: curva y fase, 5 LEDs, distancia o acción grande, referencia debajo, velocidad, marcha y una línea inferior para aviso de marcha, feedback, mensaje o última frase.

| Compacto · aproximación | Compacto · gas | Compacto · frenada |
|---|---|---|
| ![HUD compacto aproximación](docs/hud_compact_approach.png) | ![HUD compacto gas](docs/hud_compact_gas.png) | ![HUD compacto frenada](docs/hud_compact_brake.png) |

**Fondo semitransparente**: la opacidad del fondo se ajusta entre 10 % y 100 % (por defecto 72 %); los números, textos, LEDs y barras van siempre al 100 %. El HUD se puede mover con el ratón desde la pestaña *Overlay* y cada tamaño recuerda su posición.

![Pestaña Overlay](docs/overlay_tab.png)

---

## Vueltas fantasma (.gh)

RaceRoom guarda las vueltas fantasma como archivos `.gh` en `Documentos\My Games\SimBin\RaceRoom Racing Experience\TimeAttack` y `...\PortalDownloads\Ghosts`.

1. En la pestaña **Fantasma** elige primero el **Circuito** (con su trazado) y después el **Coche / fantasma** en la tabla, que muestra **piloto, coche, vuelta y fecha**. Los de `TimeAttack` llevan tu nombre de piloto y los descargados el del piloto que los descargó.
2. Pulsa **Usar este fantasma**. En la ficha se muestra piloto, coche, circuito, trazado, tiempo, fecha, origen y archivo. También puedes usar **Examinar .gh…** para cualquier otro archivo.
3. El fantasma pasa a ser la referencia de avisos, tiempo y delta. En la ficha se indica si está **ACTIVO** en la sesión o **En espera** de que corras en su circuito. Si no tiene frenadas detectables (p. ej. un oval), se usa como referencia de tiempo y delta sin avisos de frenada.
4. Tus vueltas válidas se siguen aprendiendo en tu perfil, separadas del fantasma. **Quitar fantasma** vuelve a tu referencia propia.

Si el archivo está corrupto o es de otro circuito, la pestaña lo indica y no se aplica. Los `.gh.7z` comprimidos no se leen.

---

## Práctica de sectores (Time Trial)

1. En RaceRoom entra en **Time Trial → Práctica de sectores**, elige **Sector 1, 2 o 3** (predefinido) y ponte en pista. Los **sectores personalizados no se entrenan** y se indica en pantalla.
2. El entrenador detecta el sector y empieza a cronometrar y avisar al cruzar la línea de inicio, igual que en una vuelta completa pero con la longitud del sector.
3. El HUD/ventana muestra `Sector 1/2/3`, el tiempo del intento, `MEJOR` como mejor tiempo del sector y las curvas del sector. Los avisos de voz, marchas, feedback y HUD funcionan igual.
4. **Al mejorar el mejor tiempo del sector**, se actualizan las curvas de ese sector en tu perfil (frenada, gas, velocidades y marchas) y se anuncia por voz y en pantalla. Las curvas de los demás sectores se conservan y la mejor vuelta completa no se modifica.
5. Si hay un fantasma `.gh` activo del circuito, su traza y curvas se recortan al sector para el delta y el guiado, mientras tu perfil sigue aprendiendo.

---

## Ajustes

### Pestaña Voz

- **Activar voz** y elección de voz: `Automática`, neuronal (`Álvaro / Elvira / Ximena`) o voces de Windows (SAPI).
- **Avisos de conducción**: casillas independientes **Cuenta atrás**, **¡Frena!**, **Suelta**, **Gas**, **Marchas** y **Feedback**. Cada una activa o desactiva su aviso; si desmarcas *Activar voz*, los avisos marcados siguen viéndose en pantalla.
- **Cuenta atrás**: modo `Voz: tres, dos, uno` o `Pitidos` (si la casilla está marcada).
- **Velocidad**, **volumen** (0–300 %, por defecto 180 %) y **anunciar tiempos de vuelta**.

![Pestaña Voz](docs/voice_tab.png)

### Pestaña Aprendizaje

- Aprender vueltas nuevas, aprender en carrera y aprender en clasificación.
- **Tolerancia «frenada perfecta»** en metros (por defecto 6 m).
- **Antelación de los avisos** en segundos: `¡Frena!` (0,50 s), `Gas` (0,35 s), marchas (0,45 s) y `Suelta` (0,20 s).

### Pestaña Overlay

- Mostrar/ocultar HUD, tamaño Completo/Compacto, opacidad del fondo, mover con el ratón, centrar arriba y posición X/Y del tamaño activo.

### Pestaña Fantasma

- Circuito/trazado, tabla de pilotos/coches/vuelta/fecha, **Usar este fantasma**, **Examinar .gh…**, **Actualizar lista** y **Quitar fantasma**.

### Historial

- Botón **Historial** en la ventana principal: tabla con todos los perfiles guardados (circuito, trazado, coche, mejor vuelta, teórico, curvas, vueltas válidas y última vez). Se refresca cada 2 s y permite abrir la carpeta de perfiles.

![Historial](docs/history_window.png)

### Pestaña Demo y ayuda

- Lanzar/parar la demo y recordatorio de uso.

En la ventana principal tienes la tabla **Curvas aprendidas** (frenada, velocidad, marcha, gas, velocidad y marcha de gas, apex y tiempo de zona); al seleccionar una fila se muestran reducciones y subidas. El botón **Borrar datos de este coche y circuito** pide confirmación con un segundo clic.

---

## Datos y perfiles

Todo se guarda en la carpeta `data\` junto al ejecutable:

```
data\
  config.json                 ajustes (incluye ghost_path del fantasma elegido)
  profiles\                   un JSON por circuito + trazado + clase + coche (mejor vuelta, curvas y mejores sectores)
  cache\edge\                 frases de voz neuronal ya sintetizadas
  cache\sapi\                 frases de la voz de Windows sintetizadas
  cache\scaled\               copias con el volumen configurado
  cache\beeps\                pitidos generados
  logs\trainer.log            registro rotativo (útil para diagnosticar)
```

Cada perfil guarda la mejor vuelta completa (con su traza para el delta en vivo), la referencia por curva, historial de vueltas, estadísticas y los mejores tiempos de sector. Puedes copiar o borrar esos archivos libremente. Al actualizar desde versiones antiguas, `config.json` se migra automáticamente conservando tus valores personalizados; los perfiles no se tocan.

---

## Probar sin RaceRoom

- Pulsa **▶ Probar con coche demo** en la ventana principal o ejecuta `R3EBrakeTrainer.exe --demo`: simula un circuito de 2400 m con 4 curvas y varias vueltas (aprendizaje, vuelta buena, frenada tardía, mejoras). Se puede parar en cualquier momento.
- En modo demo también puedes probar **Mover HUD con el ratón** e **Historial**.

---

## Solución de problemas

- **Windows SmartScreen impide abrir el `.exe`**: el ejecutable no está firmado con un certificado de código. Pulsa *Más información → Ejecutar de todas formas*.
- **Se queda en «Esperando a RaceRoom…»**: ejecuta `R3EBrakeTrainer.exe --diagnose` y entra en pista en RaceRoom. Si no aparece nada, prueba a ejecutar el entrenador **como administrador** (si RaceRoom se ejecuta elevado, Windows bloquea la memoria compartida a procesos no elevados). Comprueba también que RaceRoom está en una sesión de conducción (no en menús, garaje, repetición o pausa).
- **No se ve el HUD sobre el juego**: usa «ventana sin bordes» en RaceRoom; en pantalla completa exclusiva el overlay externo suele quedar oculto. Comprueba que «Mostrar HUD superpuesto» está marcado y la posición X/Y (pulsa *Centrar arriba* o *Mover HUD con el ratón*).
- **La voz se oye baja**: sube **Volumen** en la pestaña *Voz* (hasta 300 %). Si el motor sigue tapándola, baja el volumen del juego o sube el del entrenador en el mezclador de Windows.
- **La voz neuronal no suena o tarda**: la primera vez necesita internet para descargar cada frase; las frases aún no cacheadas se dicen con la voz de Windows mientras se generan en segundo plano. Para uso sin internet elige una voz `Windows · …`.
- **No aprende vueltas**: revisa que «Aprender vueltas nuevas» esté activado, que la sesión permita aprendizaje y que las vueltas sean válidas (sin boxes, sin corte de pista, completas, y no la primera de una carrera). En `data\logs\trainer.log` aparece el motivo si se descarta una vuelta.
- **Quiero empezar de cero en un coche/circuito**: pulsa dos veces «Borrar datos de este coche y circuito» o borra el archivo correspondiente de `data\profiles\`.

---

## Limitaciones conocidas

- Solo Windows 10/11 de 64 bits.
- El overlay se dibuja sobre la pantalla principal; en pantalla completa exclusiva el juego puede ocultarlo (usa ventana sin bordes). No se dibuja dentro del motor del juego ni en VR.
- **Vueltas fantasma**: se leen los `.gh` locales (formato no documentado oficialmente; una actualización de RaceRoom podría cambiarlo). No se leen `.gh.7z` comprimidos. Algunos fantasmas antiguos pueden quedarse sin punto de gas en alguna curva; las frenadas y marchas sí se reconstruyen. Los fantasmas sin frenadas se usan como referencia de tiempo y delta.
- **Práctica de sectores**: solo se entrenan los sectores predefinidos S1/S2/S3 cuando RaceRoom expone sus factores de inicio; los personalizados no. Las mejoras de un sector actualizan las curvas de ese sector en la referencia de vuelta completa, pero no crean ni modifican una vuelta completa mejor.
- Las «Curvas 1..N» son zonas de frenada detectadas automáticamente, no los números oficiales de curva del circuito.
- El coche demo es una simulación cinemática sencilla, no un modelo de neumáticos.

---

## Incidencias y sugerencias

Usa la pestaña **[Issues](https://github.com/bizen99/raceroom-brake-trainer-releases/issues)** de este repositorio para reportar errores o proponer mejoras. Al reportar un problema, incluye si puedes:

- versión del entrenador (`R3EBrakeTrainer.exe --version`) y de RaceRoom;
- coche, circuito/trazado y modo (práctica, clasificación, carrera, hotlap o Práctica de sectores);
- pasos para reproducirlo y comportamiento esperado;
- `data\logs\trainer.log` (sin datos personales ni información sensible).

No publiques tokens, contraseñas ni datos privados en las incidencias.

---

## Créditos

- Layout de memoria compartida: [kwstudios-sweden/r3e-api](https://github.com/kwstudios-sweden/r3e-api) (dominio público), v3.6.
- Inspirado en el mod *Brake Trainer* para Assetto Corsa de AugGust / Shipitsteven.
- Voces neuronales opcionales gracias a `edge-tts`; voces offline mediante SAPI de Windows.
- RaceRoom Racing Experience es una marca de sus respectivos propietarios. Este proyecto es una herramienta no oficial.
