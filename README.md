# IV Launcher

Launcher para Windows que abre en PC **tu propia copia** de un juego de Xbox Series (versión 1.0.2.1) con el motor [VIctory](https://github.com/Marvisak/VIctory) (versión [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA), con cambios nuestros).

> **No incluye ningún juego ni archivos de ningún juego.** Cada uno necesita su propia copia, ya en una carpeta de su PC (la que tiene `game_scarlett_master.exe`). No compartas los archivos del juego.

## Descargar

**[Descargar IV-Launcher.zip (última versión)](https://github.com/robosanchez/iv-launcher/releases/latest/download/IV-Launcher.zip)**

Descomprímelo donde quieras y abre `IV Launcher.exe`. Si Windows dice "Windows protegió su PC", pulsa "Más información" y "Ejecutar de todas formas" (pasa con cualquier programa sin firma).

![Pantalla de inicio](fotos/inicio-2.png)

## Qué trae

- **Bienvenida la primera vez.** Cuatro pasos: busca el juego, ajusta la imagen a tu PC y te cuenta cómo se juega.
- **Jugar con un clic.** Busca el juego solo, lo abre y se minimiza mientras juegas. Cuando lo cierras, vuelve y te dice cómo fue la última partida (minutos y fps).
- **Novedades.** Un panel con lo que trae cada versión; tras actualizar se abre solo.
- **Pantalla de carga y reparar.** Al abrirse comprueba que los archivos del motor están bien; si alguno se estropea, Comprobar lo vuelve a bajar con un botón, sin tocar tus ajustes.
- **Versiones de prueba.** Si las activas en Ajustes, recibes las mejoras antes que nadie (pueden fallar más). Si no, solo las normales.
- **Mods y motores.** Elige con qué motor juegas (puedes añadir otro victory.exe o un zip) y activa, desactiva, añade o quita mods (.dll).
- **Imagen de fondo.** Pon una imagen tuya detrás del botón de jugar (sale desenfocada).
- **Ajuste automático.** Mira tu tarjeta gráfica, su memoria, tu procesador y tu RAM y pone al momento lo que mejor les va, sin abrir el juego. La primera vez lo hace solo.
- **Barra de progreso** mientras se preparan los efectos, con el paso en que va y el tiempo que queda.
- **Actualizaciones automáticas.** Al abrirse mira si hay una versión nueva; con un clic la baja, comprueba que el archivo es el correcto, la instala y se vuelve a abrir. Tus ajustes no se tocan.
- **Comprobar.** Revisa el juego, el motor, la tarjeta, la memoria, el espacio en disco y los archivos de DLSS, y descarga lo que falte con un botón.
- **Muchos ajustes**, todos explicados en español:
  - Imagen: consola (Series S o X), DLSS y su modelo, pantalla completa, tamaño de ventana, tarjeta gráfica a usar.
  - Texturas: memoria de la tarjeta para texturas.
  - Fluidez: generación de frames (DLSS o FSR 3) y límite de fps.
  - Procesador: hilos que preparan el dibujo, esperas activas, espera a efectos nuevos, tiempo para subir texturas.
  - Luz y color: luz estimada, aclarar sombras, luz del agua, reflejos, niebla, trazado de rayos.
  - Controles: mando, ratón y teclado, cámara del coche.
  - Avanzado (plegado): los interruptores técnicos del motor, con un botón "De fábrica".

![Pantalla de carga](fotos/carga.png)

![Bienvenida](fotos/bienvenida.png)

![Novedades](fotos/novedades.png)

![Ajustes](fotos/ajustes-2.png)

![Ajustes del procesador](fotos/procesador-2.png)

![Ajustes del launcher](fotos/este-launcher.png)

![Mods y motores](fotos/mods.png)

![Comprobar](fotos/comprobar-2.png)

## Qué hace falta

- Windows 10 u 11 de 64 bits y un procesador con AVX2.
- Tarjeta gráfica NVIDIA RTX 20xx o más nueva, o AMD RX 6000 o más nueva, con los drivers al día. Probado en una RTX 5070 de 12 GB.
- 16 GB de RAM como mínimo (32 GB, mejor).
- El juego en un SSD y unos 30 GB libres en `C:` para lo que se prepara la primera vez.

## Cómo se usa

1. Abre `IV Launcher.exe`.
2. Si no encuentra el juego: **Comprobar → Buscar…** y elige `game_scarlett_master.exe` en la carpeta de tu copia.
3. Si faltan los archivos de DLSS: **Comprobar → Descargar** (los baja de NVIDIA, unos 70 MB).
4. Pulsa **JUGAR**. Dentro del juego, F1 abre los ajustes, F2 dice qué limita los fps y F3 enseña un panel de datos.
5. Si hay tirones, cierra y pulsa **Preparar y jugar**: prepara antes todos los efectos (la primera vez puede tardar más de 10 minutos).

## Qué esperar

Medido en una RTX 5070 de 12 GB con un Ryzen 7 9800X3D y 32 GB de RAM, con Series S y DLSS calidad:

| Situación | Sin generación de frames | Con generación x2 |
|---|---|---|
| Quieto o andando | unos **30-31 fps** | unos 30 reales, **unos 60 en pantalla** |
| Conduciendo por la ciudad | unos **25-27 fps** (frame típico de 36 ms) | sin medir todavía |

- Lo que más manda es el **procesador**: prepara cada frame para la tarjeta, y al conducir hay mucho más que preparar. Con un procesador más modesto los fps bajan más que con una tarjeta más modesta.
- Quedan tirones sueltos, sobre todo conduciendo y al entrar en zonas nuevas, y alguna cosa que se ve rara: es un trabajo en marcha.
- La generación de frames solo en RTX 40 y 50 con 10 GB o más; en tarjetas con menos memoria es mejor dejarla apagada.

## Si falla

Pega `%LOCALAPPDATA%\victory` en la barra del Explorador y manda `launcher-salida.txt`, el archivo más nuevo de `logs` y `data\crashes.log` si existe, con el modelo de tu tarjeta y procesador.

## Licencia y código

El motor es VIctory, con licencia GPL-3. El código fuente completo de cada versión (el motor con nuestros cambios y el launcher) va dentro del zip, en `codigo-fuente.zip`.
