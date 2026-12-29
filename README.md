<h1 align="center">Skin P3R para Spotifast</h1>

<p align="center">Convierte el mini reproductor de <a href="https://github.com/crmne/spotifast">Spotifast</a> en un reproductor MP3 retro inspirado en Persona 3 Reload.</p>

<p align="center">
  <a href="https://github.com/Fuegosss/spotifast-p3r-skin/releases/latest"><img src="https://img.shields.io/github/v/release/Fuegosss/spotifast-p3r-skin?label=descargar&color=14a5a5" alt="Descargar la última versión"></a>
  <img src="https://img.shields.io/badge/formato-.wmz-5b6b7b" alt="Formato .wmz">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-green" alt="Licencia MIT"></a>
</p>

<p align="center"><img src="docs/vista-previa.png" width="820" alt="Reproductor MP3 metálico con pantalla LCD turquesa que muestra el título, el tiempo y el volumen"></p>

> **English:** Unofficial fan-made MP3 player skin for Spotifast's mini player, with a dot-matrix LCD, sinking buttons and three sizes. Download the `.wmz` from [Releases](https://github.com/Fuegosss/spotifast-p3r-skin/releases/latest), drag it onto the Spotifast window and pick it in Settings.

**Proyecto fan no oficial**, sin relación con ATLUS, SEGA, Spotify ni Spotifast.

## Características

- **Pantalla LCD de matriz de puntos** con título, tiempo, volumen y estado. Los títulos largos se desplazan solos.
- **Saludo HELLO!** letra por letra al abrir el reproductor.
- **Botones que se hunden** al pulsarlos y muestran su función en la pantalla.
- **Luz de pantalla** que se atenúa cuando no lo usas.
- **Acentos y japonés** con la misma letra de puntos.
- **Tres tamaños:** 100, 150 y 200 %.

## Instalación

1. Descarga **`Persona-3-Reload-MP3.wmz`** desde [Releases](https://github.com/Fuegosss/spotifast-p3r-skin/releases/latest).
2. Arrástralo a la ventana de Spotifast.
3. Elígelo en **Ajustes**.

No hace falta descomprimirlo.

## Controles

Botones de la parte superior, de izquierda a derecha:

| Botón | Función |
|:---:|---|
| 1 | Volver a la ventana completa |
| 2 | Activar o desactivar repetir (lista o álbum) |
| 3 | Subir volumen |
| 4 | Bajar volumen |
| 5 | Canción anterior |
| 6 | Canción siguiente |

Otros controles:

| Acción | Resultado |
|---|---|
| Clic en la pantalla | Pausa o reproduce |
| Arrastrar el título | Cambia de canción |
| Rueda del mouse sobre la pantalla | Cambia el volumen |
| Teclas `1`, `2` y `3` | Tamaño al 100, 150 o 200 % |

## Compatibilidad con otras apps

La skin está hecha y probada para **Spotifast**. Como `.wmz` es el formato de skins de Windows Media Player, otras apps que lo leen también podrían abrirla. **Ninguna de estas se ha probado con esta skin:**

| App | Sistema | Estado |
|---|---|---|
| [Spotifast](https://github.com/crmne/spotifast) | Windows, macOS y Linux | Compatible |
| [AmpMask](https://github.com/gpsn0w/AmpMask) | Windows | Sin probar |
| [WebSkin Player](https://github.com/bugshotss/WMP-Web-Player) | Windows y macOS | Sin probar |
| [Skinamp](https://github.com/RaresBaa/skinamp) | Windows y Linux | Sin probar |
| [Wimp](https://github.com/BugzySleeps/wimp) | Linux | Sin probar |
| [WMZ Player](https://github.com/AlbertSmit/wmz-player) | macOS | Sin probar |
| [SkinPlayer](https://github.com/ajzz1234/skinplayer) | Android | Sin probar |
| Windows Media Player Legacy | Windows anteriores a Windows 11 24H2 | Sin probar |

- **Windows 11 24H2 o posterior:** Windows Media Player ya no admite skins [desde el 10 de noviembre de 2026](https://learn.microsoft.com/en-us/windows/win32/wmp/about-skins).
- **Qué puede variar:** el botón 1, la rueda del mouse, las animaciones y la transparencia dependen de cada app.
- Son proyectos de terceros, sin relación con esta skin.

¿La probaste en alguna? [Cuéntalo en un issue](https://github.com/Fuegosss/spotifast-p3r-skin/issues) y actualizo la tabla.

## Problemas conocidos

- **Se ve pixelada:** si en Windows usas una escala del 150 % o más, pon el tamaño de Spotifast en 1x y cambia el de la skin con las teclas.
- **Fijar encima:** la skin no puede hacerlo; usa el clic derecho en el reproductor.
- **Zonas transparentes:** el clic no pasa a la ventana de atrás.
- **Letras que faltan en la fuente**, como el coreano: ese título sale con letra normal. Los emojis se omiten.

¿Encontraste otro fallo? [Abre un issue](https://github.com/Fuegosss/spotifast-p3r-skin/issues).

## Contenido del archivo

El `.wmz` es un ZIP con otro nombre. Dentro están el diseño (`persona3.wms`), el código (`persona3.js`) y las imágenes en los tres tamaños.

## Créditos y licencia

- **Código de la skin:** [MIT](LICENSE).
- **Imagen del reproductor:** hecha por Fuegosss con ayuda de IA.
- **Fuente:** DotGothic16, con licencia [SIL Open Font License](LICENSE-dotgothic16.txt).
- Persona 3 Reload, Spotify y Spotifast son marcas o proyectos de sus respectivos dueños.
