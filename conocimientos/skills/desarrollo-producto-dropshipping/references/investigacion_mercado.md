# Investigación de Mercado para Dropshipping Colombia

Esta guía detalla **cómo** ejecutar la Fase 1 de la skill: validar producto, mapear competencia y diagnosticar el nivel del mercado.

---

## 1. Biblioteca de Anuncios de Meta

La Biblioteca de Anuncios de Meta (Meta Ads Library) es la fuente #1 para validar un producto de dropshipping. Si nadie está corriendo anuncios del producto en Colombia, probablemente no convierte. Si muchos llevan corriendo varios meses, sí convierte y hay que encontrar un hueco.

### URL base

```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&q=<TÉRMINO>
```

Reemplazar `<TÉRMINO>` por el nombre del producto en español. Probar 2–3 variaciones del término (ej. "masajeador cervical", "masajeador cuello", "alivio dolor cuello").

### Qué buscar

Para cada anuncio activo:

1. **Nombre de la página anunciante.** ¿Es marca formal (con presencia en e-commerce, RUT, redes con años) o tienda drop (Shopify genérico, sin historial)? Solo nos interesan las drop.
2. **Fecha de inicio del anuncio.** Se ve en "Empezó a publicarse el…". Si lleva +30 días, el producto está convirtiendo. Si lleva semanas y son varias tiendas iguales, es un producto en fase caliente.
3. **Variaciones del anuncio.** Una tienda con 5+ creatividades activas está testeando seriamente, lo que es señal de presupuesto y rentabilidad.
4. **Link a la tienda.** Click en el anuncio o copia el dominio. Visitar para ver:
   - Precio en COP.
   - Ofertas (2x1, 3x2, descuentos).
   - Forma de pago (¿contra entrega? ¿pasarela?).
   - Copy de la landing.
   - Testimonios usados.
5. **Ángulo de venta.** Resumir en una frase el "gancho" del anuncio. Después al final, agrupar todos los ángulos para encontrar el hueco.

### Cómo identificar drop vs marca

| Señal | Drop | Marca |
|---|---|---|
| Dominio | Shopify, .co genérico, nombre raro | Dominio establecido, marca conocida |
| Antigüedad de la página de FB | < 1 año | > 2 años |
| Número de seguidores | < 5k o muchos comprados | Coherente con su industria |
| Variedad de productos | 1 producto o pocos relacionados | Catálogo amplio |
| Presencia en e-commerce externos | Solo su tienda | Mercado Libre, Falabella, etc. |

### Output esperado

Una tabla mental como esta:

```
TIENDA              | DESDE   | ÁNGULO                          | OFERTA       | LINK
TiendaDrop1.com     | hace 3m | "termina con tu dolor cervical" | $129k 2x1    | <link>
SaludCuelloX.com    | hace 6w | "el secreto de los fisios"      | $99k + envío | <link>
AlivioYa.com        | hace 2s | "regalo perfecto navidad"       | $119k        | <link>
```

Y un resumen:
- **N de tiendas drop activas:** X
- **Ángulos ya saturados:** lista
- **Ángulo libre / hueco:** descripción

---

## 2. Google Trends

URL: `https://trends.google.com/trends/explore?geo=CO&q=<TÉRMINO>`

### Qué leer

1. **Tendencia 12 meses.** ¿Subiendo, plana o bajando? Productos en subida son más rentables; en bajada hay que tener cuidado.
2. **Estacionalidad.** ¿Hay picos en diciembre (regalos), enero (fitness), mayo (día de la madre)? Saberlo permite timing y angulos estacionales.
3. **Subregiones.** ¿En qué departamentos hay más búsqueda? Bogotá, Antioquia, Valle suelen liderar; pero a veces hay sorpresas (Santander, Costa) que abren un mercado regional menos competido.
4. **Búsquedas relacionadas.** Estas son oro para entender qué más quiere saber el cliente y para identificar dolores que no estaban claros.

### Reglas de interpretación

- Si Trends está en **0 o muy bajo**, NO significa que no haya demanda — significa que la gente no busca con ese término. Quizá usa otro nombre. Probar sinónimos antes de descartar.
- Si Trends muestra un **pico reciente** (últimas 4 semanas), probablemente otro creador o noticia movió el tema. Investigar qué pasó.
- Si Trends está **plano y alto** desde hace años, es producto evergreen → más fácil de vender pero con más competencia.

---

## 3. Reviews

Si el producto está en AliExpress, Mercado Libre Colombia, Amazon, o Temu, leer entre 20–50 reviews. Foco en:

### Quejas (= objeciones a manejar en oferta y landing)
- "No me llegó / llegó tarde" → Activa la objeción del envío. Mitigar con tiempo de entrega claro y empresa transportadora reconocida.
- "No me funcionó" → Activa la objeción del fracaso. Mitigar con garantía de 30 días.
- "Es de mala calidad" → Si es real, evaluar cambiar de proveedor. Si es minoritario, mitigar con garantía y prueba social en video.
- "Es difícil de usar" → Convertir en bonus: "incluye guía de uso paso a paso por WhatsApp".

### Elogios (= beneficios reales para copy)
- Anotar las **frases textuales** que usa la gente al elogiar el producto. Estas frases se usan tal cual en copy ("se siente como un masaje profesional en la casa").

### Casos de uso no obvios
A veces los reviewers cuentan usos que el vendedor no había pensado (ej. un masajeador comprado para una madre con artritis, cuando la marca lo vendía para deportistas). Cada uso no obvio es un avatar adicional.

---

## 4. Diagnóstico del nivel de Schwartz

Después de revisar la competencia, determinar en qué nivel está el mercado en Colombia:

| Nivel | Señal | Estrategia |
|---|---|---|
| 1 — Virgen | Casi nadie pauta el producto | Promesa directa funciona; pero validar primero que no sea por falta de demanda |
| 2 — Competencia básica | 2–3 tiendas con copy "compra esto y resuelve eso" | Prometer más, más rápido o más barato |
| 3 — Saturación de promesas | 5+ tiendas con promesas fuertes; copy ya repetitivo | Necesitas mecanismo único: explicar POR QUÉ tu producto funciona diferente |
| 4 — Cinismo | Mecanismos están saturados; cliente desconfía | Pruebas duras: estudios, testimonios verificables locales, cifras |
| 5 — Saturación total | Ya nada funciona; cliente harto | Cambio de identidad; vender tribu y pertenencia |

La mayoría de productos drop en Colombia están en **nivel 3** o **nivel 4**. Por eso casi siempre necesitas mecanismo único + pruebas locales.

---

## 5. Veredicto de viabilidad

Sintetizar todo en una luz:

- **VERDE:** Demanda alta o creciente + competencia drop activa pero con hueco identificable + producto pasa filtros TikTok + margen viable a $89.900–$129.900 con flete y devoluciones. → Avanzar.
- **AMARILLO:** Demanda media + competencia activa pero saturada + se requiere ángulo muy específico para diferenciarse. → Avanzar con cautela, advertir al usuario.
- **ROJO:** Sin demanda detectable, O mercado totalmente saturado sin hueco, O producto no pasa restricciones de TikTok, O margen no cierra con el precio + flete + devoluciones. → Parar y proponer alternativas o cambio de producto.

No avanzar a Fase 2 si el veredicto es rojo sin que el usuario lo confirme.
