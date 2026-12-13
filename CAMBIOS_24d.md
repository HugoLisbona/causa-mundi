# Imperios · versión web 24d

Subir a HugoLisbona/imperios: **index.html, juego.js, sw.js** (los pack-24b-*.bin no cambian).

## Incluye
- Interfaz para móvil (24c): barra superior desplazable, panel lateral como cajón (☰), vista de ciudad en una columna, gestos táctiles (arrastrar = mover el mapa, pellizcar = zoom, mantener pulsado = ordenar movimiento, doble toque = abrir ciudad).
- **Guardar**: corregido «No se pudo guardar (almacenamiento lleno)». Tras un turno la partida pesaba ~200 MB porque cada obrero guardaba su mapa de rutas (`u._dj`) y cada civilización su lista de sitios (`fac.siteCache`). Ahora no se guardan las cachés: ~450 KB por partida.
- **Aviso «¡obra terminada!»**: salía sin propuestas y solo dejaba Riqueza. Había dos funciones llamadas `advisorRecs` (la de ciudades `advisorRecs(c)` en resources.js y la de ministerios `advisorRecs(f, k)` en panels2.js); la segunda tapaba a la primera. Eso también hacía que la producción por defecto fuera siempre Riqueza y que el botón de cola automática de la vista de ciudad no propusiera nada. Se renombra la de ciudades a `cityAdvisorRecs`.
- **Objetivo**: la ventana muestra también los objetivos propios (★) de la civilización con su estado (cumplido, en marcha, disponible, perdido, no disponible).

## Para el código fuente (próxima entrega)
- Renombrar `advisorRecs(c)` → `cityAdvisorRecs(c)` en resources.js (definición y 3 llamadas).
- No serializar claves `_` de unidades ni `fac.siteCache` en serializeGame.
- Otras funciones duplicadas (la última tapa a la primera): `neutralTurn` (la de guarniciones de ciudades neutrales nunca se ejecuta), `showIntro(done)` (páginas INTRO_PAGES sin uso), `showWorldPanel`.
