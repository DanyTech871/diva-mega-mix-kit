# Kit de Hatsune Miku: Project DIVA Mega Mix para Peanuts Native

Kit de compilación (`.pnk`) para jugar a tu propia copia del juego en un móvil Snapdragon con [Peanuts Native](https://github.com/igawa6/peanuts-native). Pensado para las Adreno 650 a 850, del Snapdragon 865 al 8 Elite Gen 6.

**Aquí no hay juego, claves ni firmware, y no se dan ni se enlazan.** El kit solo lleva datos de configuración.

| | |
|---|---|
| Archivo | [`01001CC00FA1A000-1.0.1.pnk`](01001CC00FA1A000-1.0.1.pnk) |
| Versión del juego | 1.0.0, sin actualización |
| App | Peanuts Native 0.2.3 o posterior |
| SHA-256 | `f94a135168257e32321ffafb329113fb170361481ad4b468b79d49712e7e18bc` |

## Estado

Probado **solo en un Snapdragon 8s Gen 4 (Adreno 825)**, con el kit 1.0.0: funciona bien. La 1.0.1 solo cambia qué driver se elige en los móviles con un driver de fábrica antiguo, y aún no se ha jugado con ella. En los demás móviles está sin probar.

## Qué necesitas

- Android 13 o superior.
- Unos 20 GB libres.
- Mejor 8 GB de RAM o más: el juego reserva unos 3,3 GB, y con 6 GB Android podría cerrarlo.
- Tu copia del juego, tus claves y tu firmware, sacados de tu propia consola.

## Instalación

1. Descarga el `.pnk` y pásalo al móvil.
2. En la app, añade tus claves, tu firmware y la carpeta del juego.
3. Para no duplicar los 15 GB del juego, activa **Settings › Library › Load NSP / XCI directly**.
4. Ve a **Settings › App › Build kits › Import a file** y elige el `.pnk`.
5. La app avisa de que el kit no está firmado, porque no es del catálogo oficial. Activa **I trust this file** y toca **Use this kit**.
6. Pon el driver en **Settings › Graphics › GPU driver**, según la tabla de abajo.
7. Toca el juego y luego **Build**, con el móvil enchufado. Al terminar, toca **Play**.

## Qué driver usar

| Snapdragon | Adreno | Driver |
|---|---|---|
| 865, 870, 888 | 650, 660 | Turnip T30. El driver de fábrica del 865 no sirve |
| 8 Gen 1 a 8 Gen 3, 8s Gen 3 | 730 a 750 | Turnip T30 |
| 8s Gen 4, 8 Gen 5, 8 Elite, 8 Elite Gen 5 | 825 a 840 | Turnip T30, Turnip Gen8 V41 o el de fábrica (**System**) |
| 8 Elite Gen 6 y Extreme | 845, 850 | Primero el de fábrica (**System**) |

- Este juego solo se ha probado en la Adreno 825. El resto de la tabla sale de pruebas de otros juegos.
- **T30** está en **Mr. Purple Turnip** como `turnip_mrpurple_T30-toasted`. Si no lo ves, toca **Show older releases**.
- **V41** está en **StevenMXZ Turnip and Qualcomm** como `Turnip_Gen8_V41.zip`.
- **Evita T29 y T31v1** en Android 15 o anterior: no se cargan.

## Si algo falla

Justo después del fallo, mantén pulsada la carátula › **Help** › **Share log…**. Después abre un aviso en la pestaña **Issues** con:

- modelo del móvil, RAM y versión de Android
- driver que usaste
- hasta dónde llegaste
- el registro

Si te funciona, cuéntalo también: así sabremos en qué móviles va. No subas nunca el juego, las claves ni el firmware.

## Licencia y créditos

[GPL-3.0](LICENSE) (`GPL-3.0-only`). El `.pnk` es un ZIP con archivos de texto: su contenido es también su código fuente.

Hecho con las herramientas y el formato de [Peanuts Native](https://github.com/igawa6/peanuts-native) y [peanuts-kits](https://github.com/davdxpx/peanuts-kits), de igawa6, davdxpx y colaboradores.

Kit no oficial. No tiene relación con SEGA, Crypton Future Media, Nintendo ni con esos proyectos. Los nombres pertenecen a sus dueños.
