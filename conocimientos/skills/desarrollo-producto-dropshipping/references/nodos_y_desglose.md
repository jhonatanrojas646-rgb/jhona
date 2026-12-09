# Buscar anuncios ganadores fuera de la competencia directa y desarmarlos

Sale de dos guías: el Node Framework de Tony (@Tonystakkz) y la guía de 4 pasos de Andrei Shemet (@jammer3k), adaptadas a Colombia y LATAM.

## 1. El árbol de nodos (dónde buscar)

La competencia directa es lo que todo el mundo ya mira, así que todos terminan corriendo lo mismo. Los ganadores que nadie ha traído a tu nicho suelen estar en los nichos vecinos.

Se recorre como un árbol, una rama a la vez y hasta el fondo:

1. **Raíz:** el nicho del producto (ejemplo: cuidado de la piel).
2. **Nichos vecinos:** donde el comprador piensa igual, no donde el producto se parece. Para skincare: suplementos, cabello y ropa deportiva. Si no puedes explicar en una frase por qué el comprador es el mismo, no es vecino.
3. **Términos de búsqueda:** de 10 a 20 por nicho, con lo que vive el comprador y no con el nombre del producto:
   - Problemas: hinchazón, acné.
   - Deseos: piel que brille, más energía.
   - Ingredientes: colágeno, magnesio.
   - Rutinas: rutina de noche.
4. **Marcas:** las que claramente corren muchos anuncios con ese término.
5. **Anuncios:** los activos de cada marca, guardando los que pasan las señales.

Cuando una marca se acaba, abre la siguiente. Cuando el término se seca, pasa al siguiente. No se para con el primer anuncio bueno, sino cuando no queda nada por revisar.

Con los conectores de Jhonatan:
- Dropkiller `search_ads` con el término, `countryCodes` CO, MX, EC, ES o BR, `status` ACTIVE y orden `winner` o `duplicates`.
- `search_stores` ordenado por `activeAds` para las marcas.
- `list_store_ads` para los anuncios de una tienda.
- La Biblioteca de Anuncios de Meta como respaldo.

## 2. Señales de que un anuncio gana (Meta no muestra resultados)

Solo se guarda si cumple **al menos dos** a la vez:
- **Días corriendo:** 30 o más es buena señal; 60 o más, fuerte.
- **Comparado con lo normal de esa marca:** si casi todos sus anuncios mueren en una semana y este lleva tres meses, ese es el atípico. Pesa más que el número solo.
- **Versiones:** "Este anuncio tiene varias versiones" o varias copias del mismo creativo. En Dropkiller es `collationCount`.
- **Iteraciones:** la marca sigue sacando anuncios nuevos con el mismo ángulo y otros ganchos o creadores. En Dropkiller se ve con `get_ad_hooks`.

Trampas:
- Marcas que nunca apagan nada: ahí el tiempo corriendo no dice nada.
- Presupuestos de 1 dólar al día que viven meses.
- Marcas con miles de anuncios: empieza por los que tienen más versiones.

## 3. La regla de tres

Si el mismo ángulo gana en **tres o más nichos vecinos** y nadie lo usa en el tuyo, es un ganador sin explotar. Si ya lo usan todos, incluido tu nicho, no hay hueco y se sigue buscando.

Cualquier ángulo o concepto encontrado puede volverse una raíz nueva. Por ejemplo, "ya probé de todo" o "día 1 contra día 30" se buscan como frase para ver en qué nichos gana y en cuál falta.

## 4. Desarmar cada ganador

### Ficha corta (para la hoja de seguimiento)

Columnas:
- Nicho, término y marca.
- Enlace.
- Días corriendo, versiones e iteraciones.
- **Tema:** de qué habla (hinchazón).
- **Ángulo:** por qué debería importarle ("ya probé de todo y nada").
- **Concepto:** la idea que lleva el ángulo (antes y después, lista de cosas que dejó de hacer).
- **Gancho:** primera línea o primeros 3 segundos.
- **Formato:** UGC, fundador a cámara, imagen, clip de podcast.

### Ficha de 1 página (para los 2 o 3 mejores)

1. **Quién:** la persona en una frase. "Una [edad o etapa] que [tiene este problema], ya probó [esto] y quiere [este resultado]." "Mujeres de 25 a 55" es una segmentación, no una persona.
2. **Creencia:** qué cree que causa su problema. Anota la línea exacta donde el anuncio le da la razón y la línea donde agrega la causa nueva.
3. **Dolor:** el ruidoso (lo que duele mañana) y el silencioso (lo que lleva años).
4. **Quién trae el producto y por qué le creen:** autoridad, autoridad prestada ("mi médico me dijo") o alguien del mismo camino.
5. **Por qué esto sí:** la razón nueva de por qué lo anterior falló, que le quita la culpa a la persona, y el mecanismo, que debe ser verdadero, concreto y fácil de imaginar.
6. **Por qué hoy:** la oferta real, la garantía o el pago contra entrega, y lo que cuesta esperar.

Si una sección queda vacía, ahí hay un hueco: en tu entendimiento o en el anuncio.

## 5. Traducir, no copiar

Un gancho que funciona para una proteína no sirve palabra por palabra para un sérum. Se toma el ángulo y el concepto y se reconstruye para el producto, el avatar colombiano y las políticas de Meta y TikTok. Se mantienen las 6 respuestas de la ficha y se cambia una sola cosa por anuncio nuevo (ver los 9 ejes en la skill brief-videos-editor).

## 6. Probar el mecanismo antes que el formato (Johnny Kam)

Para entrar a un ángulo o mercado nuevo con el mismo producto:

1. **Lista de ángulos posibles:** pide 10 o más que el ingrediente y la presentación puedan sostener de verdad. Sirve para descartar, no para elegir.
2. **Elige el que ya tenga gasto ajeno:** entre esos, el que competidores o productos vecinos ya estén pautando. Inventar un mercado desde cero es el error caro.
3. **Cuatro mecanismos, un formato:** busca los 4 mecanismos que más se repiten entre los ganadores de ese mercado, aunque sean de otro tipo de producto. Quédate solo con los que sean verdad para el tuyo y pásalos por un mismo formato que ya te haya funcionado. Así lo único que cambia es el mecanismo.
4. **El que gane se prueba en otros conceptos**, y ahí sí se itera.

Cuidado: si el ángulo nuevo se parece mucho al viejo, atrae a los mismos compradores y no suma clientes.

## 7. Ojo con Colombia y LATAM

- Los ejemplos de estas guías son de marcas de EE. UU. con prueba de 90 noches y devoluciones. En Colombia, el equivalente que baja el riesgo es pagar al recibir.
- Buscar primero en mercados vecinos con comprador parecido (MX, EC, BR, ES) antes que en EE. UU.
