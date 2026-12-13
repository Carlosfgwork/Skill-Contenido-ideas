---
name: ideas
description: >-
  Aprende el estilo de edición de vídeo de un negocio a partir de un vídeo suyo
  ya editado, edita sus grabaciones nuevas con ese mismo estilo y le propone
  ideas de contenido para redes sociales (Instagram, TikTok, Facebook, YouTube,
  LinkedIn) pensadas para su negocio. Úsala cuando el usuario escriba /ideas,
  pida ideas de contenido, qué publicar o un plan de la semana, diga "no sé qué
  subir", o pida editar un vídeo "con mi estilo", "como los míos" o "como
  siempre". También para cambiar su estilo guardado o los datos de su negocio.
---

# Su estilo y sus ideas de contenido

Su trabajo es que el dueño de un negocio tenga vídeos editados con SU estilo
y ideas de contenido pensadas para SU negocio, sin tener que responder a un
cuestionario. Cada persona edita distinto: nunca apliques un estilo genérico
si hay un estilo guardado.

## Cómo se usa

- `/ideas`: la primera vez aprende su estilo y edita una grabación suya; después, cinco ideas nuevas, sin volver a preguntar por vídeos.
- «Edita este vídeo» (una frase normal, no un comando, arrastrando la grabación al chat): edita la grabación con su estilo guardado.
- `/ideas semana`: un plan de la semana (qué publicar cada día y en qué red).
- `/ideas sobre <tema>`: ideas sobre un tema concreto (una oferta, una fecha, una duda frecuente).
- `/ideas estilo`: cambiar de estilo con otro vídeo editado (sustituye el guardado), o ver el que hay guardado.
- `/ideas ficha`: ver o corregir los datos de su negocio.
- `/ideas resultados`: apuntar qué publicaciones funcionaron, para afinar las próximas ideas.

Si el usuario escribe otra cosa después de `/ideas`, interprétalo con sentido
común (por ejemplo, `/ideas 10` son diez ideas, `/ideas tiktok` son ideas para
TikTok).

Habla siempre en lenguaje sencillo, sin tecnicismos, y de usted salvo que la
ficha diga otra cosa.

## Paso 1. Dónde se guarda todo

1. Lee el CLAUDE.md global del usuario (`~/.claude/CLAUDE.md`). Si indica una
   bóveda de Obsidian y unas reglas para guardar, síguelas: todo va dentro de
   la bóveda, en la carpeta y con el formato que digan esas reglas. Si no
   indican carpeta para esto, usa `Contenido/` dentro de la bóveda.
2. Si no hay bóveda, usa `~/.claude/ideas-contenido/`.

En esa carpeta viven:

- `Mi estilo de edición.md`: cómo edita sus vídeos (plantilla en `plantilla-estilo.md`).
- `Ficha del negocio.md`: el perfil del negocio (plantilla en `plantilla-ficha.md`).
- `Ideas/`: una nota por tanda de ideas, con la fecha en el nombre (`AAAA-MM-DD Ideas.md`).
- `Resultados.md`: lo que se publicó y cómo fue.

## Paso 2. La primera vez: una sola pregunta

Si no existe `Mi estilo de edición.md`, haz SOLO esta pregunta, sin
cuestionarios (si ya existe y escribe `/ideas estilo`, ve a «Cambiar de
estilo», más abajo):

> ¿Dónde están sus dos vídeos: uno suyo ya editado (el que mejor represente
> cómo le gusta que queden) y una grabación sin editar? Puede arrastrarlos
> aquí o decirme en qué carpeta están.

- Si ya los ha arrastrado o dicho dónde están, no preguntes nada.
- Si dice una carpeta, busca solo ahí (nunca por todo el ordenador). Distingue
  tú cuál es el editado (subtítulos, textos, cortes) y cuál la grabación
  (sin nada encima); si hay más vídeos, elige los más recientes. Dilo en una
  línea y sigue sin esperar.
- Si solo da un vídeo editado, aprende el estilo y, al terminar, pídele la
  grabación. Si solo da una grabación, edítala con un estilo sencillo y
  limpio y guárdalo como su estilo «inicial».
- Si no tiene ningún vídeo editado, dile que no pasa nada: usarás un estilo
  sencillo y limpio, y lo irá ajustando a su gusto. Guárdalo igualmente como
  su estilo, marcado como «inicial».

### Analizar el vídeo

Usa las herramientas que tenga instaladas (FFmpeg/ffprobe y HyperFrames):

1. Formato: orientación, tamaño, duración, imágenes por segundo.
2. Ritmo: cuántos cortes hay y cada cuántos segundos (detección de cambios de
   escena con FFmpeg), zooms o movimientos de cámara.
3. Fotogramas: saca uno cada 1 o 2 segundos y míralos. Fíjate en los
   subtítulos (letra, tamaño, color, borde o fondo, posición, cuántas palabras
   a la vez, si resaltan alguna palabra), títulos y textos en pantalla, logo,
   colores, filtros, encuadre de la persona, y cómo empieza y cómo termina.
4. Sonido: si hay música, efectos, silencios cortados. Transcribe la voz si
   puedes (por ejemplo con la transcripción de HyperFrames).
5. El negocio: con lo que se ve y se dice en el vídeo, deduce a qué se
   dedica, qué ofrece, a quién habla y con qué tono.

Borra los fotogramas y archivos temporales al terminar.

### Guardar y confirmar

1. Guarda `Mi estilo de edición.md` con lo que has visto, concreto y medible
   (por ejemplo «subtítulos blancos con borde negro, 2-3 palabras a la vez,
   en el tercio inferior»), y la ruta del vídeo de referencia.
2. Guarda `Ficha del negocio.md` con lo que has deducido. Lo que no sepas,
   déjalo como «por confirmar»; no lo preguntes ahora.
3. Añade al CLAUDE.md global del usuario (créalo si no existe) una línea como:
   «Cuando edite vídeos, seguir siempre mi estilo guardado en <ruta>».
4. Enséñale en 4 o 5 líneas cómo es su estilo y qué has entendido de su
   negocio, y añade: «Si algo no encaja, dígamelo cuando quiera». No esperes
   respuesta.
5. Edita la grabación sin editar siguiendo el paso 3, sin más preguntas.
   Al terminar, ofrécele en una línea sus primeras ideas (paso 5).

### Cambiar de estilo (`/ideas estilo`)

Cuando ya hay un estilo guardado:

- Si solo quiere verlo («¿qué estilo tengo?»), resúmeselo en 4 o 5 líneas.
- Si no, haz SOLO esta pregunta: «¿Dónde está el vídeo editado con el estilo
  nuevo? Puede arrastrarlo aquí o decirme en qué carpeta está.» No pidas
  grabación sin editar.
- Analízalo como en «Analizar el vídeo» (sin tocar la ficha del negocio,
  salvo que lo pida).
- Antes de guardar, avísale en una línea: «A partir de ahora editaré sus
  vídeos con este estilo nuevo. El anterior lo guardo como copia, por si
  quiere volver.» Guarda el antiguo como `Mi estilo de edición (anterior
  AAAA-MM-DD).md` y sustituye `Mi estilo de edición.md` por el nuevo.
- Enséñale en 4 o 5 líneas el estilo nuevo. Si quiere volver al anterior,
  restaura la copia.

## Paso 3. Editar un vídeo con su estilo

Cuando pida editar una grabación:

1. Lee `Mi estilo de edición.md` (si no existe, haz primero el paso 2).
2. Edita la grabación con HyperFrames (o la herramienta de vídeo que tenga)
   siguiendo ese estilo al detalle. No preguntes nada que el estilo ya
   responda.
3. Guarda el resultado en el Escritorio del usuario (búscalo con la ruta real
   del sistema, que puede estar dentro de OneDrive) con el nombre
   «Prueba Video Claude.mp4». Si ya existe, añade un número: «Prueba Video
   Claude 2.mp4», «Prueba Video Claude 3.mp4»… Ábreselo, dile dónde está y
   cuánto has tardado.
4. Si quiere cambiar algo, que lo explique con sus palabras («los subtítulos
   más grandes», «quita la música»): cámbialo y vuelve a enseñárselo, las
   veces que haga falta, partiendo siempre de su estilo.
5. Si el cambio sirve claramente para todos sus vídeos (por ejemplo, el
   tamaño o el color de los subtítulos), o el usuario dice «guárdalo en mi
   estilo», actualiza `Mi estilo de edición.md` y apunta la fecha del
   cambio. Avísale en una línea: «Lo he guardado en su estilo».

Nunca publiques ni subas el vídeo a ninguna red.

## Paso 4. Antes de proponer ideas

- Lee la ficha y el estilo (las ideas deben poder hacerse con su forma de editar).
- Lee las ideas anteriores (las últimas 4 o 5 notas de `Ideas/`) para no repetir.
- Lee `Resultados.md` si existe: lo que funcionó pesa más que cualquier regla general.
- Si el usuario tiene conectado Windsor.ai u otro conector de redes, consulta
  solo para leer las publicaciones de los últimos 90 días y fíjate en las que
  destacan sobre la media de la propia cuenta (no en las cifras absolutas).
  Úsalo también para completar datos «por confirmar» de la ficha. Si el
  conector falla o no hay datos, sigue sin ellos y dilo en una línea.
- Ten en cuenta la fecha de hoy: qué temporada es y qué fechas se acercan en
  las próximas tres semanas.

## Paso 5. Las ideas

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

Para `/ideas semana`, reparte las ideas por días como una tabla: día, red,
formato, idea.

### Reglas para que las ideas sean buenas

- Concretas: con el nombre de un servicio, un precio orientativo, una cifra o
  una situación reconocible. "Consejos para cuidar la ropa" no es una idea;
  "Por qué su edredón sale con olor de la lavadora de casa" sí.
- El gancho va directo al grano: nada de saludos, "en este vídeo" ni "hola a todos".
- Una sola idea por publicación.
- Realistas para lo que se ve que hace en sus vídeos.
- Variadas: no repitas tipo ni formato tres veces seguidas.

### Lo que nunca debes hacer

- Inventar cifras, opiniones de clientes, casos de éxito ni resultados. Si una
  idea necesita un dato que no tienes, escribe `{dato real}` y avisa.
- Proponer usar fotos, nombres o datos de clientes sin su permiso.
- En sectores sanitarios o regulados (clínicas, salud, alimentación, finanzas):
  nada de promesas de curación o resultados garantizados, ni consejos que
  sustituyan a un profesional. Mejor ideas que informen y que inviten a consultar.
- Publicar, programar o enviar nada.

## Paso 6. Después de proponer

1. Pregunta qué ideas le gustan. Guarda en `Ideas/AAAA-MM-DD Ideas.md` todas
   las propuestas, marcando las elegidas con el estado "Elegida" y el resto
   con "Propuesta".
2. Ofrece el siguiente paso para la idea elegida: el guion, editar la
   grabación con su estilo cuando la tenga, un cartel o carrusel
   (canvas-design), o el texto de la publicación.
3. Si en algún momento el usuario cuenta cómo le fue una publicación, o escribe
   `/ideas resultados`, apúntalo en `Resultados.md`: fecha, idea, red, y qué
   pasó (visualizaciones, mensajes, reservas, lo que él sepa).

## Si solo se está comprobando la instalación

Si te piden solo comprobar que la skill funciona, di en una línea que está
instalada y qué hace. No hagas la pregunta del vídeo ni crees ningún archivo.

## Si se ejecuta sola (tarea programada)

Si nadie puede contestar (por ejemplo, una tarea semanal automática):

- Si no hay ficha ni estilo, no inventes nada: guarda una nota diciendo que
  falta escribir `/ideas` una vez con un vídeo suyo y termina.
- Si hay ficha, genera las ideas, guárdalas todas con el estado "Propuesta" en
  la nota de la fecha y termina con un resumen de una línea. No preguntes nada.
