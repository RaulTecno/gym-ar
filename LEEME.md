# GYM AR – Plantilla inicial WebAR

Esta plantilla reconoce imágenes impresas con MindAR y muestra un vídeo superpuesto sobre cada cartel.

## Estructura

- `index.html`: página WebAR.
- `targets.mind`: archivo que genera el compilador de MindAR (todavía no incluido).
- `videos/ejercicio-01.mp4`, etc.: vídeos de los alumnos.
- `carteles/`: guarda aquí las imágenes originales de los carteles.

## Antes de publicar

1. Diseña los carteles como imágenes con muchos detalles visuales y buen contraste.
2. Guarda cada cartel como JPG o PNG dentro de `carteles/`.
3. Abre el compilador oficial: https://hiukim.github.io/mind-ar-js-doc/tools/compile/
4. Sube las imágenes en el orden que quieres que tengan.
5. Descarga `targets.mind` y colócalo junto a `index.html`.
6. Copia los vídeos MP4 a la carpeta `videos/`.
7. Edita `index.html`:
   - Añade un elemento `<video>` en `a-assets` por cada ejercicio.
   - Asigna ids únicos: `video0`, `video1`, `video2`, etc.
   - Cambia la ruta `src` por el nombre real del archivo.
   - Añade una entrada en `EXERCISES` por cada cartel.
   - `targetIndex` empieza en 0 y sigue exactamente el orden de las imágenes subidas al compilador.
8. Sube todo a un repositorio público de GitHub y activa GitHub Pages.

La plantilla incluye 25 huecos preparados. Si vais a trabajar con 15 ejercicios, conservad los 15 primeros bloques de vídeo y las 15 primeras entradas de `EXERCISES`, y eliminad los restantes. Si utilizáis 25, completad los 25.

## Recomendaciones de vídeo

- MP4, códec H.264 y audio AAC.
- Horizontal 16:9.
- 720p suele ser suficiente.
- Duración orientativa: 45–90 segundos.
- Intenta comprimirlos para que ocupen 2–5 MB cada uno.
- Prueba los vídeos en varios móviles y con la conexión disponible en el gimnasio.

## Publicación en GitHub Pages

1. Crea una cuenta en https://github.com/
2. Crea un repositorio público llamado `gym-ar`.
3. Sube `index.html`, `targets.mind`, la carpeta `videos/` y, si quieres, `carteles/`.
4. En Settings > Pages, selecciona Deploy from a branch.
5. Selecciona la rama `main` y la carpeta `/ (root)`.
6. Guarda y espera a que GitHub publique la web.
7. La dirección será parecida a `https://TU-USUARIO.github.io/gym-ar/`.

La cámara necesita HTTPS; GitHub Pages lo proporciona.

## QR de entrada

Cuando la web esté publicada, crea un QR que apunte a la URL de GitHub Pages. El QR no cambia mientras mantengas esa dirección.

## Pruebas y solución de problemas

- Si no pide permiso de cámara, comprueba que la URL empieza por `https://`.
- Si no reconoce un cartel, mejora la imagen: más detalles, contraste y luz uniforme; evita reflejos.
- Si aparece el vídeo equivocado, revisa el orden de las imágenes en el compilador y los `targetIndex`.
- Si el vídeo no suena, toca el botón «Activar sonido». Los navegadores suelen bloquear el sonido automático.
- Si el vídeo no carga, revisa el nombre y la ruta del archivo, el tamaño y el formato MP4.
- No uses un mismo cartel como target para varios ejercicios.

## Importante

Esta es una plantilla inicial que debe probarse con los carteles y móviles reales del centro. MindAR detecta el cartel y fija el plano de vídeo sobre él; no garantiza reconocimiento perfecto con cualquier diseño, iluminación, distancia o cámara.

Los vídeos y carteles que se publiquen deben contar con los permisos de imagen y publicación correspondientes. No incluyas datos personales innecesarios.
