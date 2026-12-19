# La Locura

Página web estática con un solo video y un formulario de comentario privado.
No usa base de datos, servidor propio ni YouTube.

## Archivos

```
LA-LOCURA/
├── index.html   la página
├── video.mp4    el video (versión comprimida)
└── fondo.jpg    foto de la estructura y los árboles
```

Abre `index.html` en el navegador (doble clic) para verla.
Si falta `video.mp4`, la página muestra un aviso.

## Cómo se comporta

- **Celular o tablet en vertical:** no se ve el video. Se ve `fondo.jpg` a pantalla
  completa, encuadrada en la estructura y los árboles, con un cartel de
  "Gira la pantalla para ver el video". Si el celular tiene el bloqueo de rotación
  activado, la página no puede girarlo: para eso el cartel lo explica y tiene un
  botón "Verlo en vertical" que muestra y reproduce el video igual.
- **Celular o tablet en horizontal:** el video ocupa toda la pantalla. Si lo giran a
  vertical mientras suena, se pausa; al volver a horizontal sigue solo. En Android,
  al poner pantalla completa queda fija en horizontal.
- **Computadora:** el video centrado, sin cartel.
- **Al terminar el video:** sale de pantalla completa y aparece un cartel final sobre
  `fondo.jpg`: arriba "MT ¿Renovamos el recuerdo?" y "Voy del 23 al 27", y abajo un recuadro
  para contestar con un comentario privado. Antes de eso el cartel no se ve. El recuadro
  tiene un enlace "Ver el video de nuevo".
- Antes de darle play se ve `fondo.jpg` como portada, porque el video empieza en negro.

## Preparar el video

Usa MP4 con video H.264 y audio AAC: es el formato que reproducen todos los navegadores.

`video.mp4` se generó a partir del original (`La Locura - Lyric Video.mp4`, 151 MB)
con este comando, que lo deja en 64 MB sin diferencia visible y hace que empiece a
reproducirse antes de terminar de descargarse:

```sh
ffmpeg -i "La Locura - Lyric Video.mp4" -c:v libx264 -crf 23 -preset slow -pix_fmt yuv420p -c:a aac -b:a 160k -movflags +faststart video.mp4
```

Un `-crf` más alto (por ejemplo 28) da un archivo más liviano con algo menos de calidad.

## Opciones

En la etiqueta `<video>` de `index.html` puedes agregar:

- `autoplay muted loop`: arranca solo, sin sonido y en bucle. Los navegadores solo
  permiten la reproducción automática si el video está silenciado.

## Comentarios privados

En el cartel final hay un formulario donde los visitantes contestan con un comentario (y su nombre,
si quieren). El comentario no se publica en la página: lo recibe el servicio
[Formspree](https://formspree.io), que te lo manda por correo y lo guarda en su panel.

El formulario está conectado a `https://formspree.io/f/mwlbnavz` (atributo `action`
del `<form>` en `index.html`). Para leer los comentarios:

- **Correo:** llegan con el asunto "Respuesta a ¿Renovamos el recuerdo? (La Locura)".
- **Panel:** entra a formspree.io, abre el formulario y mira la pestaña *Submissions*.

Si el envío falla, la página muestra "No se pudo enviar" y el motivo que da Formspree
queda en la consola del navegador.

El plan gratis tiene un límite de mensajes al mes (50 al momento de escribir esto).
El formulario incluye un campo oculto que frena a los bots de spam.

## Publicarla en Vercel

El video original no se sube: está excluido en `.gitignore` y `.vercelignore`,
porque pasa el límite de 100 MB. La página necesita `index.html`, `video.mp4` y `fondo.jpg`.

**Desde la terminal**, en esta carpeta:

```sh
npx vercel --prod
```

La primera vez te pide iniciar sesión y crear el proyecto. Acepta las opciones que
propone: no hace falta configurar nada. Al terminar te da el enlace de la página.

**Desde GitHub:** sube esta carpeta a un repositorio y en vercel.com elige
*Add New → Project*, importa el repositorio y dale *Deploy*.

Límites del plan gratis (Hobby):

- Desde la terminal se pueden subir como máximo 100 MB por publicación.
- 100 GB de transferencia al mes. Cada reproducción completa gasta unos 64 MB,
  o sea, alrededor de 1.500 reproducciones completas al mes. Quien entra y no le da
  play casi no gasta, porque el video se descarga al reproducirlo.
