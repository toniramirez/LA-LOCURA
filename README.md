# La Locura

Página web estática con un solo video y un formulario de comentario privado.
No usa base de datos, servidor propio ni YouTube.

## Cómo usarla

1. Copia tu video a esta carpeta con el nombre `video.mp4`, junto a `index.html`.
2. Abre `index.html` en el navegador (doble clic) para verlo.

```
LA-LOCURA/
├── index.html
└── video.mp4
```

Si el archivo falta o tiene otro nombre, la página muestra un aviso.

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

- `poster="portada.jpg"`: imagen que se ve antes de darle play.
- `autoplay muted loop`: arranca solo, sin sonido y en bucle. Los navegadores solo
  permiten la reproducción automática si el video está silenciado.

## Comentarios privados

Debajo del video hay un formulario donde los visitantes dejan un comentario (y su nombre,
si quieren). El comentario no se publica en la página: lo recibe el servicio
[Formspree](https://formspree.io), que te lo manda por correo y lo guarda en su panel.

Para activarlo, una sola vez:

1. Crea una cuenta gratis en formspree.io con el correo donde quieres recibir los comentarios.
2. Crea un formulario nuevo. Te da una dirección como `https://formspree.io/f/abcd1234`.
3. En `index.html`, busca `TU_ID_DE_FORMSPREE` y cámbialo por tu código (en el ejemplo, `abcd1234`).

Mientras no lo cambies, el botón Enviar muestra "El formulario todavía no está configurado".

El plan gratis tiene un límite de mensajes al mes (50 al momento de escribir esto).
El formulario incluye un campo oculto que frena a los bots de spam.

## Publicarla en Vercel

El video original no se sube: está excluido en `.gitignore` y `.vercelignore`,
porque pasa el límite de 100 MB. La página solo necesita `index.html` y `video.mp4`.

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
