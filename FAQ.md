# SV3DS — FAQ

*[Preguntas frecuentes en español](#sv3ds--preguntas-frecuentes)* · [Back to the guide](README.md)

### Do I need to own Stardew Valley?
Yes. No game files are included: you copy the `Content` folder of your own copy (PC: Steam, GOG...) to the SD card and
the console converts it. See [Installing](README.md#installing-the-console-converts-the-game).

### Does it work on the original 3DS and 2DS?
Yes, on every model of the 3DS family. It's tested on a New 3DS, and players run it on the original 3DS and 2DS too.
There it can be slower, and its memory is tighter: if you see "out of memory", check that you have the latest version
and report it.

### Will I lose my farm when I update?
No. Updating (from the title screen, or installing the new `.cia` over the old one) keeps your saves and your converted
files. When a version needs the files converted again, the game does it by itself.

### How do I move my farm to another console or SD card?
Everything is in the `sdmc:/3ds/sdv3ds/` folder (your farms are `save1.bin`, `save2.bin`...). Copy that whole folder
to the new SD card and install the game there: the converted files come with it, so you don't convert again.

### Can I use my PC save on the 3DS, or my 3DS save on PC?
Not yet. It's on the list ([#98](https://github.com/gonzalo-araoz/SV3DS-releases/issues/98)): bringing a PC save to the
3DS comes first. It's a big job, so it comes after the current bugs and the missing content.

### Will there be multiplayer?
Yes, local co-op since v0.1.214: up to four farmers, each on their own 3DS next to each other (Co-op on the title
screen, then Host or Join). There's no online play.
- Every console needs the same version of the port, and wireless turned on.
- The host's farm needs a cabin for each farmhand: buy one from Robin (it's built at once). Don't mix it up with the
  other cabins on the map.
- If something goes wrong, open an issue with coop.log and coop_lost.log from the sdv3ds folder of both SD cards.

### Can I save in the middle of the day?
Yes. Quitting in the middle of the day (Options > Quit game, or closing from the HOME Menu) keeps the day as it is. In
Load, the farm shows "Backup:"; press Y to pick up from there, once, as in the mobile versions. The night's save works as
always. There's no backup during scenes, festivals or the night.

### Does it work with mods?
Texture mods can work: replace images in your `Content` folder before converting. Mods that add code, items, maps or
events (SMAPI, Content Patcher) don't. See [Mods](README.md#mods-experimental).

### Which languages does it have?
English, Español, Français, Italiano, Deutsch, Magyar, Türkçe, Português (Brasil), Русский, 简体中文, 한국어 and 日本語. It starts in your
console's language; change it in Options.

### Is it the whole game?
Almost everything up to 1.6 is in, and what's missing is being added. Something that doesn't work like the original
is a bug: please [open an issue](https://github.com/gonzalo-araoz/SV3DS-releases/issues) with a photo of the screen.

### Can I support the project?
It's free and always will be; nothing is unlocked by paying. If you want to support the time put into it:
[Ko-fi](https://ko-fi.com/gonzaatt) or [PayPal](https://paypal.me/gonzaaraoz). And please buy Stardew Valley: it's
ConcernedApe's work.

---

# SV3DS — Preguntas frecuentes

*[FAQ in English](#sv3ds--faq)* · [Volver a la guía](README.md#sv3ds--stardew-valley-para-nintendo-3ds)

### ¿Necesito tener Stardew Valley?
Sí. No incluye archivos del juego: copiás la carpeta `Content` de tu copia (PC: Steam, GOG...) a la SD y la consola la
convierte. Mirá [Instalación](README.md#instalación-la-consola-convierte-el-juego).

### ¿Funciona en la 3DS y 2DS originales?
Sí, en todos los modelos de la familia 3DS. Se prueba en una New 3DS, y los jugadores también la usan en las 3DS y 2DS
originales. Ahí puede ir más lenta y tiene menos memoria: si ves "sin memoria", fijate de tener la última versión y
reportalo.

### ¿Pierdo mi granja al actualizar?
No. Actualizar (desde la pantalla de título, o instalando el `.cia` nuevo encima del viejo) mantiene tus partidas y los
archivos convertidos. Cuando una versión necesita convertir los archivos de nuevo, el juego lo hace solo.

### ¿Cómo paso mi granja a otra consola o SD?
Todo está en la carpeta `sdmc:/3ds/sdv3ds/` (tus granjas son `save1.bin`, `save2.bin`...). Copiá esa carpeta entera a la
SD nueva e instalá el juego ahí: los archivos convertidos van con ella, así que no hay que convertir de nuevo.

### ¿Puedo usar mi partida de PC en la 3DS, o la de la 3DS en PC?
Todavía no. Está en la lista ([#98](https://github.com/gonzalo-araoz/SV3DS-releases/issues/98)): primero traer una
partida de PC a la 3DS. Es un trabajo grande, así que viene después de los bugs actuales y del contenido que falta.

### ¿Va a tener multijugador?
Sí, cooperativo local desde la v0.1.214: hasta cuatro granjeros, cada uno en su 3DS una al lado de la otra (Cooperativo
en la pantalla de título, después Anfitrión o Unirse). No hay juego en línea.
- Todas las consolas necesitan la misma versión del port y la conexión inalámbrica encendida.
- La granja del anfitrión necesita una cabaña por cada granjero invitado: se compra a Robin (se construye al instante).
  No hay que confundirla con las otras cabañas del mapa.
- Si algo falla, abrí un issue con coop.log y coop_lost.log de la carpeta sdv3ds de las dos SD.

### ¿Puedo guardar en medio del día?
Sí. Al salir en medio del día (Opciones > Salir del juego, o cerrando desde el menú HOME) el día queda como estaba. En
Cargar, la granja muestra "Respaldo:"; con Y seguís desde ahí, una vez, como en las versiones de celular. El guardado de
la noche funciona como siempre. No hay respaldo durante escenas, festivales ni la noche.

### ¿Funciona con mods?
Los mods de texturas pueden funcionar: reemplazá imágenes en tu carpeta `Content` antes de convertir. Los que agregan
código, objetos, mapas o eventos (SMAPI, Content Patcher) no. Mirá [Mods](README.md#mods-experimentales).

### ¿Qué idiomas tiene?
English, Español, Français, Italiano, Deutsch, Magyar, Türkçe, Português (Brasil), Русский, 简体中文, 한국어 y 日本語. Arranca en el idioma de tu
consola; se cambia en Opciones.

### ¿Es el juego completo?
Casi todo hasta la 1.6 ya está, y lo que falta se va agregando. Si algo no funciona como en el original es un bug:
[abrí un issue](https://github.com/gonzalo-araoz/SV3DS-releases/issues) con una foto de la pantalla.

### ¿Puedo apoyar el proyecto?
Es gratis y lo va a seguir siendo; pagar no desbloquea nada. Si querés apoyar el tiempo que lleva:
[Ko-fi](https://ko-fi.com/gonzaatt) o [PayPal](https://paypal.me/gonzaaraoz). Y comprá Stardew Valley: es obra de
ConcernedApe.
