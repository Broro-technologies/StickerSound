<p align="center">
  <img src="docsReadme/media/banner.png" alt="StickerSound — Stickers con sonido para WhatsApp" width="100%">
</p>

<h1 align="center">StickerSound · Stickers con Sonido</h1>

<p align="center">
  Crea stickers de WhatsApp <b>con sonido</b> desde tu celular: elige un video, foto o GIF, ponle audio y envíalo.
</p>

<p align="center">
  <a href="https://github.com/Broro-technologies/StickerSound/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/Broro-technologies/StickerSound?label=versi%C3%B3n&color=00a67e"></a>
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Capacitor" src="https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white">
  <a href="LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/licencia-MIT-yellow"></a>
</p>

<p align="center">
  <a href="https://github.com/Broro-technologies/StickerSound/releases/latest"><b>⬇️ Descargar APK</b></a> ·
  <a href="#-video-tutorial-2-min">Video tutorial</a> ·
  <a href="#-cómo-instalar">Cómo instalar</a> ·
  <a href="#-cómo-se-usa">Cómo se usa</a> ·
  <a href="#-compilar-desde-el-código">Compilar</a>
</p>

---

## ✨ Qué hace

- **Crear en dos pasos:** **1 · Elegir** (video, foto o GIF y el sonido) y **2 · Editar** (encuadre de 512 × 512, el tamaño estándar de sticker; arrastra para mover, pellizca para hacer zoom, *Rellenar* / *Ajustar*; recorte de hasta 10 s, ajustes del sonido y texto encima).
- **Sonidos:** 126 sonidos sintetizados dentro de la app (libres de derechos; melodías de dominio público), tu propio audio, grabación con el micrófono o el audio original del video.
- **Mis stickers:** paquetes con nombre y autor.
  - *Añadir a WhatsApp* los publica con la API oficial de paquetes (3–30 stickers, 512 × 512, ≤ 500 KB; WhatsApp no admite sonido en paquetes).
  - *Enviar con sonido* los envía con su audio por WhatsApp Web, con una pantalla propia para vincular por código y elegir el chat.
- **Ajustes:** idioma (español / English), ayuda y acerca de.
- Interfaz con íconos Material en SVG propio (sin cargar fuentes de internet) y tipografía Poppins.

## 🎥 Video tutorial (2 min)

<p align="center">
  <a href="docsReadme/media/tutorial-completo.mp4">
    <img src="docsReadme/media/tutorial-completo.gif" alt="Video tutorial completo: instalar, vincular WhatsApp y crear un sticker con sonido" width="300">
  </a>
  <br>
  <sub>Vista rápida acelerada. Toca la animación para ver el video completo con sonido (<code>docsReadme/media/tutorial-completo.mp4</code>).</sub>
</p>

De principio a fin: cómo instalar la app, vincular tu WhatsApp, crear el sticker y enviarlo con sonido.

## 📲 Cómo instalar

1. Abre la página de **[Releases](https://github.com/Broro-technologies/StickerSound/releases/latest)** (o toca **Etiquetas** y elige la versión más nueva).
2. En **Activos**, toca el archivo **`StickersConSonido-x.y.z.apk`**.
3. Si Chrome muestra un aviso, toca **Descargar de todos modos**.
4. Cuando termine, toca **Abrir** e **Instalar**. Si es la primera vez, Android te pedirá permitir *instalar apps desconocidas* para tu navegador.
5. Si ya la tenías instalada, te saldrá **Actualizar** en vez de *Instalar*.

> ⭐ Si te sirve, **dale una estrella al repositorio**: nos ayuda a seguir creando proyectos.

## 🎬 Cómo se usa

| Paso | Qué hacer |
|---|---|
| 1 | Abre la app, toca **Vincular / ver conexión**, elige tu país y escribe tu número de WhatsApp. |
| 2 | Toca **Obtener código**, copia el código y abre WhatsApp. |
| 3 | En WhatsApp: **⋮ › Dispositivos vinculados › Vincular un dispositivo › Vincular con el número de teléfono** y pega el código. *(Solo la primera vez.)* |
| 4 | Vuelve a la app y toca **Elegir de la galería** para escoger tu video, foto o GIF. |
| 5 | Elige el sonido, ajusta encuadre y tramo, toca **Crear sticker** y luego **Guardar y enviar con sonido**. |
| 6 | Elige el chat y listo: tu sticker llega **con sonido**. 🔊 |

## 🧑‍💻 Lenguajes y tecnologías

| Lenguaje / herramienta | Uso | Aprox. |
|---|---|---|
| **JavaScript** | Interfaz, editor, motor de video/audio, conexión con WhatsApp Web (`web/`) | ~81 % |
| **Java** | Parte nativa de Android: proveedor de paquetes de stickers, archivos, actividad de WhatsApp Web (`android/`) | ~9 % |
| **HTML** | Estructura de la app (`web/index.html`) | ~6 % |
| **CSS** | Estilos y tema (`web/css/`) | ~4 % |
| **Capacitor 7** | Empaqueta la app web como APK de Android | — |
| **GitHub Actions** | Compila, firma y publica el APK en Releases | — |

Requisitos: **Android 10 o superior** (minSdk 29, targetSdk 35).

## 🛠️ Compilar desde el código

GitHub Actions (`.github/workflows/apk.yml`) compila y **firma** el APK en cada push a `main` y lo publica en **Releases** (`v<VERSION_NAME>`). En *Actions* queda además una copia por 3 días y los registros de cada compilación quedan en la rama `ci-salida`.

**Firma estable** (para poder instalar una versión encima de otra): en *Settings › Secrets and variables › Actions* crea estos secretos.

| Secreto | Valor |
|---|---|
| `STK_KS_B64` | `stickers.jks` en base64 (PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("stickers.jks")) \| Set-Clipboard`) |
| `STK_KS_PASS` | contraseña del keystore |
| `STK_KS_ALIAS` | (opcional) alias; por defecto `stickers` |

Sin esos secretos el workflow firma con una llave temporal: el APK se instala, pero para actualizar hay que desinstalar la versión anterior. **El keystore no va al repositorio.**
Para publicar una versión nueva, sube `VERSION_CODE` y `VERSION_NAME` en el workflow.

En local:

```bash
npm install
npx cap sync android
cd android && ./gradlew assembleRelease
```

Íconos: para cambiarlos a los oficiales de **Material Symbols** (necesita internet):
`npm i --no-save @material-symbols/svg-400 && node tools/iconos.mjs`

## 👥 Contribuidores

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/romocor">
        <img src="https://github.com/romocor.png" width="90" alt="Robert Moreno"><br>
        <sub><b>Robert Moreno</b></sub>
      </a><br>
      <sub>Colaborador</sub>
    </td>
    <td align="center">
      <a href="https://github.com/BrotherMoreno">
        <img src="https://github.com/BrotherMoreno.png" width="90" alt="Vito Moreno"><br>
        <sub><b>Vito Moreno</b></sub>
      </a><br>
      <sub>Desarrollo de software<br>y diseño completo de la app</sub>
    </td>
    <td align="center">
      <a href="https://github.com/Broro-technologies">
        <img src="https://github.com/Broro-technologies.png" width="90" alt="Broro Technologies"><br>
        <sub><b>Broro Technologies</b></sub>
      </a><br>
      <sub>Mantenimiento</sub>
    </td>
  </tr>
</table>

¿Quieres aportar? Abre un *issue* con tu idea o error, o envía un *pull request*.

## 📄 Licencia

Distribuido bajo la **licencia MIT**. Consulta el archivo [`LICENSE`](LICENSE).

Componentes de terceros con su propia licencia: Capacitor (MIT), mp4-muxer © Vanilagy (MIT) y Poppins © Indian Type Foundry (SIL OFL 1.1, ver `web/fonts/LICENSE.txt`). El proveedor de paquetes (`StickersProvider.java`) está escrito desde cero siguiendo la especificación pública de WhatsApp.

> App no oficial, sin relación con WhatsApp ni Meta. WhatsApp es una marca de Meta Platforms, Inc.

---

<p align="center">
  © 2026 <b>Broro Technologies</b>. Todos los derechos reservados sobre la marca Broro.<br>
  Síguenos para más proyectos 🚀
</p>
