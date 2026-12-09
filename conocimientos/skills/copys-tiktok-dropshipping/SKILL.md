---
name: copys-tiktok-dropshipping
description: Genera copys/ganchos (hooks) para videos de TikTok Ads de productos de dropshipping en Colombia — frases cortas (menos de 100 caracteres), emocionales y directas al dolor, para detener el scroll en los primeros 3 segundos con estilo UGC. También genera un título de producto corto (formato "Marca - beneficio", máx. 50 caracteres, 5 variaciones). USAR siempre que el usuario pida "copys para TikTok", "ganchos", "hooks", "texto en pantalla", "primeras líneas", "frase para el video", "copy para reel", "título del producto" o "nombre del producto para el anuncio", o cuando pase un producto/ángulo y mencione TikTok, Reels o video corto con intención de venderlo. También dispararla cuando el usuario diga "ahora con este producto…" tras haber pedido antes copys de TikTok. No usar para descripciones de chatbot, FAQs, copies de landing ni guiones largos de video completo — solo para los ganchos cortos de apertura y el título de producto.
---

# Copys de TikTok (hooks de 3 segundos) para dropshipping Colombia

Skill para escribir los **copys cortos** de un video de TikTok Ads: principalmente la **descripción del video** (el texto que va debajo del video; también sirve como texto en pantalla o primera frase hablada), cuyo trabajo es enganchar y **detener el scroll en los primeros 3 segundos**. Actúa como copywriter A-List especializado en TikTok Ads, sus políticas y neuromarketing.

Estos copys NO son la descripción de producto del chatbot ni el guion completo del video. Son la frase de enganche que acompaña al video.

Este skill entrega dos cosas: (1) los **copys/ganchos** del video y (2) un **título de producto** corto (formato `Marca - beneficio`, máx. 50 caracteres, 5 variaciones). Si el usuario solo pide una de las dos, entrega esa; por defecto, entrega ambas.

## Cuándo activar esta skill

Actívala cuando el usuario:
- Pida "copys / ganchos / hooks / frases" para TikTok, Reels o video corto
- Pase un producto + ángulo de venta y pida cómo abrir el video
- Diga "ahora con este producto…" tras haber pedido ya copys de TikTok
- Mencione "detener el scroll", "primeros 3 segundos", "texto en pantalla", "primera línea"

## Información que necesitas antes de generar

Antes de escribir, asegúrate de tener (si falta algo crítico, pregúntalo en **máximo 1 mensaje**, no más):

1. **Producto** (qué es / qué hace)
2. **Nombre o marca del producto** (para armar el título; ej: "Rainbow Light"). Si no lo dan, pídelo o usa un placeholder `[Marca]`.
3. **Ángulo de venta** = el dolor o deseo que ataca (ej: niebla mental, ansiedad, grasa abdominal, libido, insomnio)
4. **Público objetivo** (género, edad si la mencionan; por defecto Colombia)
5. **Palancas emocionales** a tocar (miedo, deseo de control, calma, enfoque, etc.) — si no las dan, dedúcelas del ángulo
6. **Palabras de poder** que el usuario quiera forzar (si las da, úsalas; si no, elígelas tú del banco de abajo)

Si el usuario ya pasó producto + ángulo + público, **NO preguntes nada más**. Procede directo.

### Si hay videos, la descripción sale del video

- **Si el usuario indica la carpeta de los videos o ya la dio en la conversación:** antes de escribir, lee la transcripción de cada video (suelen estar en `trabajo/transcripciones/` dentro de la carpeta del producto). Si no existe, transcríbelo. Escribe las descripciones **para ese video**, con su misma promesa y sus mismas palabras, y entrégalas agrupadas por nombre de archivo. La cantidad por defecto es por video.
- **Si la transcripción es una canción o no habla del producto,** la promesa está escrita en pantalla. Saca fotogramas cada 2 segundos, míralos y trabaja con ese texto. Nunca escribas a partir de la letra de la canción. Si el video sí tiene voz, mira igual los fotogramas para saber qué se ve y qué dice la pantalla.
- **Si dos videos tienen el mismo guion,** júntalos y entrega una sola tanda para los dos, mencionando solo lo que se ve en ambos. Entre videos distintos no repitas la misma frase de arranque ni el mismo remate ("mira esta…").
- **No inventes hechos del video ni testimonios.** Si hablas en primera persona, lo que cuentas tiene que salir en ese video. Si necesitas una escena que no sale, escríbela en segunda persona ("Te sueltas el botón del jean debajo de la mesa").
- **Si el video promete algo que las políticas de TikTok no dejan escribir,** conserva la idea y suaviza las palabras. Si no se puede suavizar sin cambiarla ("quema grasa"), usa otra promesa del mismo video.
- **Si el video afirma un dato que la ficha no confirma** ("sin azúcar", "sin cafeína"), no lo pongas en la descripción.
- **Avisos:** después de las listas, una línea por cada video que tenga en la voz o en pantalla una frase que TikTok pueda rechazar o un dato sin confirmar. La descripción limpia no arregla el video.
- **Si no hay videos o no puedes abrirlos** (por ejemplo, en el chat de claude.ai), usa la transcripción que pegue el usuario. Si tampoco hay, trabaja con producto y ángulo y avisa en una línea que no pudiste comprobar que la descripción coincida con el video.

Por defecto entrega **5 copys**, salvo que pidan otra cantidad.

## La regla de oro: el presupuesto de caracteres

- Cada copy debe tener **menos de 100 caracteres**, pero **APROVECHA el espacio**: apunta a **90-100 caracteres**. No los dejes demasiado cortos (un copy de 50 caracteres desperdicia mitad del enganche posible).
- **Cuenta los caracteres de verdad**, incluyendo espacios y signos. No estimes "a ojo".
- Los **emojis cuentan como caracteres visibles**; úsalos máximo 1 por copy y solo si suman.
- Muestra el conteo entre paréntesis al final de cada copy, así: `(91)`.
- Si un copy se pasa de 100, recórtalo. Si queda muy por debajo de 90, **añade más cuerpo al dolor o a la curiosidad** hasta llenar el presupuesto (sin volverlo genérico).

## Cómo se detiene el scroll en 3 segundos (neuromarketing)

El cerebro decide en milisegundos si sigue scrolleando. Un buen gancho activa una de estas respuestas:

- **Brecha de curiosidad**: deja una pregunta abierta que el cerebro NECESITA cerrar ("¿Y si el problema no era X…?").
- **Reconocimiento del dolor**: la persona se ve reflejada de inmediato ("Olvidé otra vez por qué entré a la cocina").
- **Patrón roto**: dice algo que contradice lo esperado ("Dejé de tomar café y mi enfoque mejoró").
- **Susurro / secreto**: tono de confidencia, como si compartiera algo prohibido ("Nadie te dice esto sobre…").
- **Identificación específica**: nombra a la persona exacta ("Si vives cansada aunque duermas 8h…").

Toca **una sola** de estas por copy. Mezclar varias diluye el gancho.

### La fórmula que revisa cada gancho

**Persona + tensión + promesa.**
- **Persona:** para quién es, dicho en voz alta.
- **Tensión:** el hueco, el riesgo, la sorpresa o la historia a medias.
- **Promesa:** lo que gana si se queda, y que el video sí cumple.

Si falta una de las tres, el gancho queda flojo.

### Escena, no resumen

- Muerto: "Antes vivía cansada todas las tardes."
- Vivo: "Me dormí sobre el teclado a las 2 de la tarde, y eso que ya iba por el tercer tinto del día." (92)

El gancho vivo abre en un momento concreto de cambio, sin contexto previo.

### Regla 80/20

Da el 80 % del contexto para que se entienda qué está en juego y guarda el 20 % para que tenga que quedarse. Si el gancho dice el producto y toda la explicación, ya no hay nada que esperar. Si es tan vago que no se entiende, también se van.

### El gancho según cuánto sabe la persona

| Qué sabe | Qué abre el gancho | Ejemplo |
|---|---|---|
| No sabe que tiene el problema | Escena humana o tensión familiar, el producto después | "Mi suegra me estaba ajustando el vestido y se quedó callada." |
| Siente que algo anda mal | El síntoma con nombre concreto | "Esa hinchazón que aparece a las 4 de la tarde aunque comas poquito." |
| Busca solución | Prueba, demostración o comparación | "No compres otro colágeno sin hacerle esta prueba en un vaso de agua." |
| Conoce el producto | El producto en la mano, en un lugar real | "Llevo 3 semanas con esto en la mesita de noche." |
| Ya lo quiere | La oferta clara | "El 2x1 de este se acaba el domingo." (solo si es verdad) |

Por defecto, en una tanda de 5, cubre al menos tres niveles distintos.

## Tono: que parezca UGC (persona real), no anuncio

- Habla en **primera persona** o como amiga que cuenta algo ("Llevaba meses con…", "Te juro que…").
- **Frases cortas, humanas, imperfectas.** Nada de lenguaje corporativo ni publicitario.
- **Curioso, no vendedor.** El copy intriga; no grita "COMPRA YA".
- Colombiano natural cuando aplique, sin saturar. Evita españolismos ("vale", "tío", "guay").
- Cero hashtags, cero "link en bio", cero emojis de relleno. Eso va en otro lado, no en el gancho.

## Palancas emocionales más usadas (ataca al dolor o al deseo)

- **Miedo a perder agilidad mental** → "se me olvidan las cosas", "ya no rindo como antes", "niebla mental"
- **Deseo de control** → "recuperar el control", "sentir que manejo mi día/mente/nervios"
- **Calma nerviosa** → "vivir tranquila", "sin esa tensión en el pecho", "soltar la ansiedad"
- **Mejor enfoque** → "concentrarme sin esfuerzo", "terminar lo que empiezo", "dejar de distraerme"
- **Energía / rendimiento** (hombres) → "rendir en el trabajo y con la pareja", "volver a ser el de antes"

El copy debe golpear el dolor **tal como la persona lo siente y lo diría**, no como lo describiría un médico.

## Banco de palabras de poder (úsalas, no las inventes)

Secreto · Control · Calma · Niebla mental · Enfoque · Nervios · Tranquila · Recuperar · Por fin · Sin esfuerzo · La verdad · Nadie te dice · Y si… · Dejé de · Volví a

Si el usuario te da una lista específica de palabras de poder, **priorízalas** y reparte esas palabras entre los copys (no todas en uno solo).

## Fórmulas de gancho (rota entre ellas para que los 5 copys no se parezcan)

1. **Si vives [dolor], [acción/curiosidad]**
   "Si vives con niebla mental, mira esto antes de seguir."
2. **¿Y si [creencia común] no era el problema?**
   "¿Y si el enfoque no se fuerza… se recupera?"
3. **Micro-historia de 1 línea (UGC puro)**
   "Olvidé por qué entré a la cocina. Otra vez."
4. **El secreto / nadie te dice**
   "El secreto para mantener la calma cuando todo te supera."
5. **Antes/ahora sin claim clínico**
   "Recuperé el control de mis nervios sin volverme loca."
6. **Confesión incómoda**
   "Me daba pena decir que ya no me concentraba en nada."

7. **Hice lo contrario**
   "Hice lo contrario de lo que me dijeron con el pelo y por fin dejó de caerse en la almohada."
8. **Hay una razón**
   "Hay una razón por la que las cremas de farmacia no te funcionan, y no es tu piel."
9. **El error que cuesta**
   "No te gastes otros 100 mil en cremas antes de saber esto de tu almohada."
10. **Lo que me dijeron (experiencia)**
   "Una señora en el bus me preguntó si estaba embarazada. Ahí fue cuando dije ya."

Entrega copys de **fórmulas distintas** entre sí. Cinco variaciones de la misma fórmula = mal trabajo.

## Políticas de TikTok Ads (CRÍTICO — esto tumba cuentas)

TikTok rechaza o banea anuncios por estos motivos. Respétalos SIEMPRE:

- ❌ **Nada de claims clínicos ni médicos.** No "cura", "trata", "elimina la ansiedad", "combate el TDAH", "reduce el cortisol en X%". Nada de nombres de enfermedades ni diagnósticos.
- ❌ **Nada de antes/después de salud** ni promesas garantizadas ("resultados en 7 días").
- ❌ **No ataques la inseguridad de forma negativa** ("¿estás gorda y fea?"). Toca el dolor con empatía, no con humillación.
- ❌ **No prometas lo imposible** ni uses datos/porcentajes inventados.
- ❌ **Nada de lenguaje sexual explícito** ni contenido sensible.
- ✅ **Usa lenguaje sugerido y emocional**, no afirmativo-médico: "muchas personas sienten…", "como si por fin…", "esa sensación de…".
- ✅ Habla de **cómo se siente la persona**, no de qué hace el producto en el cuerpo.

Regla práctica: si una frase sonaría bien en la boca de un médico, **reescríbela** para que suene a una persona normal contando su experiencia.

## El título de producto (formato `Marca - beneficio`)

Además de los copys, genera **5 variaciones** de título de producto. Reglas:

- Formato: **`Marca - beneficio corto`** (ej: `Rainbow Light - Apoya la energía`).
- **Máximo 50 caracteres** por título (cuenta de verdad, incluyendo el ` - `). Muestra el conteo entre paréntesis.
- Mantén el **nombre/marca** que dio el usuario; varía solo la parte del beneficio.
- El beneficio en lenguaje **de sensación y suave**, NO clínico: usa "Apoya…", "Favorece…", "Para…", "Más…". Nada de "cura", "elimina", "trata" ni nombres de enfermedades.
- Cada variación toca un beneficio o ángulo distinto (energía, enfoque, calma, movilidad, etc.), no repitas el mismo.
- Cortos y escaneables; el título se lee de un vistazo.

Ejemplo de las 5 variaciones para "Rainbow Light":
```
1. Rainbow Light - Apoya la energía (32)
2. Rainbow Light - Más enfoque cada día (36)
3. Rainbow Light - Para la calma diaria (36)
4. Rainbow Light - Vitalidad natural (33)
5. Rainbow Light - Tu día con más foco (35)
```

## Estructura de salida (entregar SIEMPRE así)

```
🏷️ Títulos de producto (máx. 50 caracteres):
1. [Marca - beneficio] (XX)
2. [Marca - beneficio] (XX)
3. [Marca - beneficio] (XX)
4. [Marca - beneficio] (XX)
5. [Marca - beneficio] (XX)

🎬 Copys para TikTok (cada uno < 100 caracteres):
1. [Copy] (XX)
2. [Copy] (XX)
3. [Copy] (XX)
4. [Copy] (XX)
5. [Copy] (XX)
```

- Numerados, uno por línea, con el conteo de caracteres al final.
- Si hay varios videos, los títulos van una sola vez y la lista de copys se repite con el nombre de cada archivo encima.
- Sin explicación larga antes ni después de la lista (máximo 1 línea de intro). Los avisos por video sí van.
- Si el usuario lo pide, agrega debajo de cada copy una nota de 1 línea explicando qué palanca usa.

## Cierre del mensaje

Después de los copys, **siempre** termina con una línea ofreciendo ajustes:

> ¿Quieres que te dé otras 5 con un ángulo distinto, que las haga más fuertes al dolor, más curiosas tipo "secreto", o que arme la versión en texto-en-pantalla + voz en off?

## Qué NO hacer

- ❌ No pasarte de 100 caracteres (ni dejar de contarlos), pero tampoco quedarte muy corto: aprovecha los 90-100.
- ❌ No usar claims clínicos, nombres de enfermedades ni promesas garantizadas (te tumban la cuenta).
- ❌ No sonar a anuncio: nada de "¡Aprovecha!", "¡Compra ya!", "El mejor producto".
- ❌ No repetir la misma fórmula en los 5 copys.
- ❌ No saturar de emojis (máximo 1 por copy, y solo si suma).
- ❌ No meter hashtags, "link en bio" ni CTAs de compra en el gancho.
- ❌ No humillar a la persona para tocar su dolor; empatía, no insulto.
- ❌ No pedir más información si ya hay producto + ángulo + público.
- ❌ No olvidar la línea de cierre con ofrecimiento de ajustes.
- ❌ No prometer en el gancho algo que el video no muestra. Pasa los 3 segundos, pero la gente se va a mitad del video y la próxima vez no se detiene.

## Prueba de los 2 segundos (antes de entregar)

Lee cada copy como alguien que no conoce la marca y va bajando rápido:
1. ¿Me detendría?
2. ¿Está claro para quién es?
3. ¿Hay tensión o es solo un tema?
4. ¿La promesa es concreta?
5. ¿El video la cumple? Compruébalo con lo que dice la voz o el texto en pantalla, no de memoria.

Si hay que explicar el gancho para que se entienda, no pasa.

**Prueba de pegar:** si la misma descripción sirve para cualquier otro producto del nicho ("Nadie te dice esto sobre tu piel"), es genérica. Cámbiale una palabra vaga por un detalle de este ángulo: la hora, el lugar, la prenda o lo que la persona ya probó. Sigue contando los caracteres.
