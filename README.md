# MidiWebLab

MidiWebLab includes a MIDI Program Change utility for Zoom MultiStomp pedals. It also includes standalone Web MIDI tools for Casio keyboards, including an editor, mixer and performance pages. You can try sounds, layer instruments or split the keyboard without connecting a Zoom pedal.

## Public pages

- [MidiWebLab · catálogo de herramientas](https://jiriartem.github.io/MidiWebLab/)
- [Zoom MultiStomp editor](https://jiriartem.github.io/MidiWebLab/zoom.html)
- [Casio editor and 16-channel mixer](https://jiriartem.github.io/MidiWebLab/casio.html)
- [Casio Live](https://jiriartem.github.io/MidiWebLab/casio-live.html)
- [Casio Evolve](https://jiriartem.github.io/MidiWebLab/casio-evolve.html)
- [CTK-671 · mixer MIDI móvil](https://jiriartem.github.io/MidiWebLab/ctk-671.html)
- [Módulo de sonido MIDI móvil](https://jiriartem.github.io/MidiWebLab/midi-sound-module.html)

## Casio CTK-671 mixer

Open the [CTK-671 mixer](https://jiriartem.github.io/MidiWebLab/ctk-671.html) in a browser with Web MIDI support. It provides 16 channel strips for volume, pan, reverb and chorus sends, plus bank/program selection and synthesis-related MIDI controls. MIDI presets are saved in the current browser and are not written into the keyboard. This first version uses standard MIDI messages; model-specific SysEx editing is not included.

## Mobile MIDI sound module

The [mobile sound module](https://jiriartem.github.io/MidiWebLab/midi-sound-module.html) receives a controller over Web MIDI and synthesizes 11 multi-layer scenes locally with Web Audio, including Melancolía, Espacio profundo, InVerso and Bajo / piano (split). Built-in reverb, echo and chorus shape the layers; sustain, transposition, a limited Program Change mapping and browser-local presets are also supported.

## Connecting a Casio CT-S1 or another MIDI keyboard

1. Connect the keyboard to your computer with a USB data cable or a MIDI interface and turn it on.
2. Open the public [Casio editor](https://jiriartem.github.io/MidiWebLab/casio.html) in a browser with Web MIDI support.
3. Click **Conectar MIDI**, grant MIDI access and choose the keyboard under **Salida**. Click **Probar acorde**. Listen through the keyboard's speakers or headphones. MIDI carries instructions, not audio.
4. To play layers from the keys, select the keyboard under **Entrada** too. Turn **Local Control** off on the keyboard to avoid doubled notes, then enable **Reenviar notas del teclado a la salida**. Avoid MIDI feedback loops. Restore Local Control when you finish playing through the browser.

If you use a controller without built-in sounds, select it as **Entrada** and a separate sound module as **Salida**. Layers need a multitimbral receiver. General MIDI names are a guide and bank numbers, sounds and supported controls vary by model.

### [Editor and 16-channel mixer](https://jiriartem.github.io/MidiWebLab/casio.html)

Choose a channel, bank (MSB/LSB) and program, then click **Aplicar banco y programa**. The numeric keypad **+ / −** changes the program on the selected channel.

Under **Estudio de bandas sonoras**, select **Melancolía** and click **Cargar preset** to layer piano and strings. Try **Bajo / piano (split)** for bass below MIDI note 60 and piano from 60 upwards. Each channel has its own program, bank, volume, pan and note range. Click **Aplicar mezcla** to send your settings.

### [Casio Live](https://jiriartem.github.io/MidiWebLab/casio-live.html)

For performance, open [Casio Live](https://jiriartem.github.io/MidiWebLab/casio-live.html) instead of the editor. Keep Local Control off and check **Entrada** and **Salida** under **Ajustes MIDI**. Live routes notes automatically. Use **+ / −** on screen or on the numeric keypad to cycle through 11 presets. Live retries the MIDI connection automatically. If notes hang, click **Silenciar**.

### [Casio Evolve](https://jiriartem.github.io/MidiWebLab/casio-evolve.html)

Evolve combines the tone selected on the keyboard with four moving MIDI layers. Keep **Local Control** on to hear the keyboard's own tone, select MIDI input and output, and adjust each layer's volume, mute and evolution limits. Keyboard volume controls the overall output. Presets include strings, oboe, tuba, celesta and harp. Favorites are stored in the browser and can be exported or imported.

## Zoom MultiStomp

Test: Line6 M5, Pod X3 Live (via midisport), Pod XT Live , Floor Pod Plus, to change patches in Zoom's MS50G / Ms70CDR.
UPDATED: Now you can send program changes out FROM Zoom devices too.

Giant Shoulders:

 https://github.com/g200kg/zoom-ms-utility
 
 https://github.com/djipco/webmidi/tree/master/examples

# zoom-ms-utility
Zoom MS-50G/MS-60B/MS-70CDR multi stomp patch editor.

This is a patch utility for the ZOOM MS - 50G / 60B / 70 CDR MultiStomp guitar pedal.  
This is still a very tentative version for the confirmation of MIDI related function.

* in v1.0.2, standalone executables for Win / Mac are available. 

## Install
* **Online version** :  
Open the [public Zoom editor](https://jiriartem.github.io/MidiWebLab/) with **Chrome**; no installation is required.

* **Stand-alone version** :  

  **Windows (x64)** :  
  > Download and Unzip [zoom-ms-utility-1.0.2-win-x64.zip](https://www.g200kg.com/software/zoom-ms-utility/zoom-ms-utility-1.0.2-win-x64.zip)  
  > startup executable is `ZoomMSUtility.exe` in the folder.

  **Mac (x64)** : 
  > **You should manage `GateKeeper` by yourself**.  
  > Download and Unzip [zoom-ms-utility-1.0.2-mac-x64.zip](https://www.g200kg.com/software/zoom-ms-utility/zoom-ms-utility-1.0.2-mac-x64.zip)  
  > Starts with `ZoomMSUtility.app` in the folder.  

## Usage
* Connect PC/Mac to MS-50G/60B/70CDR via USB
* Launch this app. You should use latest ***Chrome*** for Online version
* Press accept if 'MIDI device' dialog is displayed
* Select MidiPort to 'ZOOM MS Series'

## TECH NOTE : For build standalone packages
* The standalone versions are packaged using [`NW.js`](https://nwjs.io/)
* Create dist-files with `npm run dist`.
* Start the built NW.js app with `npm run nwstart`.

## Offline mode
For windows, the standalone version is recommended for offline use.
On mac, you need to manage GateKeeper yourself to launch the standalone version. Or build it yourself or use the following offline modes.

### Via Node.js

Standard Node.js workflow, clone this repo and run:
```bash
npm install
npm start
```
As per the output, open a Browser and visit `http://localhost:3000`

### Via Other local web servers

This tool will not work if you just open the local html file by Chrome because of file access security limitation. There are several ways to use this tool in an offline environment.

1. Connect via the local server  
  If you already have a full-fledged http server such as Apache on your PC, place zoom-ms-utility in the document folder and connect via localhost. On Windows, you need to prepare your server program yourself. On Mac, Apache has already been installed, but configuration is necessary.
    https://discussions.apple.com/docs/DOC-3083

2. Connect via a simple local server.  
  Simple local server is supported in script language environment like Python. They can be used as a local-server. For example Python 3.x:  
 (1) install python 3.x.x and setup PATH  
 (2) start server with command prompt > python -m http.server 8888  
 (3) access by Chrome to http://localhost:8888/  

3. Specify startup options for Chrome  
  If `--allow-file-access-from-files` option is specified when launch, security restrictions on file access are canceled and zoom-ms-utility works.  
  For example on Windows,  
  Make a shortcut of Chrome, like
  `"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"  --allow-file-access-from-files file:///C:/Users/xxxx/zoom-ms-utility/index.html`  
  Or on Mac, use Automator shell script, like  
  `Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --allow-file-access-from-files /Users/xxxx/zoom-ms-utility/index.html`  
  Note that this method will not work if the Chrome instance is already exist. You should close all Chrome window before launch.

## History
* v1.0.2 add standalone version
* v1.0.1 Fix behavior when click a switch

## Info
If you are interested in MS-50G/70CDR MIDI function, check `midimessage.md`

## Credits and licenses

See [CREDITS.md](CREDITS.md) for the repository-wide attribution of the Zoom editor, bundled and remotely loaded libraries, browser APIs, images and project assistance.
