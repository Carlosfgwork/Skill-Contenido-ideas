# Ideas de contenido para su negocio

Una skill para Claude Code que aprende cómo edita usted sus vídeos, edita sus
grabaciones nuevas con ese mismo estilo y le propone ideas de contenido para
redes sociales pensadas para su negocio.

La primera vez solo le pregunta una cosa: dónde está un vídeo suyo ya
editado. De ese vídeo saca su estilo de edición (cortes, subtítulos, textos,
música, colores) y qué hace su negocio, y lo guarda. A partir de ahí, cada
vídeo que le pida editar sale con su estilo, y si quiere cambiar algo basta
con decirlo con sus palabras hasta que quede a su gusto.

## Instalación

En Claude Code, pegue esto:

```
Instala la skill de https://github.com/Carlosfgwork/Skill-Contenido-ideas con el comando "npx skills add Carlosfgwork/Skill-Contenido-ideas" y confirma que /ideas funciona.
```

O ejecútelo usted en una terminal:

```bash
npx skills add Carlosfgwork/Skill-Contenido-ideas
```

## Uso

| Escriba | Qué hace |
| --- | --- |
| `/ideas` | La primera vez, aprende su estilo; después, cinco ideas nuevas |
| «Edita este vídeo» (frase, no comando) | Edita la grabación que arrastre al chat con su estilo guardado |
| `/ideas estilo` | Cambia su estilo por el de otro vídeo editado (guarda copia del anterior) |
| `/ideas semana` | Un plan de publicaciones para la semana |
| `/ideas sobre <tema>` | Ideas sobre una oferta, una fecha o una duda concreta |
| `/ideas ficha` | Ve o corrige los datos de su negocio |
| `/ideas resultados` | Apunta cómo le fue una publicación |

También puede pedirlo con sus palabras, por ejemplo «dame ideas para Instagram
esta semana».

## Dónde se guarda

Si tiene Obsidian configurado con Claude, todo se guarda en su bóveda,
siguiendo sus reglas. Si no, en la carpeta `~/.claude/ideas-contenido/` de
su ordenador. Nada se envía a ningún otro sitio.

## Lo que no hace

- No publica ni programa nada: solo propone. Usted decide qué se publica.
- No inventa cifras, opiniones de clientes ni resultados.
- Si tiene conectadas sus redes (por ejemplo con Windsor.ai), solo lee sus
  estadísticas; nunca cambia nada.

---

Hecha por Carlos, de [Hasekura](https://hasekura-automation.es).
