---
name: desarrollo-producto-dropshipping
description: "Skill para desarrollar un producto de dropshipping en Colombia desde cero, partiendo solo de una imagen y una descripción breve. Investiga competencia (Biblioteca de Anuncios de Meta, Google Trends, reviews, otras tiendas drop), construye una oferta ganadora con la fórmula de Hormozi, genera 3 avatares en profundidad usando LF8 + 3 niveles de dolor + niveles de consciencia, y entrega un brief final accionable. USAR siempre que el usuario suba la imagen/foto/ficha de un producto y mencione 'dropshipping', 'producto ganador', 'oferta', 'avatar', 'brief de producto', 'voy a vender', 'analiza este producto', o cualquier intención de validar y armar una campaña de dropshipping en Colombia. También si el usuario solo manda una imagen de producto sin contexto: asumir que es un análisis de dropshipping y disparar esta skill."
---

# Desarrollo de Producto para Dropshipping Colombia

## Para qué sirve esta skill

El usuario hace dropshipping en Colombia con productos de **$89.900–$129.900 COP**, vendidos por **pago contra entrega** (flete ~$20k COP, devoluciones cuestan lo mismo). No vende productos: vende **soluciones a un dolor profundo**, atacando inseguridades, miedos y metas del avatar. Toda la pauta corre en TikTok Ads, así que el copy debe pasar las restricciones de la plataforma.

Esta skill toma una imagen + descripción de producto y devuelve un **brief completo y accionable** con:
1. Investigación de mercado y competencia (Biblioteca de Anuncios de Meta, Google Trends, reviews, otras tiendas drop)
2. Oferta ganadora aplicando la fórmula de Alex Hormozi
3. Tres avatares en profundidad con LF8, 3 niveles de dolor, villano, cielo soñado y nivel de consciencia
4. Ángulo de venta recomendado
5. Brief consolidado

## Cuándo NO usar esta skill

- Cuando el usuario solo pide consejos genéricos de marketing sin un producto concreto.
- Cuando el producto es claramente para otro mercado (ej. ya tiene moneda en USD, target gringo).
- Cuando el usuario pide solo redactar un anuncio o una landing sin contexto previo.

---

## Principios rectores (no negociables)

Estos principios atraviesan TODAS las fases. Si Claude se desvía, el output se vuelve genérico.

1. **Vendemos solución, no producto.** Nunca describir el producto. Siempre describir el problema que elimina o la inseguridad que cura.
2. **Bajamos al dolor de nivel 3.** El dolor superficial ("quiero bajar de peso") no vende. El dolor profundo ("voy a llegar a la reunión de exalumnas siendo la más gorda otra vez") sí.
3. **El avatar es colombiano y específico.** Estrato, ciudad, edad exacta, frase textual que diría. Nada de "mujeres 25–55 que quieren sentirse mejor".
4. **Compra impulsiva.** El cliente compra desde la emoción, no desde el análisis. Toda decisión de copy/oferta debe acelerar el impulso (urgencia real, prueba social local, garantía clara, contra entrega).
5. **TikTok-safe siempre.** Antes de entregar copy o promesas, pasarlo por el filtro de `references/restricciones_tiktok.md`. Si no pasa, reescribir.
6. **Drop ≠ marca.** Al investigar competencia, ignorar marcas grandes y enfocarse en otras tiendas dropshipping (señales: dominio Shopify genérico, anuncios Meta de pocas semanas, contra entrega visible, copy emocional).

---

## Workflow: las 4 fases

Sigue las fases en orden. No saltes a la Fase 2 sin completar la 1, ni a la 3 sin completar la 2. Cada fase alimenta a la siguiente.

### Fase 1 — Investigación de producto y mercado

**Objetivo:** Validar que el producto tiene demanda en Colombia, mapear la competencia drop, y diagnosticar el nivel de sofisticación del mercado (Schwartz nivel 1–5).

**Input esperado:**
- Imagen del producto.
- Descripción breve (puede ser una línea, "suplemento para caída del cabello", o un párrafo).

**Pasos a ejecutar:**

1. **Identificar el producto a partir de la imagen y descripción.** Si la imagen no es clara o falta contexto crítico (ej. el material, la categoría real), pregunta UNA sola cosa antes de seguir. No interrogar al usuario.

2. **Búsqueda en Biblioteca de Anuncios de Meta.** Usar `web_search` y `web_fetch` con la URL `https://www.facebook.com/ads/library/?country=CO&q=<producto>`. Buscar:
   - Cuántas tiendas drop están corriendo anuncios del mismo producto (o variantes).
   - Hace cuánto corren los anuncios (señal de rentabilidad: si llevan +30 días, el producto convierte).
   - Links a sus tiendas (para inspeccionar páginas).
   - Tipo de copy y ángulo que están usando (para encontrar el hueco).
   - Si hay 0 anuncios → producto sin validar; advertir al usuario.
   - Si hay 5+ tiendas con anuncios viejos → producto saturado; advertir y ofrecer alternativa de ángulo.

   - **Además, mira fuera de la competencia directa.** Carga `references/nodos_y_desglose.md` y recorre al menos un nicho vecino, donde el comprador piensa igual, con 3 términos y 5 marcas. Guarda solo los anuncios que cumplen dos señales de ganador a la vez. Desarma los 2 mejores con la ficha de 1 página: quién, creencia, dolor, quién trae el producto, por qué esto sí y por qué hoy. Un ángulo que gana en 3 nichos vecinos y nadie usa en el tuyo es el hueco más fuerte que puedes reportar.

3. **Google Trends.** Buscar el término en Colombia, últimos 12 meses. Reportar:
   - Tendencia (subiendo, plana, bajando).
   - Picos estacionales (ej. diciembre para regalos, enero para fitness).
   - Términos relacionados de búsqueda.
   - URL: `https://trends.google.com/trends/explore?geo=CO&q=<producto>`

4. **Reviews del producto.** Si es un producto que ya existe en AliExpress/CJ/Mercado Libre, revisar reseñas para extraer:
   - Quejas reales (estas se vuelven objeciones a manejar).
   - Elogios reales (estos se vuelven beneficios para el copy).
   - Casos de uso no obvios (estos pueden ser ángulos nuevos).

5. **Diagnóstico del nivel de sofisticación de Schwartz.** Cargar `references/angulos_venta.md` si no está ya en contexto. Determinar si el mercado en Colombia está en nivel 1, 2, 3, 4 o 5. Esto define qué tipo de ángulo va a funcionar.

6. **Extracción de paleta de colores.** Cargar `references/paleta_colores.md`. A partir de la imagen del producto, extraer los 3–5 colores dominantes del empaque/etiqueta (ignorar fondos de foto genéricos), traducirlos a hex codes precisos y asignarles rol (primario, secundario, acento, neutro). Esta paleta se consolida en el brief de Fase 4.

**Output de Fase 1 (interno, no se le muestra completo al usuario todavía):**
- Producto identificado: <nombre>
- Demanda en Colombia: <alta / media / baja / nula>
- Tendencia Google Trends: <subiendo / plana / bajando>
- Competencia drop activa: <N tiendas, links, tiempo corriendo>
- Ángulos ya ocupados por la competencia: <lista>
- Hueco de mercado disponible: <descripción>
- Nivel de Schwartz del mercado: <1–5>
- Quejas comunes en reviews: <lista>
- Elogios comunes en reviews: <lista>
- Veredicto de viabilidad: <verde / amarillo / rojo, con razón>
- Paleta extraída: <primario, secundario, acento, neutros con hex codes>

Si el veredicto es **rojo** (mercado saturado sin hueco, o sin demanda, o con problemas legales/TikTok), parar aquí, explicar al usuario y preguntar si quiere seguir o cambiar de producto. No avanzar a Fase 2 sin que el usuario confirme.

---

### Fase 2 — Oferta ganadora (fórmula Hormozi)

**Objetivo:** Construir una oferta irresistible aplicando `Valor = (Resultado Soñado × Probabilidad de Éxito) / (Tiempo × Esfuerzo)`.

**Pasos:**

1. Si no está en contexto, cargar `references/formula_hormozi.md` para la guía completa de aplicación.
2. Identificar para cada componente:
   - **Resultado soñado:** El cielo que el avatar imagina. No el funcional ("piel limpia") sino el emocional ("volver a sentirse atractiva en la foto de fin de año").
   - **Probabilidad de éxito:** Qué pruebas / mecanismo / garantía hace creíble que sí va a funcionar (especialmente para clientes ya quemados por productos anteriores).
   - **Tiempo:** En cuánto ve resultados. Acortar el tiempo percibido sin mentir.
   - **Esfuerzo:** Qué tan poco tiene que hacer. Quitar fricción.
3. Construir la oferta como una promesa central + bonus + garantía + urgencia + razón para actuar hoy.
4. Pasar la oferta por el filtro de `references/restricciones_tiktok.md`. Reescribir lo que no pase.
5. Verificar que la oferta sea consistente con el rango de precio ($89.900–$129.900 COP, contra entrega).

**Estructura del output de la oferta:**
- **Promesa central** (1 frase, lo que el cliente recibe)
- **Mecanismo único** (por qué esto sí funciona donde lo demás falló — esto diferencia y sube la probabilidad de éxito percibida)
- **Bonos** (2–3 elementos que aumentan valor sin subir costo)
- **Garantía** (clara, específica, sin letra chica — devolución 30 días)
- **Urgencia / razón para hoy** (real, no inventada — "lote limitado", "precio de lanzamiento")
- **Precio y forma de pago** (siempre incluir contra entrega + Nequi/Daviplata + tarjeta)
- **Versión TikTok-safe del copy** del anuncio principal (≤ 30 segundos hablados)

---

### Fase 3 — Tres avatares

**Objetivo:** Construir 3 avatares colombianos profundos, distintos entre sí, para cubrir el mercado desde tres ángulos.

**Pasos:**

1. Cargar `references/construccion_avatares.md` y `references/niveles_consciencia.md` si no están en contexto.
2. Decidir la **diferenciación** entre los 3 avatares. Tres caminos posibles (elige el más relevante para el producto):
   - **Por estrato/región:** estrato 3 Bogotá vs. estrato 4 Medellín vs. estrato 3 Costa.
   - **Por etapa de vida:** mamá joven con hijos pequeños vs. mujer 40+ con hijos adolescentes vs. adulto mayor cuidando padres.
   - **Por instinto LF8 dominante:** uno movido por aprobación social vs. uno por protección de seres queridos vs. uno por libertad del miedo.
   - **Por deseo central y capa (David Shamon):** se elige el deseo central del producto, que es uno de seis: salud, pareja o sexo, estatus, pertenencia, control o comodidad. Cada avatar lo cruza con una capa distinta:
     - Conducta o solución fallida: "Ya hice dieta de la sopa y nada".
     - Experiencia que lo disparó: "Me preguntaron si estaba embarazada".
     - Emoción: "Me da pena quitarme la camiseta en el paseo de olla".
     - Demografía: "Tengo 38 años y tres hijos".

     Es la forma más directa de que salgan tres avatares distintos y no tres versiones del mismo. Además deja listo el test: se mantiene el ángulo y el formato ganadores y el sub-avatar es la única variable.
3. Para cada avatar, llenar **todos los bloques** de la plantilla:
   - **Identidad base:** nombre, edad exacta, ciudad, estrato, estado civil, hijos, ocupación, ingreso mensual aprox.
   - **Instinto LF8 dominante + secundario** con justificación.
   - **Infierno actual:** un día típico hora a hora con detalles sensoriales.
   - **3 niveles de dolor:** frase textual en cada nivel.
   - **Cielo soñado:** texturas específicas (qué publica, qué le dicen, cómo se siente).
   - **Villano:** a qué le echa la culpa el avatar.
   - **Fracasos pasados:** qué intentó antes y por qué falló.
   - **Lo que NO la mueve / Lo que SÍ la mueve.**
   - **Nivel de consciencia esperado** (1–5) y qué tipo de hook funciona para ese nivel.
   - **Orden de prueba:** cuál de los 3 avatares se pauta primero, empezando por el más consciente (ver "Por dónde empezar a pautar" en `references/niveles_consciencia.md`).
   - **Ángulo recomendado** para este avatar específico.
4. Verificar que los 3 avatares sean genuinamente distintos (no variaciones cosméticas del mismo).

---

### Fase 4 — Brief final consolidado

**Objetivo:** Entregar UN documento que el usuario pueda usar para arrancar a producir creatividades, hablar con el copywriter, o brifear al editor.

**Pasos:**
1. Cargar `assets/template_brief.md` para la estructura.
2. Llenar el template con todo lo generado en las Fases 1, 2 y 3.
3. Incluir la **sección de Paleta de Colores** generada al final de la Fase 1, con su tabla de aplicaciones para landing, TikTok y packaging. Ver formato exacto en `references/paleta_colores.md`.
4. Agregar al final una sección de **"Próximos pasos accionables"** con 5–7 acciones concretas que el usuario puede ejecutar en las próximas 48 horas.
4. Crear el archivo como `.md` o `.docx` (el usuario decide; por defecto `.md` y ofrecer convertir).
5. Guardar en `/mnt/user-data/outputs/` y presentarlo con `present_files`.

---

## Cómo entregar al usuario

- **No vomites todo el output de las 4 fases en un solo mensaje.** Cada fase es una checkpoint. Al final de la Fase 1, presenta el diagnóstico y pregunta si seguir. Al final de la Fase 2, presenta la oferta y pregunta si la oferta refleja lo que quería. Al final de la Fase 3, los 3 avatares. Al final de la Fase 4, el brief final.
- **Mantén un tono cercano, colombiano y directo.** Nada de "es importante destacar que…". Más cerca de "ojo con esto:".
- **Sé honesto si el producto no sirve.** Si el veredicto de Fase 1 es rojo, dilo claro. El valor de la skill está en filtrar perdedores antes de quemar plata en pauta.
- **Cita siempre las fuentes.** Cada dato de Meta, Trends o reviews debe tener su link.

---

## Archivos de referencia (cargar bajo demanda)

Estos archivos NO se cargan automáticamente al disparar la skill. Se cargan cuando la fase los necesita.

| Archivo | Cargar cuando… |
|---|---|
| `references/investigacion_mercado.md` | Inicia Fase 1 (cómo usar Meta Ads Library, Google Trends, reviews) |
| `references/nodos_y_desglose.md` | Fase 1, paso 2 (buscar ganadores en nichos vecinos y desarmarlos) |
| `references/formula_hormozi.md` | Inicia Fase 2 (aplicación de la fórmula al contexto colombiano) |
| `references/construccion_avatares.md` | Inicia Fase 3 (LF8, 3 niveles de dolor, plantilla completa) |
| `references/angulos_venta.md` | Final de Fase 1 (diagnóstico Schwartz) y Fase 2 (elegir ángulo) |
| `references/niveles_consciencia.md` | Fase 3 (asignar nivel de consciencia a cada avatar) |
| `references/restricciones_tiktok.md` | Cualquier momento que se redacte copy o promesas |
| `references/contexto_colombia.md` | Cualquier fase que requiera datos de estratos, regiones, métodos de pago, cultura |
| `references/ejemplo_trabajado.md` | Primera vez que se ejecuta la skill en una conversación, o si hay duda sobre la profundidad esperada |
| `references/paleta_colores.md` | Final de Fase 1 (extracción de colores del producto) y Fase 4 (incluir en el brief) |
| `assets/template_brief.md` | Fase 4 (estructura del brief final) |

---

## Reglas duras

- **No inventes datos de competencia.** Si no encontraste anuncios en Meta, dilo. No fabriques ejemplos.
- **No uses ejemplos de productos gringos** (Hims, Athletic Greens, etc.) en el output al usuario. El usuario vende en Colombia, los ejemplos deben ser locales o neutrales.
- **No le pongas a Claude diseñar la landing page o los creativos visuales.** Esta skill genera estrategia, no diseño. Si el usuario pide creatividades visuales, sugerirle que use otra skill o herramienta.
- **No prometas resultados clínicos o médicos.** Para suplementos, productos de salud o estética, usar lenguaje de "apariencia", "comodidad", "bienestar" — nunca "cura", "trata", "elimina enfermedad".
- **Confidencialidad del producto.** No compares al usuario con otros clientes ni reveles información de otras conversaciones.
