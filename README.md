# Costeo de Recetas

Calculadora de costos de recetas con biblioteca de recetas y precios de referencia para Tijuana, B.C. Funciona sin internet una vez instalada.

App: https://valenzuelajesuspsico-ui.github.io/costeo-recetas/

## Qué hay en el repositorio

- `index.html`: la aplicación completa (un solo archivo). **Se genera; no se edita a mano.**
- `sw.js`: hace que la app funcione sin internet y tome la versión nueva cuando hay señal. **Se genera.**
- `manifest.json`, `icon-*.png`: permiten instalarla como app en el teléfono.
- `fuente/`: los archivos de trabajo de donde sale la app.
  - `plantilla.html`: diseño y programa de la app.
  - `base.js`, `libro/`, `seed/`: recetas, consejos, tiendas y precios base.
    - `libro/diario_a.js`, `libro/diario_b.js`, `libro/diario_c.js`: recetas de diario, básicas e intermedias (Larousse Cocina, México Desconocido y Profeco).
    - `libro/limpia.js`: limpia paladares (sorbetes, granizados, encurtido, infusiones…). Cada uno dice cuándo se sirve (`cu`) y para qué alimentos conviene (`pa`); la app lo muestra en la receta, en las tarjetas y en la hoja.
    - `libro/ripert_pasos.js`: las 25 recetas de verduras más sencillas, revisadas a mano.
    - `libro/bases.js`: bases de cocina (fondos, salsas, masas y cremas), con lo que rinde cada una; se ven en el grupo «Bases de cocina».
    - `libro/clasif.js`: nivel, tiempo, tipo de alimento y momento del día de cada receta, para «¿Qué cocinar hoy?». Solo se sugieren las recetas clasificadas.
    - `libro/descripciones.js`: descripciones que explican de qué trata cada platillo.
    - `libro/lleva.js`: calcula la línea «Lleva: …» de cada tarjeta de ideas (los ingredientes que mejor describen el platillo).
    - Las recetas de Ripert que no se han revisado a mano (sin pasos) no se incluyen en la app (`build.js` las quita); los datos siguen en `libro/`.
  - `precios.json`: precios actualizados cada semana (mandan sobre los precios base).
  - `logo/`: logo que aparece en el encabezado y en la hoja compartida.
  - `fuentes.css`: tipografías Dancing Script (títulos) y Nunito (texto), licencia OFL, guardadas dentro de la app para que se vean sin internet.
  - `respaldo/index.html`: portada de la copia de respaldo.
  - `build.js`: une todo y escribe `index.html` y `sw.js`.

## Cómo está pensada para usarse

- Al elegir una receta los precios se ponen solos (tienda elegida; los precios que la persona corrigió mandan). No hay que tocar ningún botón de «estimar».
- El inicio empieza por el buscador. Tolera errores de dedo y, si la receta no existe, lo dice y ofrece pedirla o escribirla pegando o dictando la lista. Lo parecido se muestra aparte y marcado como distinto.
- Primero se cocina y después se costea: al abrir una receta salen ingredientes y pasos, con «Cocinar paso a paso» (un paso por pantalla) y los botones «¿Cuánto cuesta?» y «Lista de compras».
- En «Costear para un evento», al escribir el platillo salen las opciones sin tocar nada; la biblioteca completa va plegada.
- Abrir una idea de «¿Qué cocinar hoy?» lleva a la receta: «Necesitas» (con medidas de cocina aproximadas: piezas, cucharadas, tazas, manojos) y los pasos en la misma pantalla.
- Lo secundario (comparar tienda, recalcular, escalar, compartir, imprimir) está en «Más opciones» y «Compartir o imprimir».
- Las tablas de medidas de cocina (`PZA_G`, `CUCH_G`, `MANOJO`) están en `plantilla.html`; son aproximaciones y siempre se muestra debajo la cantidad exacta.

## Cómo se actualiza

1. Cambiar lo necesario dentro de `fuente/`.
2. Ejecutar `node fuente/build.js` (no necesita instalar nada).
3. Subir los cambios a la rama `main`. GitHub Pages publica en uno o dos minutos y la app toma la versión nueva la siguiente vez que se abre con internet.

`node fuente/build.js --precios` imprime la lista de precios vigente sin escribir nada.

Los precios se actualizan cada lunes de forma automática: la tarea solo cambia `fuente/precios.json` y vuelve a generar la app.
