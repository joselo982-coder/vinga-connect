# Vinga Connect

Prototipo interactivo de una app para **Vinga Folkhögskola** (Frihamnen 15, Göteborg), desarrollado por **SJU Solutions**.
*En digital mötesplats för alla deltagare på Vinga – resan börjar här.*

Todo está en un único archivo, [`index.html`](index.html): HTML, CSS y JavaScript, sin dependencias ni fuentes externas. Así funciona incrustado en **Google Sites**.

## Qué incluye

| Pestaña | Contenido |
|---|---|
| **Inicio** | Dial de la semana con el aula y la clase (toca un día para ver su agenda), mazo deslizable “Importante” (aviso de la escuela, votación abierta, próximo evento) y el Tablón como hoja que se arrastra hacia arriba: anuncios agrupados por Hoy / Ayer / Antes, que se abren con palabras *lättläst* y traducción, y al final “Esta semana en Vinga” con eventos, votaciones y salidas de Västtrafik |
| **Studier** | Ruta de estudios real (SFI B → C → D → SAS Grund → Gymnasienivå), asistencia, puntos, *Dagens svenska* con voz, ranking de compañeros de idiomas y enlaces a Classroom, Drive, SchoolSoft, Exam.net y Deltagarsidor |
| **Chatt** | Fika-ruleta voluntaria, alumnos nuevos con botón de bienvenida, sugerencias Språkkompis, grupos y chats privados con solicitud previa, traducción por mensaje, frases rápidas en sueco, mensajes de voz, denunciar, bloquear y normas |
| **Guide** | Plano interactivo de la planta 3, aviso de ausencia (Sjukanmälan/VAB), "Bra att veta", contacto de la escuela y guía de Gotemburgo con los logos oficiales |
| **Profil** | Carné de estudiante con QR, "Sobre mí" (idiomas, intereses, privacidad), programa de padrinos, estudio de foto y avatar, e idiomas |

**Además:**
- **Respuesta táctil:** pulsación con rebote, transiciones, vibración y sonidos cortos (se pueden apagar en Ajustes). La práctica de frases de Estudios tiene efecto de acierto, racha y progreso.
- **Ajustes:** notificaciones por tipo, tema, idioma, quién ve tu perfil, personas bloqueadas, descargar mis datos, política de privacidad, contacto y **borrar cuenta** (lo exigen App Store y Google Play).
- **Centro de notificaciones:** la campana con el contador de no leídos. Cada aviso lleva a su sitio, y hay avisos tipo push cuando llega un mensaje.
- **Bienvenida de primera vez:** 4 pasos para elegir idioma, presentar la app, indicar tus idiomas y dar permiso para las notificaciones.
- **Modo oscuro:** automático según el teléfono, o claro u oscuro a mano.
- **8 idiomas:** svenska, español, English, العربية, فارسی, Türkçe, українська y русский. Árabe y persa se muestran de derecha a izquierda.
- Se adapta al móvil (pantalla completa) y al escritorio (marco de teléfono).

## Probar en local

```bash
python -m http.server 8000
```

Abre `http://localhost:8000`. Para probarlo en el móvil, conéctalo a la misma red wifi y abre `http://<IP-del-ordenador>:8000`.

## Instalar en el móvil (Android)

La maqueta es una **PWA**: lleva `manifest.json`, un service worker (`sw.js`) e iconos (`icon-192.png`, `icon-512.png` y `apple-touch-icon.png`). Chrome puede instalarla como una app con icono propio, que abre a pantalla completa y funciona sin conexión.

Chrome solo instala apps servidas por HTTPS o por `localhost`. Con el móvil conectado por **USB** (depuración USB activada):

```bash
python -m http.server 8000
adb reverse tcp:8000 tcp:8000
```

1. En el móvil, abre Chrome e ingresa `http://localhost:8000`.
2. Pulsa **⋮ → Instalar app** (o **Añadir a pantalla de inicio**).

Una vez instalada, abre la última copia guardada aunque el ordenador esté apagado. Cuando el servidor vuelve a estar disponible, carga los cambios.

## Usar en Google Sites

Ve a **Insertar → Insertar → Código insertado** y pega todo el contenido de `index.html`. Si quieres ver el marco de teléfono, usa una altura de unos 860 px.

## Importante

- **Es un prototipo.** Los horarios, las aulas, los mensajes, las personas, los eventos y las votaciones son **datos de demostración ficticios**. No se envía ni se guarda nada en ningún servidor; solo el idioma elegido se recuerda en el navegador.
- Los datos de la escuela (programas, horarios de SFI, fechas del curso, contacto y enlaces) salen de [vingafolkhogskola.se](https://vingafolkhogskola.se/) y se leyeron en noviembre de 2026.
- Los logos de Google Classroom, Google Drive, Västtrafik, 1177, CSN, Arbetsförmedlingen y Skatteverket pertenecen a sus respectivos titulares. Solo se usan para enlazar a sus servicios.
- La versión real necesitaría la aprobación de la escuela, cuentas de Google Workspace, conexión con SchoolSoft, moderación del chat y protección de datos (RGPD).
