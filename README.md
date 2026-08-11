# Tu agente de WhatsApp con IA

Página de recursos para quienes comentan **PROMPT** en el reel.

Por **Juan Manuel Villavicencio** · [Hay Equipo IA](https://www.youtube.com/@JuanMVillavicencio-hayequipoia)

## Qué hay aquí

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página. Sin dependencias, sin compilación. |
| `MASTER-PROMPT.md` | El master prompt: 292 KB, ~37.800 palabras. |
| `Guia-Agente-WhatsApp-IA.pdf` | La guía de construcción y despliegue, 22 páginas. |
| `fonts/` | Unbounded y DM Sans recortadas a latín (37 KB las tres). |

## Cómo publicarla

Está pensada para **GitHub Pages**: `Settings › Pages › Source: Deploy from a
branch › main / (root)`. No necesita nada más — el `.nojekyll` evita que GitHub
intente procesarla.

Para verla en local basta con un servidor estático, porque el botón de copiar
lee `MASTER-PROMPT.md` con `fetch` y abriendo el archivo a pelo (`file://`) el
navegador lo bloquea:

```bash
python3 -m http.server 8000
```

## Decisiones que no son obvias

- **El prompt no está incrustado en el HTML.** Se pide con `fetch` al pulsar
  copiar, no al cargar la página: son 292 KB y la mayoría de quien entra viene a
  ver el vídeo primero.
- **El botón copia desde `===== INICIO DEL MASTER PROMPT =====`**, no el archivo
  entero. Las primeras líneas del `.md` son instrucciones para la persona, no
  parte del prompt, y colarlas confundiría a Claude Code.
- **Aeonik no está.** Los archivos disponibles son `AeonikTRIAL` y su licencia no
  cubre publicarla en una web. El sistema usa Unbounded para titulares y DM Sans
  para el texto, que sí son de código abierto.
- **Un solo tema, oscuro.** El sistema de la marca es oscuro; no es un olvido.
- **El vídeo va con `youtube-nocookie.com`**, que no deja rastreadores hasta que
  alguien le da al play.

## Editar los textos

Todo está en `index.html`, en texto plano. No hay plantillas ni build: se abre,
se cambia y se sube.
