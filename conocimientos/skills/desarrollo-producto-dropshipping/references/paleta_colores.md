# Paleta de Colores del Producto

Esta guía explica cómo extraer una paleta de colores accionable a partir de la imagen del producto. Se ejecuta al **final de la Fase 1** (después de identificar el producto) y se entrega como sección del brief en la Fase 4.

La paleta no es decoración: es la base visual de la landing, los creativos de TikTok, el packaging si aplica, y los retargets. Una paleta coherente con la presentación del producto sube la confianza y baja la fricción de compra.

---

## Filosofía

La paleta tiene **dos fuentes**:

1. **Extracción directa del producto** (lo que ya tiene el empaque/etiqueta). Esto da continuidad visual entre el anuncio y lo que recibe el cliente.
2. **Refuerzo psicológico** según el avatar y el dolor que ataca. Esto da la capa emocional.

Si solo extraes del producto, la paleta se ve "literal" pero plana. Si solo decides desde la psicología, pierde coherencia con lo que el cliente recibe. Combinar las dos.

---

## Cómo extraer los colores del producto

Claude puede ver la imagen del producto directamente. Pasos:

1. **Identificar los 3–5 colores dominantes** del empaque, etiqueta y producto físico. Ignorar el fondo de la foto del producto si es genérico (blanco estudio, etc.) — solo cuenta lo que viene en el producto mismo.
2. **Traducir cada color a un código hex** (#RRGGBB). Si la imagen muestra un beige cremoso, no decir "beige" — decir `#E8DCC4` o el código que mejor lo represente.
3. **Asignar rol a cada color:**
   - **Primario:** el color con el que el cliente identifica el producto. Suele ser el más prominente del empaque.
   - **Secundario:** el color de apoyo, complementa al primario.
   - **Acento:** el color que llama la atención (botones de compra, badges de oferta).
   - **Neutro:** blanco, negro, gris, beige — usado en fondos y textos.

### Si la imagen es ambigua o tiene poca calidad

Si no puedes leer bien los colores (foto borrosa, mala iluminación, producto con muchos colores), usar la categoría del producto como guía:

| Categoría | Paleta dominante típica |
|---|---|
| Suplementos / salud | Verdes, dorados, blanco crema |
| Belleza / cuidado piel | Rosados, beiges, dorados |
| Fitness / energía | Naranjas, rojos, negros |
| Hogar / lifestyle | Tierras, madera, beiges |
| Tecnología | Azules, grises, negros |
| Productos para bebé | Pasteles, blancos, dorados suaves |
| Productos para hombre | Negros, azul oscuro, plata |

Estas son guías de partida — la imagen real siempre manda.

---

## Refuerzo psicológico según el avatar

Cada color tiene asociaciones emocionales que pueden reforzar (o sabotear) el ángulo de venta:

| Color | Asocia con | Funciona bien para… | Cuidado con… |
|---|---|---|---|
| **Verde** | Naturaleza, salud, calma, dinero | Suplementos naturales, productos detox, finanzas | Puede sentirse genérico en salud (todos lo usan) |
| **Azul** | Confianza, profesionalismo, calma | Tecnología, salud profesional, finanzas | Puede sentirse frío para productos emocionales |
| **Rojo** | Urgencia, pasión, alerta | CTAs, ofertas, productos energizantes | Demasiado puede activar rechazo |
| **Naranja** | Energía, entusiasmo, accesible | Fitness, productos para jóvenes, alimentos | Puede percibirse como "barato" en exceso |
| **Amarillo** | Optimismo, atención, advertencia | Productos para niños, promociones | Difícil de leer; cansa |
| **Rosado** | Femineidad, cuidado, romance | Belleza, productos para mujer, bebés | Puede excluir audiencia masculina |
| **Morado** | Lujo, espiritualidad, exclusividad | Productos premium para mujer, esotérico | Poco comercial fuera de nichos |
| **Negro** | Lujo, sofisticación, autoridad | Productos premium, masculinos, tecnología | Pesado para productos emocionales o familiares |
| **Blanco** | Limpieza, simplicidad, médico | Fondos, salud, productos minimalistas | Aburrido si es el único color |
| **Dorado** | Lujo accesible, premium, cálido | Belleza, edad madura, regalos | Puede sentirse anticuado |
| **Beige / crema** | Calma, naturalidad, hogar | Lifestyle, productos para mujer adulta | Bajo contraste; difícil para CTAs |

### Combinando producto + psicología

Pregunta interna al construir la paleta:

1. ¿Los colores extraídos del producto ya conectan con el LF8 dominante del avatar? Si sí → usar la paleta tal cual.
2. ¿Hay un desajuste? (ej. producto con colores fríos pero avatar movido por aprobación social cálida) → mantener primario y secundario del producto, pero usar acentos cálidos en CTAs y banners de oferta.
3. ¿El acento que llama a comprar tiene suficiente contraste? Si el botón "Pídelo ya" se confunde con el fondo, no se hace clic.

---

## Estructura de la paleta para el brief

```
PALETA DE COLORES

Primario:    #XXXXXX  Nombre evocativo (ej. "Verde oliva orgánico")
             Uso: titulares, branding, header de landing
             Justificación: extraído del [empaque/etiqueta], refuerza
                            la asociación con [naturalidad/salud/etc.]

Secundario:  #XXXXXX  Nombre
             Uso: subtítulos, fondos secundarios, divisores
             Justificación: [...]

Acento:      #XXXXXX  Nombre
             Uso: botón "Pídelo ya", badges de descuento, urgencia
             Justificación: [...]
             Contraste con primario: [alto/medio/bajo]

Neutro 1:    #XXXXXX  Nombre (ej. "Crema cálido")
             Uso: fondos amplios, textos largos
             Justificación: [...]

Neutro 2:    #XXXXXX  Nombre (ej. "Carbón")
             Uso: textos en cuerpo, sombras, líneas
             Justificación: [...]
```

### Aplicaciones específicas

```
APLICACIÓN

Landing page:
- Header / hero:         primario + neutro 1
- Botón "Pídelo ya":     acento (con texto en blanco o neutro 2)
- Sección de testimonios: neutro 1 con secundario en bordes
- Footer:                neutro 2

Anuncios TikTok:
- Lower thirds (textos):  primario sobre fondo blanco/crema
- Badge de oferta:        acento
- CTA final:              acento

Packaging adicional (si aplica):
- Caja exterior:          primario + secundario
- Sticker de garantía:    acento
```

---

## Reglas duras

1. **Mínimo 3 colores, máximo 5.** Más de 5 confunde y se ve amateur.
2. **El acento debe contrastar con el primario y el neutro de fondo.** Si no, los CTAs no funcionan.
3. **El primario y secundario deben armonizar** (no chocar). Si la paleta del empaque tiene colores que chocan, escoger los 2 más fuertes y usar el resto solo como detalles.
4. **Hex codes precisos, no nombres genéricos.** "Verde oscuro" no sirve para un diseñador. `#1F4F2E` sí.
5. **Si el producto tiene marca registrada visible**, mantener su paleta intacta — no inventarse colores nuevos para no diluir la identidad.
6. **Probar accesibilidad básica del CTA.** El texto del botón principal debe tener contraste suficiente (ratio >=4.5:1). En duda: texto blanco sobre acentos oscuros, o texto oscuro sobre acentos claros.

---

## Ejemplo de paleta completa

**Producto:** Suplemento capilar en frasco con etiqueta beige cremoso, tipografía dorada y cápsulas verdes.

```
PALETA DE COLORES

Primario:    #C8A664  Dorado champaña
             Uso: branding, titulares, logo, header
             Justificación: extraído de la tipografía de la etiqueta;
                            asocia con cuidado premium y feminidad madura
                            — coherente con avatar de mujer 32–45 años.

Secundario:  #E8DCC4  Crema cálido
             Uso: fondos amplios, secciones de contenido
             Justificación: extraído del fondo de la etiqueta; transmite
                            calma y naturalidad sin ser frío.

Acento:      #B33A3A  Rojo terracota
             Uso: botón "Pídelo ya", badge "Oferta hoy", urgencia
             Justificación: contraste alto con primario y crema;
                            activa urgencia sin ser estridente.
                            Contraste con texto blanco: 5.4:1 ✓

Neutro 1:    #FAF7F0  Blanco hueso
             Uso: fondos de landing, fichas de testimonios

Neutro 2:    #2B2620  Marrón muy oscuro
             Uso: textos largos, footer, sombras

APLICACIÓN

Landing page:
- Hero:           dorado champaña sobre crema cálido
- CTA principal:  rojo terracota con texto blanco hueso
- Testimonios:    fichas blanco hueso con borde dorado champaña
- Footer:         marrón muy oscuro

Anuncios TikTok:
- Textos en pantalla: marrón oscuro sobre crema (legibilidad alta)
- Badges de oferta:   rojo terracota
- Logo:               dorado champaña
```
