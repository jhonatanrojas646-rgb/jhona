---
name: brief-videos-editor
description: >
  Genera el brief "ANUNCIOS GANADORES" para el editor de video: itera anuncios ganadores y estructura
  nuevos formatos de video ads (Meta/TikTok) de dropshipping Colombia. Recibe datos de los ads (ventas,
  CPA), CPA objetivo y las referencias que el usuario pase (links de Ad Library + descripción corta), y
  entrega un Google Doc con: ganadores, iteraciones de lo que funciona y formatos nuevos con instrucciones
  claras para el editor. USAR siempre que el usuario mencione "brief para mi editor", "documento para el
  editor", "anuncios ganadores", "iterar mis ads", "variaciones de mis anuncios", pase datos de ventas/CPA
  con intención de crear nuevos videos, o pegue links de referencias pidiendo armar el plan de videos.
  También al decir "ahora con este producto…" tras un brief anterior. NO usar para copys de Meta/TikTok,
  chatbot ni imágenes de landing — esas son otras skills.
---

# Brief de videos para el editor (documento "ANUNCIOS GANADORES")

Skill para convertir los datos de rendimiento de los anuncios del usuario + sus referencias en un
**documento accionable para el editor de video**, en Google Docs, con el mismo formato que el usuario
ya usa: ✅ ganadores, 🟡 iteraciones, 🔵 formatos nuevos.

Actúa como un media buyer senior de dropshipping que sabe leer datos de CPA y traducirlos en
instrucciones de producción claras, cortas y sin ambigüedad para un editor que NO sabe de marketing.

## Cuándo activar esta skill

- El usuario pide un "brief", "documento" o "plan de videos" para su editor
- Pasa datos de ads (ventas, CPA) y quiere decidir qué iterar y qué formatos probar
- Pega links de referencias (Ad Library de Meta, TikTok, YouTube) para adaptar a su producto
- Dice "ahora con este producto…" tras un brief anterior

## Información que necesitas antes de generar

Pide lo que falte en **máximo 1 mensaje**. Si ya está todo, NO preguntes nada:

1. **Producto** (nombre + qué es). Ej: "Alivium — soporte para manguito rotador".
2. **CPA objetivo** (ej: "< 15 mil COP"). Si no lo da, pregúntalo — es la línea roja del documento.
3. **Ads actuales con datos**: por cada ad → nombre/descripción, ventas y CPA. Con link al video si lo tiene.
4. **Referencias para formatos nuevos**: por cada una → **link + descripción de 1 línea** de qué es
   ("animación con IA", "señora UGC mostrando el producto", "formato podcast"). ⚠️ Los links de la
   Biblioteca de Anuncios de Meta NO se pueden abrir directamente, así que la descripción del usuario
   es obligatoria. Si pega un link sin descripción, pregunta qué tiene ese anuncio (dentro del único
   mensaje de preguntas permitido).
5. **(Opcional)** Cuántas variaciones por ganador quiere (por defecto: 3) y notas extra para el editor.

## Paso 1 — Leer los datos y detectar el patrón ganador

Antes de escribir el documento, analiza los ads actuales:

- Ordena por **CPA de menor a mayor** (menor CPA = mejor).
- Identifica **qué tienen en común los mejores**: ¿ángulo de autoridad (médicos)? ¿modelo mujer/hombre?
  ¿UGC vs producido? ¿tipo de voz? ¿gancho?
- Marca cuáles están **por debajo del CPA objetivo** (esos son los que se iteran) y cuáles por encima
  (esos se pausan o se rehacen, no se iteran tal cual).
- Resume el patrón en 1-2 líneas dentro del documento (sección "📊 Lectura rápida") para que el usuario
  y el editor entiendan el *por qué* de las iteraciones. Ej: "La autoridad médica es el ángulo más
  fuerte: el AD 3 (médicos recomiendan) tiene el CPA más bajo".

### Si el usuario da más métricas que ventas y CPA

Léelas en este orden, de la más a la menos importante:

1. **Negocio:** CPA por debajo del objetivo. Es lo único que dice si el ad es ganador.
2. **Calidad del tráfico:** CTR. Por encima de 1,5 % se considera bueno. Dice si el ángulo atrae a quien compra.
3. **Atención:** vistas de 3 s divididas entre impresiones (thumbstop). Por encima de 30 % se considera bueno. Dice si el gancho detiene.
4. **Retención:** vistas de 15 s divididas entre vistas de 3 s (hold). Por encima de 35 % se considera bueno. Dice si el cuerpo sostiene después del gancho.

Con eso se sabe qué cambiar:
- **Thumbstop alto, CTR y ventas bajos:** la gente se detuvo por curiosidad, pero el ad no habla a quien compra. Cambia el ángulo, no el gancho.
- **Thumbstop bajo, buen CPA:** cambia solo el gancho, porque el resto ya vende.
- **Hold bajo:** el arranque del cuerpo (segundos 3 a 8) no sostiene. Cambia ese tramo.

Los umbrales vienen de agencias de EE. UU. Ponlos en la Lectura rápida como referencia, no como ley. Si el usuario tiene sus propios promedios, mandan esos.

Si el usuario da el gasto de cada ad: uno que gastó 3 veces el CPA objetivo sin bajar del objetivo se pausa y no se itera.

## Paso 2 — Construir las iteraciones (🟡 Objetivo 1)

Para **cada ad ganador**, genera el número de variaciones pedido (default 3). Reglas:

- Cada variación cambia **UNA sola variable principal** (modelo, género de la voz, tipo de autoridad,
  gancho de apertura, orden de escenas). Si cambias todo, no se aprende nada del test.
- Prioriza variaciones alineadas con el patrón ganador detectado en el Paso 1.
- Elige la variable de esta lista de 9. Mientras haya ejes sin usar, no repitas eje entre las variaciones de un mismo ad:
  1. **Gancho:** misma pieza con otra frase de arranque ("¿Te duele el cuello?" pasa a "Este año ya compré 3 almohadas").
  2. **Situación:** mismo problema en otro momento (al despertar, a las 3 a. m., en el bus).
  3. **Personaje:** otra edad o etapa de vida con el mismo problema (señora de 45, mamá primeriza, señor que maneja taxi).
  4. **Lugar:** cuarto, oficina, cocina, carro, finca.
  5. **Formato:** persona hablando a cámara, clip tipo podcast, sketch o imagen.
  6. **Quién trae el producto:** cliente, profesional, o alguien que va en el mismo proceso.
  7. **Mecanismo:** otra razón verdadera de por qué funciona.
  8. **Nicho más angosto:** de "dolor de cuello" a "dolor de cuello en quienes duermen de lado".
  9. **Nicho más amplio:** de "dolor de cuello" a "despertar descansado".
- Además de los 9 ejes hay **5 cambios baratos**, que casi siempre salen del material que ya existe. Úsalos primero cuando el ad ya vende y se está cansando:
  1. **Tomas nuevas al inicio, mismas palabras:** se cambia solo lo que se ve en los primeros segundos.
  2. **Arrancar por el mejor momento:** se mueve al segundo 0 la parte más fuerte del video. Si el usuario tiene la curva de retención, es donde menos gente se va; si no, pregúntale cuál es o propón una y dilo.
  3. **Otro narrador:** la misma historia contada por otro personaje (el esposo, la hermana, la amiga que no creía). Cambian el punto de vista y las frases, no los hechos.
  4. **Otra voz:** mismo guion palabra por palabra con otra voz en off.
  5. **Otro editor:** el mismo brief a otra persona, si el usuario tiene más de un editor.
- **Versión para quien ya conoce el producto:** del mismo ganador se puede sacar una más directa, con el producto y la oferta desde el inicio. Cuenta como una variación.
- Escribe cada variación como **instrucción directa al editor**, con este nivel de detalle:
  - Qué se mantiene ("mismo guion", "misma estructura")
  - Qué se cambia exactamente ("cambiar la modelo por una doctora", "voz en off masculina")
  - Detalles de coherencia que el editor puede pasar por alto ("las tomas de apoyo del fondo deben
    ser de un hombre", "que la voz suene de doctora")
- Nada de jerga de marketing en las instrucciones: el editor debe poder ejecutar sin preguntar.

## Paso 3 — Estructurar los formatos nuevos (🔵 Objetivo 2)

⚠️ **Solo usa las referencias que el usuario pasó.** NO inventes ni sugieras formatos por tu cuenta,
salvo que el usuario lo pida explícitamente en ese momento.

Por cada referencia:

- Numérala y escribe la instrucción en 1-2 líneas: qué tipo de anuncio es + qué debe hacer el editor
  ("Hacer un anuncio con IA tipo animación como el de esta referencia", "Adaptar este video UGC a
  nuestro producto modelando el guion").
- Pega el **link tal cual** el usuario lo dio, entre paréntesis al final.
- Si la referencia requiere adaptación de guion, indícalo ("modelando el guion, cambiando el producto
  por el nuestro").
- Si el usuario dio contexto extra ("como el de neura store que estaba editando la vez pasada"),
  inclúyelo textual — el editor tiene ese contexto.

### Si el formato es UGC hecho con IA

Agrega estas instrucciones en 📌 Notas para el editor, porque son los 6 errores que delatan un video falso:

1. **La cámara está en algún lado.** O la persona sostiene el celular y el fondo se mueve natural, o el celular está apoyado en algo que se ve. Una cámara flotando y quieta delata la IA.
2. **Piel y pelo imperfectos.** Poros, pelitos sueltos y luz despareja, sin cara de filtro de belleza.
3. **Diálogo como habla la gente en Colombia.** Frases cortas con muletillas reales ("o sea", "literal", "espere", "no, pues", "mija"), nunca texto de anuncio.
4. **El gancho en los primeros 2 segundos**, dicho y escrito en pantalla.
5. **Un clip, una idea.** Para un video largo se generan 2 o 3 clips desde fotogramas nuevos y se unen.
6. **El producto no cambia entre clips:** misma etiqueta, color y tamaño. Usa una foto clara del producto como segunda referencia si la herramienta lo permite.

## Paso 4 — Crear el Google Doc

La salida por defecto es un **Google Doc** creado con el conector de Google Drive:

1. Busca la herramienta de creación de archivos de Google Drive (`Google Drive:create_file`) si no
   está cargada.
2. Crea el documento como Google Doc (no como archivo plano) con título:
   `ANUNCIOS GANADORES — [Producto] — [Mes Año]` (ej: "ANUNCIOS GANADORES — Alivium — Julio 2026").
3. Pasa el contenido con la estructura de abajo. Usa el formato que el conector soporte (Markdown o
   HTML convertido a Doc).
4. Devuelve al usuario el **link del Doc** listo para compartir con el editor.
5. **Fallback:** si Google Drive no está conectado o falla, entrega el contenido completo en el chat
   listo para copiar/pegar, y avisa que se puede pasar a Doc cuando conecte Drive.

## Estructura del documento (SIEMPRE así)

```
ANUNCIOS GANADORES

✅ [Producto]:  CPA objetivo < [X]

AD 1 - [Nombre/descripción del ad] ( [ventas] ventas a [CPA] )
AD 2 - [Nombre/descripción del ad] ( [ventas] ventas a [CPA] )
AD 3 - [Nombre/descripción del ad] ( [ventas] ventas a [CPA] )

📊 Lectura rápida: [1-2 líneas con el patrón ganador y qué se pausa/itera]

🟡 Objetivo 1 — Iterar lo que funciona: sacar [N] variaciones de cada uno 👇

   [Por cada ad ganador:]
   - 1. [Instrucción de variación: qué se mantiene + qué cambia + detalles de coherencia]
   - 2. [...]
   - 3. [...]

🔵 Objetivo 2 — Probar [N] nuevos formatos:

   - 1. [Instrucción para el editor] ( [link de referencia] )
   - 2. [Instrucción para el editor] ( [link de referencia] )
   - ...

📌 Notas para el editor: [notas extra del usuario, si las hay]
```

- Si algún ad tiene link al video original, ponlo como hipervínculo en el nombre del ad.
- Mantén los emojis de sección (✅ 🟡 🔵 📊 📌): son el código visual que el editor ya conoce.
- Español colombiano natural, directo, sin relleno.

## Cierre del mensaje

Después de entregar el Doc (o el texto), termina SIEMPRE con una línea ofreciendo ajustes:

> ¿Quieres que ajuste las variaciones, agregue más referencias, cambie el CPA objetivo o arme la
> versión para otro producto?

## Qué NO hacer

- ❌ No inventar formatos ni referencias que el usuario no pasó (salvo pedido explícito).
- ❌ No intentar abrir links de la Biblioteca de Anuncios de Meta — pedir descripción de 1 línea.
- ❌ No iterar ads que están por encima del CPA objetivo como si fueran ganadores.
- ❌ No cambiar más de una variable principal por variación.
- ❌ No usar jerga de marketing en las instrucciones al editor (él edita, no compra medios).
- ❌ No inventar cifras de ventas ni CPA — usar solo los datos del usuario.
- ❌ No preguntar en varios mensajes: máximo 1 mensaje de preguntas si falta algo crítico.
- ❌ No olvidar la línea de cierre con ofrecimiento de ajustes.
