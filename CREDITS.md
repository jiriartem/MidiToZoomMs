# Créditos y licencias

## Proyecto

MidiWebLab está mantenido por **Jiriarte (Stidiek)**. Las páginas, presets, textos y funciones propias de Casio y del módulo MIDI se mantienen en este repositorio, salvo los componentes externos indicados abajo.

## Editor Zoom MultiStomp

La herramienta de Zoom de `zoom.html` parte del editor **zoom-ms-utility** de **g200kg**:

- Proyecto de referencia: [g200kg/zoom-ms-utility](https://github.com/g200kg/zoom-ms-utility)
- Editor publicado por su autor: [zoom-ms-utility](https://g200kg.github.io/zoom-ms-utility/)
- El `package.json` de este repositorio conserva la atribución `@g200kg` y la declaración MIT. El archivo [LICENSE](LICENSE) se conserva en el repositorio.

La atribución del editor original no implica que MidiWebLab sea autor del código de g200kg. Las adaptaciones y cambios de MidiWebLab se mantienen junto a esa procedencia.

## Bibliotecas y dependencias

| Componente | Uso en el repositorio | Atribución / licencia registrada |
| --- | --- | --- |
| [WebAudio-Controls](https://github.com/g200kg/webaudio-controls) | Controles de audio incluidos en `js/webaudio-controls.js` | El encabezado del archivo atribuye el trabajo base a Eiji Kitamura, Ryoya Kawai y Keisuke Ai, y la integración y mejoras a g200kg. Indica Apache License 2.0. |
| [JSZip](https://github.com/Stuk/jszip) 3.1.3 | Lectura y escritura de bancos ZIP en `js/jszip.min.js` | El encabezado incluido atribuye copyright a Stuart Knightley y declara doble licencia MIT o GPLv3. También identifica a pako como componente MIT incluido. |
| [p5.js](https://p5js.org/) 1.4.0 | Dependencia cargada por `zoom.html` desde cdnjs | La licencia del proyecto p5.js es LGPL-2.1. |
| [WebMidi.js](https://github.com/djipco/webmidi) 3.0.21 | Acceso MIDI del editor Zoom; se carga desde jsDelivr | Autor: Jean-Philippe Côté. El `package.json` de la versión 3.0.21 declara Apache License 2.0. |
| [Express](https://expressjs.com/) `^4.17.1` | Servidor del modo de escritorio descrito por `package.json` | Dependencia de npm. |
| [NW.js](https://nwjs.io/) 0.47.2 y [nwjs-builder-phoenix](https://github.com/nwutils/nw-builder) `^1.15.0` | Empaquetado de la versión de escritorio | Herramientas de empaquetado declaradas en `package.json`. |

Las páginas actuales de Casio y del módulo de sonido usan las API Web MIDI y Web Audio del navegador junto con código del propio repositorio; no cargan bibliotecas remotas en sus páginas HTML.

## Marcas e imágenes

Los nombres y las imágenes de los pedales Zoom identifican los dispositivos compatibles. Las marcas y los materiales de producto pertenecen a sus titulares. El logotipo de g200kg identifica el proyecto original. MidiWebLab no reclama la propiedad de esas marcas o imágenes.

## Asistencia de edición

Algunos cambios recientes de presentación, texto y documentación se prepararon con asistencia de **ChatGPT (OpenAI)** y fueron integrados en MidiWebLab por su mantenedor. Esta mención no atribuye a ChatGPT el código de terceros ni sustituye las atribuciones y licencias anteriores.
