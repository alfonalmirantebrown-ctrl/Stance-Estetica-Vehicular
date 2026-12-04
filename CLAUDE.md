# CLAUDE.md · Stance Estética Vehicular

Cliente de 888 Studio (Joaquín). Taller de estética vehicular / detailing. Su canal principal es Instagram: @stance_estetica_vehicular.

## Estado

- **Boceto 2 (`index.html`)**: web real de una página, HTML + CSS + JS sin framework (GSAP + ScrollTrigger + Lenis por CDN). Se puede subir a Vercel tal cual.
- Material del cliente en `material/originales/`: `cat-*.jpg` (catálogo, 16 páginas), `info-*.jpg` (logo y datos), `trab-*.jpg` (fotos de trabajos). Las fotos optimizadas para la web están en `img/trabajos/NN.webp` (mismo número que `trab-NN`), y el logo recortado con fondo transparente en `img/brand/logo-stance.png`.

## Datos reales del cliente

- Dirección: Monseñor Orzali, J5425 San Juan. Teléfono/WhatsApp: 0264 588-5063 (`wa.me/5492645885063`). Instagram: @stance_estetica_vehicular.
- Lema (de su catálogo): "Detalles que brillan. Cuidados que impresionan."
- Catálogo con 9 categorías: Lavados, Pulidos, Protecciones, PPF, Interiores, Pre venta, Polarizados, Ópticas y Motos. El detalle de cada servicio está cargado tal cual en el array `CAT` de `index.html`. Marcas que usan: 3D Poxy (acrílico), Mr. Fix (cerámico 1 año), CarPro (cerámico 2 años), New Shield (PPF 175 micrones, 10 años), SolarPro (polarizado, 4 años) y Nano Carbon (polarizado, 5 años).
- **Genérico, a confirmar con Stance:** horarios (con horario cortado sanjuanino), formas de pago, respuestas de las preguntas frecuentes, modelos de auto en la galería (identificados a ojo) y el tiempo de cada servicio. No hay precios: "según el tamaño del vehículo".

## Esencia y estilo (sale de su propio taller y su marca)

- El taller tiene **luces LED hexagonales en el techo** (se reflejan en todos los autos de sus fotos), **piso a cuadros negro y gris con borde rojo** y cartelería negra en la pared ("Pulidos", "Tratamientos", "Interior").
- Logo: letras de bloque blancas en arco, **visor rojo `[ ]` con una × roja**, "Estética vehicular" en itálica con un destello.
- Paleta: negro, blanco y rojo Stance `#e3191b`; grises del piso `#1c1c1e` / `#2b2b2e`.
- Tipografía: **Chakra Petch** 700 en mayúsculas para títulos (tiene las esquinas cortadas, como las letras del logo), **Barlow** para texto y **Barlow Semi Condensed** espaciada en rojo con líneas a los costados para rótulos (copia los rótulos "P R O C E S O S" de su catálogo).

## Qué tiene la web (boceto 2)

1. Portada: el visor del logo encuadra una foto real (Amarok) y al scrollear se agranda mientras el texto se va.
2. Cinta con las marcas que pasaron por el taller.
3. Catálogo como "estaciones" del taller: scroll horizontal fijado en computadora y deslizable en celular. Cada estación abre una ficha lateral con su catálogo real y un botón "Agendar ahora" que lleva a WhatsApp con el servicio ya escrito.
4. Medidor de pulido atado al scroll (0 → 100 %), con las zonas media (60–80 %) y alta (90–100 %), y un capot que pasa de rayado a espejado.
5. Simulador de polarizado: tonos 0/30/15/5 % sobre una vista de las sierras de San Juan, y SolarPro vs Nano Carbon.
6. Kits de PPF: auto visto desde arriba con las zonas de cada kit (seguridad, frontal, completo).
7. Trabajos sobre el piso a cuadros: galería con filtro (autos, SUV y camionetas, motos y náutica) y una "luz hexagonal" que sigue al mouse (el easter egg).
8. Preguntas frecuentes, turno por WhatsApp (el formulario arma el mensaje), dirección con link a Google Maps y horarios.
- `prefers-reduced-motion`: sin scroll fijado ni Lenis; el medidor queda en 100 %.

## Pendientes

- [ ] Que Joaquín y el cliente revisen el boceto 2
- [ ] Confirmar horarios, formas de pago, respuestas de las preguntas frecuentes y modelos de la galería
- [ ] Fotos de interiores, ópticas y antes/después reales (hoy las estaciones usan fotos de trabajos generales)
- [ ] Logo en alta calidad (el actual sale de una captura)
- [ ] Deploy en Vercel y dominio

## Bitácora

- 2026-12-04 · Boceto 2: web real con el catálogo, las fotos y la identidad de Stance (taller, logo, San Juan), demos interactivas y preguntas frecuentes.
- 2026-12-01 · Boceto 1 y referencias de otros talleres de detailing (`REFERENCIAS.md`).
