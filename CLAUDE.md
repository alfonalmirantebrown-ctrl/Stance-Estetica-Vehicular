# CLAUDE.md · Stance Estética Vehicular

Cliente de 888 Studio (Joaquín). Taller de estética vehicular / detailing. Su canal principal es Instagram: @stance_estetica_vehicular.

## Estado

- **Boceto 3 (`index.html`)**: web real de una página, HTML + CSS + JS sin framework (GSAP + ScrollTrigger + Lenis por CDN). Se puede subir a Vercel tal cual.
- Material del cliente en `material/originales/`: `cat-*.jpg` (catálogo, 16 páginas), `info-*.jpg` (logo y datos), `trab-*.jpg` (fotos de trabajos). Las fotos optimizadas para la web están en `img/trabajos/NN.webp` (mismo número que `trab-NN`), y el logo recortado con fondo transparente en `img/brand/logo-stance.png`.

## Datos reales del cliente

- Dirección: Monseñor Orzali, J5425 San Juan. Teléfono/WhatsApp: 0264 588-5063 (`wa.me/5492645885063`). Instagram: @stance_estetica_vehicular.
- Lema (de su catálogo): "Detalles que brillan. Cuidados que impresionan."
- Catálogo con 9 categorías: Lavados, Pulidos, Protecciones, PPF, Interiores, Pre venta, Polarizados, Ópticas y Motos. El detalle de cada servicio está cargado tal cual en el array `CAT` de `index.html`. Marcas que usan: 3D Poxy (acrílico), Mr. Fix (cerámico 1 año), CarPro (cerámico 2 años), New Shield (PPF 175 micrones, 10 años), SolarPro (polarizado, 4 años) y Nano Carbon (polarizado, 5 años).
- **Genérico, a confirmar con Stance:** horarios (con horario cortado sanjuanino), formas de pago, respuestas de las preguntas frecuentes, modelos de auto en la galería (identificados a ojo) y el tiempo de cada servicio. No hay precios: "según el tamaño del vehículo".

## Nav

- Logo + Servicios/Trabajos/Preguntas/Turnos + **"Agendar" como texto rojo, sin rectángulo** (pedido de Joaquín), con una línea que aparece al pasar el mouse.

## Esencia y estilo (sale de su propio taller y su marca)

- El taller tiene **luces LED hexagonales en el techo** (se reflejan en todos los autos de sus fotos), **piso a cuadros negro y gris con borde rojo** y cartelería negra en la pared ("Pulidos", "Tratamientos", "Interior").
- Logo: letras de bloque blancas en arco, **visor rojo `[ ]` con una × roja**, "Estética vehicular" en itálica con un destello.
- Paleta: negro, blanco y rojo Stance `#e3191b`; grises del piso `#1c1c1e` / `#2b2b2e`.
- Tipografía (cambiada 2026-12-07: Joaquín sentía que Chakra Petch + Barlow "parecía IA"): **una sola familia, Archivo**, con ancho variable. Títulos en mayúsculas Archivo 800 ancha (`font-stretch:118%`, en el hero 125%), texto en Archivo normal, la firma del hero en Mr Dafoe (cursiva unida y filosa; descartada Yellowtail por redondeada) y etiquetas/botones en Archivo semicondensada espaciada. **Sin rótulos chicos arriba de los títulos** (pedido de Joaquín, 2026-12-06: se sacaron todos; el único que queda es dentro de la solapa de servicios). Rojo para texto chico sobre negro: `--rojo-txt` `#ff4d45` (el `#e3191b` no llega al contraste mínimo en letra chica). Descartadas: Chakra Petch, Barlow, Barlow Semi Condensed.

## Qué tiene la web (boceto 3)

1. **Hero = STANCE sola, plana y prolija, apenas curvada** (pedido de Joaquín, 2026-12-07): la palabra en Archivo 800 ancha, centrada sobre negro, sin luces. Está **levemente curvada como si envolviera al que mira** (cada letra apoyada en un cilindro grande alrededor del usuario: las de las puntas un poco más cerca y giradas hacia el centro; CSS 3D, radio = 0,78 × ancho de la palabra; Joaquín la pidió más marcada dos veces, en `curvar()`). Debajo, **"Estética vehicular" en rojo en cursiva unida (Mr Dafoe, letra de firma a pincel, con trazos más filosos; Joaquín pidió una menos redondeada que Yellowtail) que se escribe de izquierda a derecha al cargar: **un auto rojo visto desde arriba (se ve el techo; sedán normal, ni deportivo ni de dibujito, SVG) pasa por encima y la frase queda como el rastro de sus ruedas traseras** (pedido de Joaquín; antes era un autito de costado). Máscara + auto sincronizados con requestAnimationFrame, 4,2 s, arranca y frena suave; al terminar el auto sigue de largo, acelera y sale de la pantalla (pedido de Joaquín). Joaquín aclaró que "cursiva" es letra unida, no itálica. Al scrollear, la portada sube y se desvanece. Con `prefers-reduced-motion` el texto aparece entero. **Descartado (no volver):** STANCE en 3D tipo arranque de Pixar con reflector, nube de luz y letras que suben (se sacó todo el código de three.js del hero; three.js queda solo para el auto de PPF).
- **Pantalla de carga** (pedido de Joaquín: en vez de una ruedita): STANCE en contorno que **se llena de blanco de abajo hacia arriba** con una línea roja marcando el nivel, en el mismo lugar donde queda la palabra del hero; al llenarse se funde y aparece el hero. Avanza con la carga real (evento `load`, como mínimo ~1 s, como máximo 7 s) y frena el scroll mientras está. El auto de la firma arranca recién cuando termina (promesa `cargado`).
- **Fluidez y aparición** (pedido de Joaquín, 2026-12-07): el auto 3D de PPF se arma en segundo plano apenas termina la carga (ya está listo al llegar a la sección) y aparece con fundido; las fotos de Trabajos y de las tarjetas de servicios se bajan después de la carga y aparecen suaves; los títulos de sección se llenan de abajo hacia arriba al entrar (mismo gesto que la carga) y los bloques de al lado suben apenas, escalonados (clases `.ap` / `.ap2`). Todo se apaga con `prefers-reduced-motion`.
2. Cinta con las marcas que pasaron por el taller.
3. **"Nuestros servicios."** (antes "Elegí la estación"; el párrafo explicativo se sacó, pedido de Joaquín). Scroll horizontal fijado en computadora y deslizable en celular: a Joaquín le gusta, no tocarlo. Cada tarjeta se abre como una **solapa hacia la derecha** (pedido de Joaquín, reemplaza al panel lateral): la tarjeta se ensancha, muestra el catálogo real con "Agendar este servicio" (lleva al asistente de turnos con el servicio ya elegido) y se cierra con la flechita ← (o Escape). En celular la solapa se corre sola a la vista.
4. **Kits de PPF con un auto 3D real** (pedido de Joaquín: los kits salen del catálogo de Stance, se quedan). `models/auto-ppf.glb` = «chevrolet onix» de **uzb_rx7** (Sketchfab), licencia **CC BY 4.0** → el crédito es obligatorio, no sacarlo (está en la nota debajo del auto 3D). Reemplazó a la Ferrari (pedido de Joaquín: un auto cotidiano, no un superauto; lo bajó él de Sketchfab). Se apoyó en el piso, se escaló 0,95 y se optimizó con gltf-transform (meshopt + WebP 512, sin juntar materiales) de 14 MB a 1,9 MB. La pintura reemplaza los materiales `primary` e `instance_0.0` (las dos capas de la carrocería) y el vidrio a `glass` y `onix_90_8.0`; todo de doble cara porque el modelo trae caras dadas vuelta. three.js r147 (UMD) por CDN, se carga recién cuando te acercás a la sección. Las zonas de cada kit se pintan en rojo con un shader por cajas en coordenadas del modelo (frente = −Z): ver `KITS` en `index.html`. La cámara viaja a la vista de cada kit.
5. **Trabajos = viaje de cámara entre las fotos** (pedido de Joaquín, 2026-12-07): fondo negro liso, título "Salidos del taller." arriba a la izquierda, y las 19 fotos sueltas en el espacio (sin bordes ni textos), de tamaños distintos, alternando izquierda y derecha a distintas alturas y profundidades. Al scrollear, la sección queda fija y **la cámara se mueve hacia la derecha, como recorriendo una línea de tiempo** (cambio de Joaquín: antes avanzaba hacia adentro), con un vaivén lento arriba y abajo y un leve acercarse y alejarse. Cada foto está a distinta altura y distancia (profundidad), así que las cercanas pasan más rápido que las lejanas. Movimiento **suave, lento y natural** (Joaquín lo pidió más lento tres veces): la cámara sigue al scroll con un resorte amortiguado (arranca y frena de a poco, no depende de los cuadros por segundo; `w=1.6`) y el vaivén es muy lento. Todo el recorrido entra en 440vh. Fotos **chicas y poco encimadas** (pedido de Joaquín): más separadas en la línea y con menos variación de profundidad. El título queda siempre adelante de las fotos. Perspectiva CSS 3D, sin three.js; solo anima mientras se ve. Con `prefers-reduced-motion`: grilla simple quieta. Probado y descartado: el caminito en S con foto flotante y el collage tipo pizarrón de detective que aparecía al pasar el cursor ("no está bueno"), el paño que limpia ("muy fantasioso"). Fotos y orden en `TR`.
6. Preguntas frecuentes (9).
7. **Turnos: asistente de 5 pasos** (Servicio → Vehículo → Horario → Tus datos → Revisar), armado con las pautas de Baymard y de los turnos online de concesionarias: listas para elegir en vez de texto libre, una cosa por paso, errores claros al lado del campo, resumen con "Cambiar" en cada fila, los datos se guardan si recargás. Evita los errores típicos: marca repetida en el modelo, nombre de la persona en el modelo y al revés, mail o teléfono en el modelo. **No se elige el día** (pedido de Joaquín, 2026-12-07): solo la franja horaria (mañana 9–13 / tarde 16–20, sábados no); Stance responde por WhatsApp qué día se puede dejar el vehículo, y el mensaje termina con "¿Qué día puedo dejar el vehículo?". PPF pide kit; polarizado pide tono. Mensaje final: "*Pedido de turno desde la web*", con servicio, vehículo, horario, nombre y comentario.
- **Sacado por pedido de Joaquín (no volver a poner):** foto de la camioneta en el hero, focos/reflectores dibujados en el hero, medidor de pulido ("Cuánto rayón sacamos"), simulador de polarizado ("Probá el tono antes de venir"), párrafo de "Elegí la estación".
- **Celular:** barra fija abajo con "Agendar turno" + WhatsApp (`.barra-movil`): aparece después del hero y se esconde en Turnos.
- **Sin pie de página** (pedido de Joaquín, 2026-12-07: se sacó el bloque con fondo a cuadros y los links Servicios/Trabajos/Preguntas/Turnos). El crédito CC BY del Onix, que es obligatorio, pasó a la nota debajo del auto 3D. **Para compartir:** favicon `img/brand/icono.svg` (el visor `[×]` del logo) + `icono-180.png`, y `img/og.jpg` (1200×630, captura de la portada). Cuando haya dominio, pasar `og:image` a URL completa.
- `prefers-reduced-motion`: hero con el texto entero de entrada, sin Lenis ni scroll fijado, auto 3D quieto.

## Skills

- **impeccable** (github.com/pbakaus/impeccable, Apache 2.0) en `.claude/skills/impeccable` (+ sus agentes en `.claude/agents/`). Comandos: `/impeccable critique`, `audit`, `polish`, etc. El programa que usa se baja solo a `~/.impeccable` (no va al repo). Los hooks automáticos NO están activados. Sus sugerencias no pisan decisiones de Joaquín (ej. los rótulos copiados del catálogo).
- Análisis guardados en `.impeccable/critique/` (el primero: 28/36, 0 bloqueantes, 4 importantes). Arreglado todo menos: Trabajos (esperando inspiración), las 9 opciones del asistente (que Stance diga cuáles piden más), datos de ejemplo, la cinta de marcas (se queda). El Ferrari ya se cambió por el Onix.

## Pendientes


- [ ] Que Joaquín y el cliente revisen el boceto 2
- [ ] Confirmar horarios, formas de pago, respuestas de las preguntas frecuentes y modelos de la galería
- [ ] Fotos de interiores, ópticas y antes/después reales (hoy las estaciones usan fotos de trabajos generales)
- [ ] Logo en alta calidad (el actual sale de una captura)
- [x] Deploy en Vercel (2026-12-07): equipo `888-estudio`, proyecto `stance-estetica-vehicular` (`prj_l1LUcvo6S0the2u8NxOA66v1LnGw`). Link: https://stance-estetica-vehicular.vercel.app . El proyecto **no quedó conectado a GitHub**: cada cambio se sube creando un deploy desde el repo (rama `main`) con la herramienta de Vercel. `.vercelignore` deja afuera `material/`, `.claude/` y los `.md`.
- [ ] Dominio propio

## Bitácora

- 2026-12-07 · Fuera el pie de página (el crédito del Onix pasó debajo del auto 3D). Deploy en Vercel.
- 2026-12-07 · Pantalla de carga con STANCE que se llena; auto 3D precargado; fotos sin saltos; títulos y bloques que aparecen suaves; curva del hero más marcada.
- 2026-12-07 · Hero: el auto sigue de largo y sale de la pantalla; firma en Mr Dafoe (cursiva menos redondeada).
- 2026-12-07 · Hero: el auto que escribe ahora se ve desde arriba (sedán normal) y la frase sale de sus ruedas.
- 2026-12-07 · Hero: curva de STANCE más marcada; escritura más lenta, ahora la deja un autito rojo que pasa.
- 2026-12-07 · Hero: STANCE apenas curvada, como envolviendo al que mira; "Estética vehicular" ahora en cursiva unida (Yellowtail) que se escribe en rojo.
- 2026-12-07 · Hero: STANCE sola y plana, con "Estética vehicular" que se escribe en rojo al cargar. Tipografía nueva: Archivo en toda la web.
- 2026-12-07 · Trabajos: movimiento de cámara más suave y natural (arranca y frena de a poco), vaivén más lento.
- 2026-12-07 · Trabajos: cámara todavía más lenta, fotos más chicas y menos encimadas.
- 2026-12-07 · Trabajos: la cámara ahora va hacia la derecha como una línea de tiempo, más lenta y con fotos más variadas en altura y distancia.
- 2026-12-07 · Trabajos: ahora una cámara avanza de frente entre las fotos al scrollear, con vaivén suave y poco scroll. Fuera el collage.
- 2026-12-07 · Trabajos: collage tipo pizarrón de detective sobre el caminito; las fotos aparecen al pasar el cursor y se desvanecen.
- 2026-12-07 · Turnos: fuera la elección del día; solo se elige la franja horaria y Stance responde qué día dejar el auto.
- 2026-12-07 · Kits de PPF: la Ferrari se cambió por un Chevrolet Onix con licencia libre (CC BY, crédito en el pie); zonas de cada kit ajustadas al auto nuevo.
- 2026-12-06 · Arreglos del análisis (celular primero, todo menos Trabajos): fuera los rótulos chicos sobre los títulos, barra fija de Agendar/WhatsApp en celular, STANCE visible al instante, rojo más legible, favicon e imagen para compartir, links en el pie.
- 2026-12-04 · Instalada la skill impeccable y primer análisis de la web (28/36).
- 2026-12-04 · Hero: "Estética vehicular" más cursiva, letras que suben una por una al scrollear. Nav: "Agendar" sin rectángulo.
- 2026-12-04 · Hero: nube más tenue, "Estética vehicular" en rojo y cursiva debajo, letras más reales (cantos redondeados, sombra de apoyo, grano).
- 2026-12-04 · Hero: palabra centrada, sin luces rojas, piso con nube de luz blanca y la luz sale del que mira, como un reflector.
- 2026-12-04 · Hero nuevo: STANCE en 3D sobre el piso del taller, con luces tenues, como el arranque de una película.
- 2026-12-04 · Servicios: la ficha ahora es una solapa que se abre hacia la derecha desde la tarjeta, con flechita para cerrar.
- 2026-12-04 · Boceto 3: hero tipo estudio con focos, "Nuestros servicios", kits de PPF en un auto 3D, trabajos en un caminito en S y turnos paso a paso. Fuera el medidor de pulido y el simulador de polarizado.
- 2026-12-04 · Boceto 2: web real con el catálogo, las fotos y la identidad de Stance (taller, logo, San Juan), demos interactivas y preguntas frecuentes.
- 2026-12-01 · Boceto 1 y referencias de otros talleres de detailing (`REFERENCIAS.md`).
