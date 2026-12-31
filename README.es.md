# Lambda23 Notia

*Notia, pronunciado NOH-tee-a, del griego nótia, el cálido viento del sur: presente, pero nunca en tu camino. Un homenaje al lenguaje visual de Notion; sin afiliación con Notion Labs, Inc.*

[English](README.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Español**

> **Una mitad de la pareja.** Este es el tema de Lambda23 Notia; el [plugin compañero](https://community.obsidian.md/plugins/lambda-notia) añade portadas, iconos de página, pastillas de propiedades y barras que se ocultan solas. Cada mitad funciona sola: instala ambas para el Notia completo.

![Notia: una tabla de Bases que se lee como una página de base de datos, con pastillas de status, priority y etiquetas](screenshots/main.png)

> La imagen de arriba es una tabla de Bases con Notia: el Bases nativo, con un aspecto que se lee como una página. Las funciones del tema solo están en la lista siguiente.

Quería que mi almacén se sintiera como una página, no como una cabina.
Notia es el tema que construí para eso: barra lateral gris neutra,
columna centrada de 708px, hovers tranquilos y bases de datos que se
leen como páginas. Es un homenaje al lenguaje visual de Notion y
no está afiliado a Notion Labs, Inc.

Mi regla: lo más nativo, elegante e invisible posible, y nunca en tu
camino. Notia es CSS puro. Sin recursos, sin fuentes que
descargar, sin plugin de ajustes. Lo instalas y ya es la experiencia
que uso cada día.

![Demo](screenshots/demo.gif)

## Destacados del plugin

Un tema solo puede pintar, así que estas dos viven en el plugin
compañero [Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia):
se instala aparte y el tema funciona bien sin él. Las pongo delante
porque es lo que más me preguntan.

### ✨ Que Jev elija tu emoji

![Elige por mí sugiriendo candidatos de emoji en el selector de iconos](screenshots/listing/listing-auto-emoji.png)

Elegir un icono es de esas pequeñas decisiones que siempre dejaba para
después, así que ahora elige Jev. Jev es el modelo de decisión rápida de System One, y el plugin viene ajustado para él por defecto. Abre el
icono de una página, toca **✨ Elige por mí** y lee la nota — cuánto,
lo decides tú — para ofrecerte una lista corta y ordenada de un conjunto
curado de unos 250 emojis. Tocas uno, pulsas Aplicar y listo. Si vuelven
más candidatos, **Otras opciones** los pagina sin una segunda petición.

- **Desactivada por defecto, con tu propio endpoint**: tú pones la dirección (System One, o cualquier endpoint de chat compatible con OpenAI; un servidor de modelo local también sirve), el nombre del modelo y tu clave API. Lo que cobre tu proveedor por llamada es cosa entre tú y él.
- **Dónde vive la clave**: en Obsidian 1.11.4 o posterior, en el llavero de Obsidian; en versiones anteriores, en el archivo de datos del plugin, y la página de ajustes te lo dice.
- **Formato de la dirección**: un endpoint remoto tiene que ser https; http solo funciona con un servidor local (localhost / 127.0.0.1). Para un endpoint compatible con OpenAI, dame una URL base que termine en `/v1` (yo añado `/chat/completions`) o la dirección completa `…/chat/completions`; si solo pones el host, añado `/v1/chat/completions`, así que un proveedor cuya ruta no siga ninguna de estas dos formas no funcionará.
- **Confirmación antes de enviar**: no se envía nada hasta que tocas el botón, y el primer toque muestra el alcance y la dirección de destino antes de que salga nada; si cambias el alcance o la URL, vuelve a preguntar.
- **Tres alcances**: título y propiedades; eso más el esquema y los primeros 800 caracteres (por defecto); o hasta 8.000 caracteres del cuerpo. Las propiedades que parecen sensibles (claves, tokens, contraseñas) siempre quedan fuera.
- **Útil aunque nunca la actives**: el selector sigue siendo el conjunto completo de emojis del sistema, con categorías, búsqueda (nombres en inglés, más palabras clave en chino para el conjunto común) y botón de aleatorio.

### 🎨 Genera la portada que quieras

![El generador de portadas personalizadas con vista previa, estilos y paletas](screenshots/listing/listing-custom-cover.png)

No quería una carpeta de imágenes de portada que sincronizar y que se
quedara vieja, así que las portadas se pueden generar. En la pestaña
**Personalizar** del selector de portada tienes vista previa en vivo y
controles completos: 12 estilos (colinas, olas, contorno, arco, cielo
nocturno, puntos, cresta, manchas, degradado, rejilla, bauhaus, flujo),
12 paletas o tus tres colores, una semilla con botón de aleatorio,
deslizadores de densidad / ondulación / escala / desplazamiento, ratio y
radio de esquinas, grano, viñeta y sol-o-luna, y un título y subtítulo
opcionales con su fuente, posición, color, tamaño, espaciado, placa de
fondo y sombra.

Lo que se guarda es una sola línea de frontmatter —
`cover: "notia-cover:style=hills;palette=warm;seed=…"` — y el plugin la
vuelve a renderizar en local como SVG cada vez que se abre la página.
Sin archivo de imagen, sin red, funciona sin conexión; la misma semilla
hace siempre la misma portada y se sincroniza como cualquier línea de
texto. Una cosa antes: solo este plugin sabe dibujar esa línea,
así que sin el plugin la portada simplemente no se muestra; tu nota no
se toca en ningún caso.

## Qué incluye

- Editor y lectura coherentes: tipografía, listas, tareas, citas,
  avisos, código, tablas, propiedades, incrustaciones, Canvas.
- Propiedades distinguibles: tags con `#`, alias con borde discontinuo,
  listas con color, enlaces como enlaces.
- Bases como base de datos: filas de 42px, kanban,
  galería — sobre el Bases nativo.
- Claro y oscuro con la misma estructura; escritorio y móvil con el
  mismo cuidado.
- Tu Markdown sigue siendo Markdown plano. Sin encierro.

## Plugin compañero

Portadas e iconos, pastillas semánticas, asas de bloque, menú slash y
marco que se oculta hasta que lo buscas:
[Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) ([GitHub](https://github.com/lambda23kimi/lambda23-notia)).
Tema y plugin se instalan por separado y funcionan solos; juntos, cero
dependencias de terceros.

```yaml
---
cover: gradient-dawn
icon: 🚀
status: In progress
priority: High
---
```

Los tokens de degradado (`gradient-dawn`, etc.) son texto plano en el frontmatter; desinstalar no deja daño. Rendimiento (5.002 notas, mediana de dos rondas con orden alterno): tema+plugin abre un documento de 4.200 líneas en 69 ms, solo tema 49 ms, predeterminado 64 ms; escribir y desplazar sin diferencia medible.

## Instalación

Ajustes → Apariencia → Temas → Gestionar → busca **Lambda23 Notia**. Requiere Obsidian 1.9+.

Preguntas e ideas en GitHub Discussions. GPL-3.0.
