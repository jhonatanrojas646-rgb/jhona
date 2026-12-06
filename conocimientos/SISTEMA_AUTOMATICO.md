# Sistema automático de research y creativos — diseño

Objetivo: que el research (qué quiere oír tu comprador, qué hace la competencia, qué te funcionó) **corra solo cada semana**, con costo bajo, y alimente a la producción de creativos.
Basado en `PLAYBOOK.md`. Lo marcado "[ya probado]" lo ejecuté hoy; lo demás es diseño.

## Qué hace cada pieza (con tus conectores reales)

| Paso (fuente) | Quién lo ejecuta | Herramienta | Estado |
|---|---|---|---|
| 1. Anuncios de marcas vecinas con señal de dinero (Marco p3, Jasper) | Automático, semanal | Dropkiller: `search_ads` (ordenar por `winner` y por `duplicates`, solo ACTIVE, vistos en los últimos 7 días, un anuncio por anunciante), `analyze_ad`, `get_ad_hooks`, `get_ad_transcripts`, `semantic_search_ads` | [ya probado] con Shilajit/CO |
| 2. Lo que dicen tus clientes (Marco p1, p4) | Automático, semanal/mensual | iComfly (LUVIEN): `listar_resenas`, `ver_comentarios_sin_responder`, `buscar_en_chats`, `intents_chatbot`, `listar_novedades` | Disponible, **no probado** |
| 3. Qué te funciona a ti (Marco p5) | Automático, cada 2 semanas | iComfly: `rendimiento_por_anuncio`, `rentabilidad_producto`, `productos_top_periodo`, `tasa_entrega`; Meta Ads (cuando conectes la cuenta): gasto, CPA por anuncio | **Falta conectar tu cuenta de Meta Ads** y confirmar que iComfly tiene el dato por anuncio |
| 4. Productos nuevos candidatos | Automático, semanal | Dropkiller `find_winning_products`, Dropi | Disponible |
| 5. Encuesta a clientes (Marco p2) | Semi: la envías tú por WhatsApp | iComfly: `crear_campana_whatsapp_masiva` | Requiere tu aprobación del texto y del envío |
| 6. Tarjeta de persona + ángulo único (Idan) | Yo, con tu revisión | Archivos en `investigacion/<producto>/` | Hoy hay que hacerlo para Shilajit y Nurea |
| 7. Guion (esqueleto de Idan/Bogdan) | Yo, con tu aprobación | `src/videos/<producto>/GUION.md` (formato que ya usas) | Ya tienes la plantilla en Nurea |
| 8. Producción | Tu pipeline + Magnific | Remotion/Blender (shorts animados), Magnific para estáticos e imágenes | Falta decidir qué se produce con qué |

## Qué sale cada semana (un solo archivo)
`conocimientos/investigacion/<producto>_<país>_<fecha>.md` con:
1. Top 10 señales de anuncios nuevos o que subieron (con duración, copias, iteraciones).
2. Ángulos/ganchos que se repiten y los que **nadie** usa.
3. Objeciones nuevas en comentarios/reseñas/chats (con la frase textual del cliente).
4. Tres ideas de anuncio ya redactadas según el esqueleto elegido, **con las afirmaciones revisadas contra las reglas de §9 del playbook**.
5. Cambios frente a la semana anterior.

## Reglas de decisión (para que "sepa qué funciona y qué no")
- **Anuncio de competencia vale la pena estudiarlo** si cumple a la vez: activo y visto en los últimos 7 días; ≥ 30 días corriendo; `winnerScore` alto o ≥ 2 copias/iteraciones; y su anunciante tiene varios anuncios (no es uno suelto a $1/día). Coincide con el orden de Marco (impresiones → reuso → iteraciones → tiempo al final).
- **Es marca vecina** (Jasper) si comparte cliente, precio y sofisticación contigo, y **no** es tu competidor directo.
- **Tu anuncio es ganador** (Marco): gastó ≥ tu ticket promedio o ≥ 2× tu CPA **y** su CPA < el promedio de la cuenta. Hasta tener esos datos, el sistema no declara ganadores propios.
- **Un guion = un ángulo = un avatar** (Idan). Si el research mezcla varios, el sistema los separa en archivos distintos.
- **Nada se publica sin tu aprobación.** El sistema solo propone.

## Costo
- Dropkiller: cada llamada cuenta 1 de 10.000 al mes (tu plan). Una corrida semanal por producto y país son unas 20-40 llamadas → unas 100-170 al mes por producto, o sea ~1-2% de la cuota. Barato.
- Mi uso (Claude) en cada corrida y la generación de imágenes/video con Magnific **sí consumen tu plan de Claude / créditos de Magnific**; no puedo cuantificarlo con exactitud sin medir una corrida real. Propongo medir la primera y ajustar.
- Los shorts animados con tu pipeline (Remotion/Blender) no tienen costo de API; el costo es tiempo de cómputo.

## Fases propuestas
**Fase 0 (hoy, hecha):** playbook, transcripción, prueba de research de Shilajit/CO.
**Fase 1 (esta semana):**
 1. Tarjeta de persona de Shilajit con datos de **LUVIEN** (reseñas, chats, comentarios), no con el documento de research actual.
 2. Elegir **un** ángulo/avatar y escribir el primer guion (esqueleto goal gradient o drama corto).
 3. Reescribir las afirmaciones de Shilajit según las reglas de cumplimiento.
**Fase 2:** conectar la cuenta de Meta Ads; calcular ganadores/perdedores reales; programar la corrida semanal (tarea programada) para Shilajit y Nurea.
**Fase 3:** producción en serie: 3 versiones por idea, estáticos con Magnific, historias con tu pipeline; ciclo de 2 semanas.

## Lo que necesito de ti para pasar a la Fase 1 y 2
1. **Qué productos y países vigilar cada semana** (propuesta: Shilajit CO y Nurea CO; México como referencia de Shilajit).
2. **Conectar tu cuenta de Meta Ads** (herramienta `meta`), o darme el acceso a los datos de rendimiento por anuncio de otra forma.
3. Confirmar que quieres la **tarea semanal automática** (usa tu cuota de Dropkiller y tu plan de Claude).
4. El tema de **creativos** que dijiste que falta: qué quieres producir (¿solo shorts animados como Nurea? ¿también estáticos y UGC?).
