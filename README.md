# Kit de Hatsune Miku: Project DIVA Mega Mix para Peanuts Native

Kit de compilación (`.pnk`) para jugar a tu propia copia del juego en un móvil Snapdragon con [Peanuts Native](https://github.com/igawa6/peanuts-native). Pensado para las Adreno 650 a 850, del Snapdragon 865 al 8 Elite Gen 6.

**Aquí no hay juego, claves ni firmware, y no se dan ni se enlazan.** El kit solo lleva datos de configuración.

| | |
|---|---|
| Archivo | [`01001CC00FA1A000-1.0.2.pnk`](01001CC00FA1A000-1.0.2.pnk) |
| Versión del juego | 1.0.0, sin actualización |
| App | Peanuts Native 0.2.3 o posterior |
| SHA-256 | `981efefd4b7b31288e1489d9d72487946a0f7e1578304b59fead182012774fb3` |

## Novedades de la 1.0.2

- **Sonido:** la música ya no debería retrasarse respecto a las notas cuando bajan los FPS.
- **Gráficos:** usa los ajustes más recientes de la app, que evitan destellos negros y texturas perdidas vistos en otros juegos.

La 1.0.2 ya se ha jugado en un POCO F7. Las mejoras de sonido y gráficos se comprobaron a fondo con la versión 1.0.6 del juego, no con la 1.0.0 de este kit. Si vienes de otra versión del kit, la app te pedirá compilar el juego otra vez. Si algo va peor, vuelve a la [1.0.1](https://github.com/DanyTech871/diva-mega-mix-kit/releases/tag/v1.0.1) y cuéntalo.

## Estado

| Móvil | Kit | Driver | Resultado |
|---|---|---|---|
| POCO F7: Snapdragon 8s Gen 4 (Adreno 825), 12 GB, Android 17 | 1.0.2 | Turnip T31v2 | Se instala, compila y se juega. Los vídeos de fondo se congelan |
| POCO F6: Snapdragon 8s Gen 3 (Adreno 735) | Anterior a la 1.0.2 | Turnip T31v2 | 60 FPS y buen rendimiento. Los vídeos de fondo se congelan y hay algunos errores gráficos, aún sin detallar |

En los demás móviles está sin probar.

### Fallo conocido: los vídeos (MV) se congelan

En las canciones que llevan un vídeo de fondo en lugar de escenario 3D, como *Gaikotsu Gakudan to Riria*, el vídeo se para y la canción sigue. No es por tu móvil ni por el driver: el reproductor del juego se bloquea con la forma en que la app le entrega las imágenes.

**La corrección ya existe y funciona en un POCO F7, pero todavía no puede ir en este kit.** Cambia dos instrucciones del juego, y la app solo acepta esos cambios en kits firmados del catálogo oficial.

Lo mejor para todos es que lo arregle la propia app, y [ya está propuesto](https://github.com/igawa6/peanuts-native/pull/3341). Cuando salga una versión de la app que lo incluya, este kit se actualizará para usarlo. Mientras tanto, evita esas canciones.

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

- Este juego solo se ha probado en las Adreno 825 y 735, las dos con **Turnip T31v2**. El resto de la tabla sale de pruebas de otros juegos.
- **T30** está en **Mr. Purple Turnip** como `turnip_mrpurple_T30-toasted`. Si no lo ves, toca **Show older releases**.
- **V41** está en **StevenMXZ Turnip and Qualcomm** como `Turnip_Gen8_V41.zip`.
- **Evita T29 y T31v1** en Android 15 o anterior: no se cargan. Con T31 a secas puede salir un brillo de colores en los puntos de luz: usa T31v2 o T30.

## Si algo falla

Justo después del fallo, mantén pulsada la carátula › **Help** › **Share log…**. Después abre un aviso en la pestaña **Issues** con:

- modelo del móvil, RAM y versión de Android
- driver que usaste
- hasta dónde llegaste
- el registro

Si te funciona, cuéntalo también: así sabremos en qué móviles va. No subas nunca el juego, las claves ni el firmware.

**Si se cuelga en un 865 o 870 con Turnip:** en el juego, ve a **Advanced › Advanced switches**, busca `DM_VK_TU_FLUSHALL` y ponlo a `1`. Baja un poco el rendimiento. En la versión 1.0.6 del juego quitó los cuelgues; en la 1.0.0 está sin probar.

## Licencia y créditos

[GPL-3.0](LICENSE) (`GPL-3.0-only`). El `.pnk` es un ZIP con archivos de texto: su contenido es también su código fuente.

Hecho con las herramientas y el formato de [Peanuts Native](https://github.com/igawa6/peanuts-native) y [peanuts-kits](https://github.com/davdxpx/peanuts-kits), de igawa6, davdxpx y colaboradores. La causa de los vídeos congelados la encontró [mnrv-pantheon](https://github.com/igawa6/peanuts-native/pull/3341) en la versión 1.0.6 del juego.

Kit no oficial. No tiene relación con SEGA, Crypton Future Media, Nintendo ni con esos proyectos. Los nombres pertenecen a sus dueños.
