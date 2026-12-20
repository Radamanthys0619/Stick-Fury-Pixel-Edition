# Sticks Fury • Pixel Edition
Juego de Daniel Polanco. Edición de pixel art basada en Reloaded 2.1.

**Juega aquí:** https://radamanthys0619.github.io/Stick-Fury-Pixel-Edition/

## Cómo jugar
Descomprime el paquete y abre index.html en un navegador moderno. El modo local funciona con el archivo HTML por sí solo. Los gráficos y la tipografía están integrados. En el teléfono, gira la pantalla a la posición horizontal.

El juego conserva los menús en inglés. Usa W y S o las flechas para elegir una opción y Enter para confirmar. En dos jugadores, P1 elige con A, D y F, y P2 con las flechas y K. También puedes tocar las tarjetas. Esc abre la pausa.

* **VS FRIEND** permite jugar a dos personas en el mismo dispositivo. También puedes usar el teclado numérico para P2.
* **VS CPU** acepta cualquiera de los dos esquemas de teclado.
* **TRAINING** permite elegir al oponente y practicar sin reloj ni peligros. En la pausa puedes cambiar el comportamiento del rival y la recarga de poderes.
* **ARCADE** tiene cinco etapas, incluida la Sombra y el combate final contra Danny en el Trono Helado. Al entrar se reproduce una cinemática corta hecha con el propio motor (se puede saltar y rever con WATCH INTRO en la pantalla de selección). La tarjeta de cada etapa muestra el mapa de la escalera con los cinco rivales. Al terminar una corrida con puntaje de ranking, escribes tus tres iniciales como en las maquinitas.
* **RANKING** guarda el top 10 de este dispositivo y, si el dueño del juego lo activa, un ranking mundial (ver abajo). **Vencer a Danny en el Arcade lo desbloquea como luchador jugable para siempre** (novena tarjeta en la selección, nunca en línea): usa Thunder Dash (R, 4 s), Dragon Flame (T, 11.5 s) y Thunderfire Dragon (H, barra completa), tiene 120 de vida (el jefe conserva 150) y al perder la mitad de la vida asciende, igual que en su combate.
* **SETTINGS** permite cambiar la dificultad, las reglas locales, la sangre, el sonido y los efectos.
* **PIXEL LOOK** (en SETTINGS): **SHARP** dibuja los luchadores con hasta el triple de píxeles y los fondos con todo su detalle; **CLASSIC** vuelve al pixel grueso original (útil también en equipos lentos).
* **ONLINE** conserva el protocolo de la edición anterior. Para jugar a distancia, ambos jugadores abren el enlace de arriba (los dos deben usar esta misma edición). La conexión depende de bibliotecas y servidores de mensajería externos.

## Controles

| Action | Player 1 | Player 2 (arrows) | Player 2 (numpad) | Controller |
|---|---|---|---|---|
| Move | A / D | Left / Right | 7 / 9 | Left stick / D-pad |
| Jump / double jump | W twice | Up twice | 8 twice | A twice |
| Guard / air fast fall | S | Down | 0 | LT / down |
| Dash / air dash | Q | P | 6 | LS click |
| Crouch | C | Period | Decimal | RS click |
| Dodge roll | S + Q | Down + P | 0 + 6 | LT + LS click |
| Attack | F | K | 1 | X |
| Grab / throw | G | L | 2 | B / LB |
| Light / heavy power | R / T | I / O | 4 / 5 | Y / RB |
| Finisher | H | Semicolon | 3 | RT |

- Double-tap a direction, holding the second tap, to dash and then sprint. A neutral dash goes toward the opponent; hold away to backstep. Dash while airborne to travel horizontally. The HUD displays dash readiness and remaining extra jump.
- Jump in midair for a second jump; jump close to a wall for a wall kick. Each airtime permits one extra jump, one air dash and one wall jump. Landing refreshes aerial moves. Press guard/down or crouch midair to fast-fall. Air steering is more responsive.
- Hold guard or crouch while dashing on the ground to roll with a brief invulnerability window; recovery is vulnerable. Crouching lowers the fighter; crouch + attack performs an uppercut when unarmed. Sprint or a forward dash into attack performs a rushing strike. Holding direction and tapping dash also allows forward and backward movement.
- Touch includes DASH and DUCK buttons; controller bindings and the in-game controls page have been updated. Use Num Lock if needed for your keyboard.

## Arte y código
El atlas de nueve personajes se incluye en el HTML. El motor separa los segmentos y los anima con el esqueleto de combate. La tabla pixelRigs define los anclajes y las máscaras. Las funciones buildSprites, paintRig y outfit preparan las piezas, dibujan las posturas y cambian la paleta. La Sombra utiliza la silueta del jugador. Los cambios de cámara acercan las peleas cortas y abren el encuadre en saltos altos.

El ZIP incluye el atlas de trabajo en art/fighters.png. El fondo magenta funciona como clave de transparencia y no aparece en el combate. Para sustituirlo hay que actualizar también el PNG integrado en spritesReady.src y ajustar los anclajes si cambia la composición.

El archivo index.html contiene el juego completo. Para instalarlo como acceso directo en dispositivos compatibles, conserva los iconos y el manifiesto junto al archivo. Barlow Condensed Bold pertenece a The Barlow Project Authors y se distribuye bajo la licencia SIL Open Font License 1.1, incluida en Barlow-OFL.txt.

## Ranking mundial (opcional)

Viene apagado. El top 10 local funciona sin hacer nada. Para encender el mundial necesitas una cuenta gratis de Supabase:

1. Crea un proyecto gratuito en supabase.com.
2. En el editor SQL de Supabase, ejecuta:

   create table arcade_scores (id bigint generated always as identity primary key, name text check (char_length(name) between 1 and 3), score int check (score > 0 and score <= 999999), fighter text check (char_length(fighter) <= 12), created_at timestamptz default now());
   alter table arcade_scores enable row level security;
   create policy "read scores" on arcade_scores for select using (true);
   create policy "add scores" on arcade_scores for insert with check (true);

3. En `index.html`, busca `RANK_CFG` y pega la URL de tu proyecto y su clave "anon public".
4. Vuelve a publicar. Los puntajes suben al terminar cada corrida y el top 10 mundial se ve en la pestaña WORLD del ranking. Si algo falla, el ranking local sigue funcionando solo.

   **Límite honesto:** la clave anon es pública por diseño (viaja dentro del juego), así que una persona decidida podría enviar un puntaje falso con un script; los límites CHECK de arriba solo evitan disparates (nombres largos, puntajes absurdos). Trata el ranking mundial como amistoso, no a prueba de trampas. Si llega spam, borra las filas en el editor de tablas de Supabase o apaga el mundial vaciando `RANK_CFG`.

## Actualización Thunderfire
Se conserva el paquete definitivo, incluyendo el ranking, cinemática, escalera, desbloqueo y configuración de red. Danny tiene armadura azul, plata y oro, capa roja animada, y dos elementos: fuego y electricidad. El jefe usa puños eléctricos, ráfagas de fuego, dragón, rayos y teletransporte; asciende al perder la mitad de vida. El personaje jugable usa los movimientos avanzados de los demás luchadores. No usa espada de hielo. El escenario del Trono Helado se conserva como arena del jefe.

## Comprobaciones de la versión anterior
Se ejecutaron pruebas del motor en Node y Canvas con entradas simuladas, incluidos combates con los ocho personajes, poderes, remates, clones, armas, duelos con el mismo luchador, entrenamiento y las etapas de Arcade cargadas por separado. Las funciones añadidas (ranking con iniciales, intro, escalera y Danny jugable) también se verificaron en simulación: la intro completa y saltada, la pantalla de ranking en sus dos pestañas, la selección con nueve tarjetas, una pelea con Danny usando sus poderes de jefe, el combate contra el jefe con 150 de vida y el desbloqueo permanente al ganar el Arcade. Antes de publicarla se probó también en un navegador real: peleas en las cuatro arenas con los ocho luchadores, la Sombra, Danny y su fase 2, los menús, un mando de Xbox simulado, los botones táctiles de iPad y una partida en línea completa entre dos navegadores. No se probaron mandos físicos ni teléfonos o tabletas reales.


## Verificación de esta actualización
JavaScript validado con Node. Prueba de Chromium con HTML cargado en memoria: nueve sprites y selección, Thunder Dash con daño, proyectil Dragon Flame, activación del remate, transformación del jefe con 150 HP y cinemática en ambas fases. Antes de publicarla se probó además en un navegador real: peleas en las cuatro arenas, el combate completo contra Danny (fase 2 y Thunderfire Dragon) y Danny jugable, los menús, un mando de Xbox simulado, los botones táctiles de iPad y una partida en línea completa entre dos navegadores. No se verificó el ranking mundial.
