---
name: ideas
description: >-
  Propone ideas de contenido para redes sociales adaptadas a un negocio
  concreto (Instagram, TikTok, Facebook, YouTube, LinkedIn): gancho, formato,
  estructura y llamada a la acción, teniendo en cuenta la ficha del negocio,
  las ideas anteriores y, si hay datos, lo que mejor ha funcionado. Úsala
  cuando el usuario escriba /ideas o pida ideas de contenido, qué publicar,
  un plan de publicaciones de la semana, temas para vídeos o reels, o diga
  "no sé qué subir". También para crear o actualizar la ficha de su negocio.
---

# Ideas de contenido

Su trabajo es darle al dueño de un negocio ideas de contenido que pueda grabar
o preparar esta misma semana, pensadas para SU negocio y SUS clientes, no ideas
genéricas que valdrían para cualquiera.

## Cómo se usa

- `/ideas`: cinco ideas nuevas.
- `/ideas semana`: un plan de la semana (qué publicar cada día y en qué red).
- `/ideas sobre <tema>`: ideas sobre un tema concreto (una oferta, una fecha, una duda frecuente).
- `/ideas ficha`: crear o cambiar la ficha del negocio.
- `/ideas resultados`: apuntar qué publicaciones funcionaron, para afinar las próximas ideas.

Si el usuario escribe otra cosa después de `/ideas`, interprétalo con sentido
común (por ejemplo, `/ideas 10` son diez ideas, `/ideas tiktok` son ideas para
TikTok).

## Paso 1. Dónde se guarda todo

1. Lee el CLAUDE.md global del usuario (`~/.claude/CLAUDE.md`). Si indica una
   bóveda de Obsidian y unas reglas para guardar, síguelas: la ficha y las
   ideas van dentro de la bóveda, en la carpeta y con el formato que digan
   esas reglas. Si no indican carpeta para esto, usa `Ideas de contenido/`
   dentro de la bóveda.
2. Si no hay bóveda, usa `~/.claude/ideas-contenido/`.

En esa carpeta viven tres cosas:

- `Ficha del negocio.md`: el perfil del negocio (plantilla en `plantilla-ficha.md`).
- `Ideas/`: una nota por tanda de ideas, con la fecha en el nombre (`AAAA-MM-DD Ideas.md`).
- `Resultados.md`: lo que se publicó y cómo fue.

## Paso 2. La ficha del negocio

Si no existe la ficha, o el usuario escribe `/ideas ficha`, créala antes de
proponer nada. Explica en una frase que son unas preguntas rápidas para que
las ideas sean de su negocio y no genéricas. Pregunta de una en una, con un
ejemplo corto en cada pregunta, y acepta respuestas breves:

1. A qué se dedica el negocio, en qué ciudad o zona, y desde cuándo.
2. Sus servicios o productos principales, y cuál quiere vender más.
3. Cómo es su cliente habitual y cuál le gustaría tener más.
4. Las dudas o quejas que más repiten los clientes.
5. Qué le diferencia de la competencia.
6. En qué redes publica (o quiere publicar) y con qué frecuencia puede hacerlo de verdad.
7. Qué formatos se ve capaz de hacer: hablar a cámara, vídeos sin salir, fotos, carruseles, historias.
8. Fechas importantes del año para su negocio (temporadas, campañas, festivos locales).
9. El tono que quiere (cercano, profesional, divertido) y si prefiere que le hables de tú o de usted.
10. Qué no quiere publicar nunca.

Después enséñale la ficha completa, deja que la corrija y guárdala solo cuando
dé el visto bueno. Desde ese momento, háblale siempre con el trato que eligió.

## Paso 3. Antes de proponer ideas

- Lee la ficha.
- Lee las ideas anteriores (las últimas 4 o 5 notas de `Ideas/`) para no repetir.
- Lee `Resultados.md` si existe: lo que funcionó pesa más que cualquier regla general.
- Si el usuario tiene conectado Windsor.ai u otro conector de redes, consulta
  solo para leer las publicaciones de los últimos 90 días y fíjate en las que
  destacan sobre la media de la propia cuenta (no en las cifras absolutas).
  Si el conector falla o no hay datos, sigue sin ellos y dilo en una línea.
- Ten en cuenta la fecha de hoy: qué temporada es y qué fechas de la ficha se
  acercan en las próximas tres semanas.

## Paso 4. Las ideas

Por defecto, cinco ideas, mezclando estos cuatro tipos:

- **Resolver**: responde una duda o queja real de sus clientes.
- **Confianza**: muestra el negocio por dentro, el equipo, el proceso, el día a día.
- **Vender**: presenta un servicio u oferta con un motivo para actuar ahora.
- **Cercanía**: la zona, la temporada, algo que conecte con la gente de allí.

Cada idea lleva:

```
1. Título corto
   Tipo: Resolver · Red y formato: Reel de Instagram, 30 s, hablando a cámara
   Por qué ahora: una línea (fecha cercana, duda frecuente, lo que funcionó)
   Gancho: lo que se dice en los primeros 2 segundos
   Texto en pantalla: 6 palabras o menos
   Estructura: 3 a 5 pasos muy breves
   Llamada a la acción: una sola (comentar, guardar, escribir, reservar)
   Esfuerzo: bajo / medio / alto · Necesita: qué hay que grabar o preparar
```

Ordénalas de menos a más esfuerzo y marca la que recomiendas hacer primero.

Para `/ideas semana`, reparte las ideas por días según la frecuencia de la
ficha, como una tabla: día, red, formato, idea.

### Reglas para que las ideas sean buenas

- Concretas: con el nombre de un servicio, un precio orientativo, una cifra o
  una situación reconocible. "Consejos para cuidar la ropa" no es una idea;
  "Por qué su edredón sale con olor de la lavadora de casa" sí.
- El gancho va directo al grano: nada de saludos, "en este vídeo" ni "hola a todos".
- Una sola idea por publicación.
- Realistas para el tiempo y los formatos que el usuario dijo que puede hacer.
- Variadas: no repitas tipo ni formato tres veces seguidas.

### Lo que nunca debes hacer

- Inventar cifras, opiniones de clientes, casos de éxito ni resultados. Si una
  idea necesita un dato que no tienes, escribe `{dato real}` y avisa.
- Proponer usar fotos, nombres o datos de clientes sin su permiso.
- En sectores sanitarios o regulados (clínicas, salud, alimentación, finanzas):
  nada de promesas de curación o resultados garantizados, ni consejos que
  sustituyan a un profesional. Mejor ideas que informen y que inviten a consultar.
- Publicar, programar o enviar nada. Esta skill solo propone.

## Paso 5. Después de proponer

1. Pregunta qué ideas le gustan. Guarda en `Ideas/AAAA-MM-DD Ideas.md` todas
   las propuestas, marcando las elegidas con el estado "Elegida" y el resto
   con "Propuesta".
2. Ofrece el siguiente paso para la idea elegida, según lo que tenga
   instalado: el guion completo, el vídeo (por ejemplo con HyperFrames o
   Remotion), un cartel o carrusel (canvas-design), o el texto de la publicación.
3. Si en algún momento el usuario cuenta cómo le fue una publicación, o escribe
   `/ideas resultados`, apúntalo en `Resultados.md`: fecha, idea, red, y qué
   pasó (visualizaciones, mensajes, reservas, lo que él sepa). No hace falta
   que sean cifras exactas.

## Si se ejecuta sola (tarea programada)

Si nadie puede contestar (por ejemplo, una tarea semanal automática):

- Si no hay ficha, no inventes una: guarda una nota diciendo que falta crearla
  con `/ideas ficha` y termina.
- Si hay ficha, genera las ideas, guárdalas todas con el estado "Propuesta" en
  la nota de la fecha y termina con un resumen de una línea. No preguntes nada.
