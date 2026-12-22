---
title: "Changelog"
description: "Release history and updates for HyperBridge (Español (España))."
showTableOfContents: true
---

Follow the latest updates, features, and release history for **HyperBridge**.


---

## HyperBridge v0.6.1 🚀

Esta actualización de mantenimiento y nuevas funciones incorpora la **Isla de ajustes rápidos del sistema**, **soporte de pantalla de bloqueo para la Isla Permanente nativa**, **traducción al chino simplificado (`zh-rCN`)**, tokens **`{action.N.title}`** para Widget Studio y mejoras clave en el ciclo de vida de notificaciones y Shizuku.

---

### 🌟 Novedades y aspectos destacados

* **🎛️ Isla de ajustes rápidos del sistema ([#493](https://github.com/D4vidDf/HyperBridge/pull/493))**: Nueva integración de "Ajustes del sistema" (desactivada por defecto) que muestra una isla breve (~3 s) al cambiar el ahorro de batería, modo avión, No molestar, silencio/vibración/sonido, Bluetooth, Wi-Fi, datos móviles, punto de acceso, NFC, ubicación o brillo automático. Al tocarla se abre la pantalla de Ajustes correspondiente, con interruptores individuales por cada ajuste.
* **🔒 Isla Permanente nativa en pantalla de bloqueo ([#517](https://github.com/D4vidDf/HyperBridge/pull/517))**: Añadido el interruptor **Mostrar en pantalla de bloqueo** en los ajustes de la Isla Permanente (desactivado por defecto) para que la píldora nativa de HyperOS permanezca visible junto al recorte de la cámara con el dispositivo bloqueado, sin necesidad de superposición de accesibilidad.
* **🧩 Token `{action.N.title}` en Widget Studio ([#512](https://github.com/D4vidDf/HyperBridge/pull/512))**: Las fórmulas del estudio ahora pueden leer el título de los botones de acción de la notificación por índice (`{action.0.title}`, `{action.1.title}`), permitiendo que los micro-widgets reaccionen a acciones tipo interruptor.
* **🇨🇳 Traducción al chino simplificado (`zh-rCN`) ([#503](https://github.com/D4vidDf/HyperBridge/pull/503))**: Añadido soporte completo para chino simplificado (`values-zh-rCN`).

---

### 🐛 Correcciones de errores y fiabilidad

* **Recuperación de la Isla Permanente tras deslizarla ([#518](https://github.com/D4vidDf/HyperBridge/pull/518))**: Corregido un fallo por el que deslizar hacia la izquierda la píldora de la Isla Permanente la ocultaba hasta apagar y encender la pantalla (o desbloquear el dispositivo).
* **Enrutamiento de actualizaciones con el método Shizuku ([#511](https://github.com/D4vidDf/HyperBridge/pull/511))**: Los controladores de islas con estado ahora envían también las actualizaciones a través de `ShizukuManager.notifyInPlace()` en ROMs CN con la solución alternativa de Shizuku/XMSF activada, en lugar de hacerlo solo en la primera publicación.
* **Ciclo de vida y eliminación de notificaciones originales ([#521](https://github.com/D4vidDf/HyperBridge/pull/521))**: Corregida la opción "Eliminar notificación original" para notificaciones de mensajería utilizando la clave real (`sbn.key`), y retirada adecuada de islas obsoletas o huérfanas.

---

### What's Changed

* feat(system): system toggles island for battery saver, DND, Bluetooth and more (#403) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/493
* Add Simplified Chinese (zh-rCN) localization by @lifefuck in https://github.com/D4vidDf/HyperBridge/pull/503
* fix: route island update posts through the Shizuku workaround path by @xihale in https://github.com/D4vidDf/HyperBridge/pull/511
* feat(widget): expose notification action titles as {action.N.title} by @GabrielVictorF in https://github.com/D4vidDf/HyperBridge/pull/512
* feat(permanent-island): show native permanent island on the lock screen by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/517
* Fix/bring back swiped permanent island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/518
* fix(lifecycle): remove originals by real key, retire stale and orphaned islands by @bnsware in https://github.com/D4vidDf/HyperBridge/pull/521

### New Contributors

* @lifefuck made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/503
* @xihale made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/511
* @GabrielVictorF made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/512
* @bnsware made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/521

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0_6_0...v0.6.1

---

## HyperBridge v0.6.0 🚀 — La actualización de personalización y diseño espacial

¡Te damos la bienvenida al lanzamiento oficial y estable de **HyperBridge v0.6.0**! 🎉

**v0.6.0** es nuestro lanzamiento más grande y transformador hasta la fecha. A lo largo de múltiples iteraciones de desarrollo y versiones beta, HyperBridge ha evolucionado de un puente de notificaciones a un completo **estudio de micro-widgets espaciales**, un motor abierto de **traductores personalizados** y un **compañero adaptativo para grandes pantallas** en Xiaomi HyperOS.

Tanto si quieres crear widgets personalizados para la Dynamic Island al estilo KWGT, localizar y personalizar las notificaciones de cualquier aplicación mediante expresiones regulares (regex), o monitorizar en tiempo real la carga, los indicadores de privacidad (cámara/micrófono), grabaciones de pantalla y sesiones VPN, 0.6.0 te da el control absoluto.

---

### 🌟 Aspectos destacados

#### 🎨 1. Studio Design y micro-widgets espaciales (estilo KWGT)
Construye, personaliza y vincula micro-widgets interactivos que se renderizan directamente en la Super Isla de HyperOS como vistas nativas de Android (`RemoteViews`):
* **Árbol de nodos por capas**: Organiza, agrupa y diseña contenedores (`Row`, `Column`, `Box`) junto con elementos de contenido (`Text`, `Button`, `Image`, `Progress`, `Shape`).
* **Modos de tamaño espacial**: Diseña interfaces optimizadas para todas las dimensiones de isla: **Pequeña (Small)**, **Mediana (Medium)**, **Grande (Large)**, **Extra-Grande (Extra-Large)** y **Instantánea (Snapshot)**.
* **Tokens dinámicos y fórmulas**: Vincula datos de notificación en tiempo real (`{notif.title}`, `{notif.text}`), tokens de reproducción multimedia (`{media.remaining}`), telemetría del dispositivo (`{device.battery}`), variables y fórmulas condicionales.
* **Visibilidad condicional (`showIf`)**: Muestra elementos de forma condicional (p. ej., muestra el progreso solo durante descargas activas, o renderiza botones solo cuando hay disponible una respuesta rápida).
* **Acciones interactivas en botones**: Dispara acciones de notificación, acciones inteligentes, respuestas rápidas, controles multimedia o enlaces profundos personalizados directamente desde los botones de la isla, con soporte de iconos con estado dinámico (p. ej., alternancia automática entre reproducir/pausar).
* **Tipografía y fuentes**: Importa fuentes personalizadas TTF/OTF directamente en el estudio, renderizadas en mapas de bits de alta resolución para una nitidez absoluta.
* **Libertad de estilo**: Soporte de lienzo raíz transparente, anulación de temas por contenedor y fondos de imagen en el lienzo raíz.
* **Probador de escenarios en vivo**: Prueba tu diseño en tiempo real dentro del editor contra simulaciones de reproducción de audio, códigos OTP, descargas y llamadas entrantes.
* **Empaquetado portátil `.hwidget`**: Exportación en 1 toque, modales de importación por asociación de archivos e integración completa con copias de seguridad del sistema.

📖 **Aprende más en la documentación:**
* [Resumen de Widget Studio y guía del editor](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-studio/)
* [Elementos de widget y propiedades de nodo](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-elements/)
* [Tokens dinámicos, fórmulas y condiciones `showIf`](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-formulas-conditions/)
* [Esquemas de color y anulaciones para widgets personalizados](https://hyper-bridge.app/es/docs/customization/custom-widget-color-schemes/)
* [Archivos `.hwidget`, empaquetado y exportación](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-files-packaging/)

---

#### 🧩 2. Framework de Traductores Personalizados (`.htrans`) y RAW_PARAM_V2
Toma el control absoluto de cómo se muestran las notificaciones de apps de terceros en la Super Isla:
* **Editor visual de traductores integrado**: Crea y prueba reglas personalizadas al instante sin esperar actualizaciones de la aplicación.
* **Coincidencia flexible**: Extracción por expresiones regulares (regex), mapeo dinámico de variables, asignación de acciones personalizadas y vinculación de temas.
* **Personalización granular de ranuras de la píldora y extracciones contextuales**: Elige gráficos y texto personalizados para la ranura izquierda y modos contextuales para la ranura derecha (autodetección inteligente, códigos 2FA/OTP, datos de vuelos y tarjetas de embarque, insignias de chats no leídos `+3`, porcentajes de progreso y contadores multimedia transcurrido vs. restante).
* **Temporizadores y cronómetros configurables**: Modos de inicio dedicados (*Automático*, *Primera detección* o *Marca de tiempo de la notificación*) y dirección progresiva o regresiva para llamadas, sesiones de juego y notificaciones continuas.
* **Contratos Super Island `RAW_PARAM_V2`**: Los creadores avanzados pueden omitir las plantillas estándar y construir contratos JSON nativos de HyperOS con interfaces de isla dual (`smallIslandArea` y `bigIslandArea`), `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo` y `bgInfo`.
* **Adaptación a pantalla de bloqueo y privacidad**: Selector dedicado "Mostrar en pantalla de bloqueo" que conmuta dinámicamente `islandProperty` (0 bloqueado, 1 desbloqueado), respetando estrictamente los ajustes del sistema cuando las notificaciones ocultan contenido confidencial.
* **Control de alertas y orientación**: Opción "Flotar solo en la primera alerta" para suprimir popups flotantes repetidos en notificaciones de progreso, más el modo **"Menos en horizontal"** para omitir popups flotantes en orientación apaisada.
* **Importación y exportación SAF**: Empaqueta y comparte archivos independientes `.htrans` y paquetes `.htrans.zip` entre dispositivos.

📖 **Aprende más en la documentación:**
* [Guía de traductores personalizados y editor visual](https://hyper-bridge.app/es/docs/customization/custom-translators/)
* [Especificación técnica de `.htrans` y `RAW_PARAM_V2`](https://hyper-bridge.app/es/docs/advanced/translators-specification/)
* [Ajustes de aplicaciones y comportamiento de notificaciones](https://hyper-bridge.app/es/docs/getting-started/app-settings/)

---

#### 📱 3. Rediseño adaptativo para tablets, plegables y DeX
Construido sobre los paradigmas modernos de Window Size Class para aprovechar al máximo pantallas anchas y plegables:
* **Espacio de trabajo Studio en 3 columnas**: Lienzo con desplazamiento fluido, ajuste interactivo del viewport y barras de herramientas laterales.
* **Paneles divididos y en cascada en Theme Creator**: Inspecciona la configuración del tema en un lado mientras ajustas tokens de color y componentes en el otro.
* **Experiencia de traductores en doble panel**: Navegación en cascada para acelerar la localización de cadenas y las pruebas de traducción.

📖 **Aprende más en la documentación:**
* [UI adaptativa para tablets, plegables y pantallas grandes](https://hyper-bridge.app/es/docs/getting-started/adaptive-large-screens/)

---

#### ⚡ 4. Botones de acciones inteligentes sensibles al contexto
Botones interactivos inteligentes extraídos directamente del contenido de las notificaciones entrantes:
* **Copia de OTP en 1 toque**: Aísla automáticamente códigos de verificación SMS y contraseñas de un solo uso para copiarlas al portapapeles.
* **Abrir enlaces y marcar teléfonos**: Detecta URLs y números telefónicos para abrir el navegador o llamar con un solo toque.
* **Seguimiento de paquetes**: Identifica códigos de seguimiento de paquetería para consultar envíos al instante.
* **Indicaciones de navegación**: Reconoce ubicaciones compartidas y direcciones físicas para iniciar rutas de navegación inmediatamente.
* **Selector de exclusión de apps M3 Expressive**: Filtra y añade apps a listas blancas o negras con buscador integrado.

📖 **Aprende más en la documentación:**
* [Guía de acciones inteligentes sensibles al contexto](https://hyper-bridge.app/es/docs/features/smart-actions/)
* [Contribución de idiomas y patrones de acciones inteligentes](https://hyper-bridge.app/es/docs/contributing/smart-actions-languages/)

---

#### 🏝️ 5. Nuevas islas de sistema y telemetría
Integración nativa ampliada para funciones esenciales del sistema sin necesidad de root:
* **Isla de indicadores de privacidad**: Indicadores en vivo en la isla cuando el micrófono o la cámara están en uso, con estilos configurables (iconos de sensor vs. puntos de color minimalistas), texto de estado opcional y vista previa en tiempo real.
* **Isla de estado de carga**: Isla interactiva de carga con diseños personalizables, vista previa en directo, modo de visualización de velocidad de carga, cálculo de potencia en baterías de doble celda y estimación de tiempo de carga de Xiaomi.
* **Controles de grabación de pantalla**: Conexión IPC directa con la Grabadora de Pantalla de Xiaomi (`com.miui.screenrecorder`) para pausar, reanudar y detener grabaciones desde la isla, con previsualización tras guardar.
* **Conectividad VPN**: Monitor del sistema con duración en directo, banderas de país, desconexión en 1 toque, orden de prioridad de proveedores y soporte para Cloudflare WARP.
* **Depuración USB e inalámbrica**: Isla automática que indica sesiones activas de depuración ADB.
* **Actualizaciones del sistema**: Integración nativa con la Super Isla para seguir la descarga e instalación de actualizaciones de Xiaomi.

📖 **Aprende más en la documentación:**
* [Guía de islas de sistema y telemetría](https://hyper-bridge.app/es/docs/features/system-apps/)
* [Información general de Islas Dinámicas](https://hyper-bridge.app/es/docs/features/dynamic-islands/)

---

#### 🌟 6. Ecosistema de temas y Showcase de la comunidad
* **Plataforma Community Showcase**: Explora e instala creaciones de la comunidad en [hyper-bridge.app/showcase/](https://hyper-bridge.app/showcase/), con enlaces destacados dentro de la app.
* **Formato de empaquetado `.hscheme`**: Especificación estandarizada de temas de color con validación estricta para compartir con total fiabilidad.
* **Gestor de temas Material 3 Expressive**: Pantalla de temas renovada con animaciones fluidas y compartición de archivos con nombres legibles.
* **10 plantillas oficiales de HyperOS**: Diseña interfaces usando las plantillas oficiales de Xiaomi (seguimiento de envíos, tarjetas de embarque, transferencias de progreso, llamadas, cápsulas multimedia, etc.).
* **Bento Grid en la pantalla de diseño**: Navegación unificada para Temas, Widgets de Isla, Diseños Personalizados y Traductores Inteligentes.

📖 **Aprende más en la documentación:**
* [Resumen de Design Hub](https://hyper-bridge.app/es/docs/customization/design-hub/)
* [Diseños personalizados y plantillas oficiales de HyperOS](https://hyper-bridge.app/es/docs/features/custom-designs/)
* [Creador de temas y esquemas de color](https://hyper-bridge.app/es/docs/customization/theme-creator/)
* [Especificación de empaquetado de temas `.hscheme`](https://hyper-bridge.app/es/docs/advanced/theme-packaging-spec/)
* [Guía del Community Showcase](https://hyper-bridge.app/es/docs/customization/community-showcase/) y [Cómo enviar creaciones](https://hyper-bridge.app/es/docs/contributing/showcase-submission/)

---

#### ⚡ 7. Rendimiento y Motor de Notificaciones 2.0
* **Despacho en memoria con latencia cero**: La lectura de preferencias en la ruta crítica de notificaciones utiliza StateFlows en caché, eliminando cuellos de botella de SQLite/DataStore.
* **Control de generaciones y registro de expiración**: `SourceProcessingGeneration` y `ExpiredIslandRegistry` eliminan condiciones de carrera, islas fantasma y parpadeos.
* **Fiabilidad en mensajería, cortina y desbloqueo**: El seguimiento de familias de presentación gestiona ráfagas de chats grupales en WhatsApp, Telegram y Signal, corrigiendo duplicaciones en la cortina, comportamientos de respuesta/descarte, parpadeos al desbloquear con múltiples mensajes y duplicaciones de notificaciones de respaldo.
* **Avatares `MessagingStyle` de AndroidX**: Las fotos de perfil se muestran nítidas sin tintes incorrectos del tema del sistema.
* **Contadores multimedia monoespaciados y sincronización de búsqueda**: Integración del parámetro nativo `sameWidthDigitInfo` de HyperOS en la Big Island para evitar fluctuaciones y redimensionamientos durante la reproducción, junto con sincronización exacta del contador al adelantar o retroceder.
* **Vida útil de llamadas y navegación**: Clasificación precisa de llamadas (entrante, en curso, retenida, finalizada), desmantelamiento limpio de islas al finalizar la llamada y ampliación de la vida útil de las islas de llamada y navegación más allá del límite predeterminado de 1 hora de HyperOS.
* **Isla permanente y precisión en barras de progreso**: Cede momentáneamente ante notificaciones nativas prioritarias antes de restaurarse con suavidad, permanece visible mientras el reproductor está activo y evita que porcentajes de descuento o notificaciones continuas del navegador activen falsas barras de descarga.
* **Compatibilidad con HyperOS 4 Beta**: Garantiza la visibilidad de las islas aplicando explícitamente parámetros `dismissible: false`.
* **Apertura directa de apps**: Las cápsulas de mensajería inician aplicaciones mediante intents de actividad directos, eliminando retardos de trampolín.

📖 **Aprende más en la documentación:**
* [Configuración de la Isla Permanente](https://hyper-bridge.app/es/docs/features/permanent-island/)
* [Respuesta rápida e islas de mensajería](https://hyper-bridge.app/es/docs/features/inline-reply/)
* [Diagnóstico y seguimiento de eventos](https://hyper-bridge.app/es/docs/troubleshooting/diagnostics/)
* [Portal completo de documentación de HyperBridge](https://hyper-bridge.app/es/docs/)

---

### 📋 Cambios a lo largo de la versión 0.6.0

* l10n: Actualización de la traducción al coreano por @alexkoala en [#276](https://github.com/D4vidDf/HyperBridge/pull/276)
* feat(i18n): traducción completa al árabe por @solom185 en [#280](https://github.com/D4vidDf/HyperBridge/pull/280)
* chore: actualización de versión a 0.6.0-dev1 y migración de changelogs a documentación web por @D4vidDf en [#281](https://github.com/D4vidDf/HyperBridge/pull/281)
* Epic/283: integración de funciones y mejoras del fork de sykeptical en hyper bridge v060 por @D4vidDf in [#300](https://github.com/D4vidDf/HyperBridge/pull/300)
* Feature/app config screen por @D4vidDf en [#301](https://github.com/D4vidDf/HyperBridge/pull/301)
* feat: Botones de acciones inteligentes — Copia de OTP, abrir enlace, llamar, seguimiento de paquetes (#270) por @noelpatata2 en [#303](https://github.com/D4vidDf/HyperBridge/pull/303)
* fix: la isla permanente no permanece oculta tras notificaciones multimedia/focus persistentes (#255) por @noelpatata2 en [#304](https://github.com/D4vidDf/HyperBridge/pull/304)
* feat(diagnostics): registro de descartes silenciosos, nuevas islas y eliminaciones del sistema por @noelpatata2 en [#308](https://github.com/D4vidDf/HyperBridge/pull/308)
* fix(i18n): restauración de caracteres especiales en traducciones (#309) por @D4vidDf en [#311](https://github.com/D4vidDf/HyperBridge/pull/311)
* fix: el TTL de islas estándar y de mensaje sigue el Auto-hide (#278) por @D4vidDf en [#312](https://github.com/D4vidDf/HyperBridge/pull/312)
* update dev branch por @D4vidDf en [#313](https://github.com/D4vidDf/HyperBridge/pull/313)
* feat(settings): créditos de islas del sistema y actualización de localización al español por @D4vidDf en [#314](https://github.com/D4vidDf/HyperBridge/pull/314)
* refactor(ui): reorganización de pantallas de ajustes, personalización de navegación y selector de apps por @D4vidDf en [#315](https://github.com/D4vidDf/HyperBridge/pull/315)
* feat(smart-actions): botón de indicaciones para enlaces de mapas compartidos (#270) por @noelpatata2 en [#316](https://github.com/D4vidDf/HyperBridge/pull/316)
* feat(ui): introducción de `FeaturedNotificationWarningBanner` y aviso en `ActiveAppsPage` por @D4vidDf en [#317](https://github.com/D4vidDf/HyperBridge/pull/317)
* feat(smart-actions): botón de indicaciones para direcciones físicas (#270) por @noelpatata2 en [#318](https://github.com/D4vidDf/HyperBridge/pull/318)
* ci: flujo de trabajo de GitHub Actions para validación de tests y artefactos de APK debug (#349) por @D4vidDf en [#352](https://github.com/D4vidDf/HyperBridge/pull/352)
* feat(translators): Framework de Traductores Personalizados (.htrans), Editor Visual, Motor Dinámico y Compartición SAF (#271) por @D4vidDf en [#353](https://github.com/D4vidDf/HyperBridge/pull/353)
* feat: integración de isla de actualización del sistema y ajustes de personalización por @D4vidDf en [#365](https://github.com/D4vidDf/HyperBridge/pull/365)
* fix: el toque en la isla de mensajes vuelve a abrir la app en Android 15+ (#359) por @noelpatata en [#366](https://github.com/D4vidDf/HyperBridge/pull/366)
* fix: agrupación forzada de islas solo en Android 16+ (#358) por @noelpatata en [#368](https://github.com/D4vidDf/HyperBridge/pull/368)
* feat: modo de presentación RAW_PARAM_V2 con variables y acciones personalizadas por @D4vidDf en [#369](https://github.com/D4vidDf/HyperBridge/pull/369)
* fix: descartar el resumen del grupo cuando no quedan islas (#372) por @noelpatata en [#373](https://github.com/D4vidDf/HyperBridge/pull/373)
* fix: el toque en la isla de mensajes abre la app mediante una actividad directa (#371, #382) por @noelpatata en [#386](https://github.com/D4vidDf/HyperBridge/pull/386)
* feat(design): Compositor Visual de Plantillas de Isla con 10 plantillas oficiales de HyperOS, Bento Grid y Gestor de Diseños (#272, #327, #383, #385) por @D4vidDf en [#390](https://github.com/D4vidDf/HyperBridge/pull/390)
* fix: asegurar visibilidad de islas en HyperOS 4 Beta configurando dismissible en false por @D4vidDf en [#393](https://github.com/D4vidDf/HyperBridge/pull/393)
* refactor(strings): optimización de recursos de cadenas para Crowdin y simplificación de guías por @D4vidDf en [#399](https://github.com/D4vidDf/HyperBridge/pull/399)
* fix(messaging): soporte de avatares AndroidX MessagingStyle y prevención de tinte (#395) por @D4vidDf en [#406](https://github.com/D4vidDf/HyperBridge/pull/406)
* fix(call): coincidencia de palabras clave de silencio como palabras completas por @noelpatata en [#408](https://github.com/D4vidDf/HyperBridge/pull/408)
* PR: Estudio de Micro-Widgets estilo KWGT y Constructor de Islas Espaciales (#273, Phase 5) por @D4vidDf en [#411](https://github.com/D4vidDf/HyperBridge/pull/411)
* fix(progress): porcentajes de descuento no activan progreso de descarga (#408 follow-up) por @noelpatata en [#412](https://github.com/D4vidDf/HyperBridge/pull/412)
* feat: persistencia de traductores con diseños personalizados, modales de importación y soporte de copia de seguridad por @D4vidDf en [#413](https://github.com/D4vidDf/HyperBridge/pull/413)
* fix: desacoplamiento de ID de widget y assets al duplicar un diseño personalizado por @D4vidDf en [#414](https://github.com/D4vidDf/HyperBridge/pull/414)
* feat(translator): orden configurable de medios en píldora compacta y estilo de isla para widgets por @D4vidDf en [#415](https://github.com/D4vidDf/HyperBridge/pull/415)
* feat(translator): opción 'flotar solo en la primera alerta' para suprimir pop-ups repetidos por @D4vidDf en [#416](https://github.com/D4vidDf/HyperBridge/pull/416)
* chore: actualización de SDKs, dependencias y configuración de temas Material 3 por @D4vidDf en [#418](https://github.com/D4vidDf/HyperBridge/pull/418)
* feat(studio): selector de formas de botón y test de serialización por @D4vidDf en [#419](https://github.com/D4vidDf/HyperBridge/pull/419)
* fix(nav): preservación de la pila de navegación y pestaña inicial entre cambios de configuración por @D4vidDf en [#420](https://github.com/D4vidDf/HyperBridge/pull/420)
* feat(system): isla de estado de carga por @noelpatata en [#424](https://github.com/D4vidDf/HyperBridge/pull/424)
* feat(charging): opciones de diseño personalizables y vista previa en vivo para la isla de carga por @D4vidDf en [#426](https://github.com/D4vidDf/HyperBridge/pull/426)
* feat(design): enlace de tarjetas de banner hacia páginas del showcase por @D4vidDf en [#427](https://github.com/D4vidDf/HyperBridge/pull/427)
* feat(design): rediseño de hoja de compartir con vistas previas estáticas y selector de exportación por @D4vidDf en [#428](https://github.com/D4vidDf/HyperBridge/pull/428)
* feat(ui): rediseño de tarjetas de gestores con menú desplegable y confirmación de borrado por @D4vidDf en [#429](https://github.com/D4vidDf/HyperBridge/pull/429)
* feat(system): isla de depuración USB e inalámbrica por @noelpatata en [#430](https://github.com/D4vidDf/HyperBridge/pull/430)
* feat(vpn): pantalla de personalización de isla VPN y modos de detección por @D4vidDf en [#431](https://github.com/D4vidDf/HyperBridge/pull/431)
* refactor(island): eliminación de vinculación de micro-widgets y gestión de fuentes de la isla permanente por @D4vidDf en [#432](https://github.com/D4vidDf/HyperBridge/pull/432)
* feat(translator): comportamiento de mostrar en pantalla de bloqueo y cambio dinámico de propiedad por @D4vidDf en [#433](https://github.com/D4vidDf/HyperBridge/pull/433)
* feat(packaging): formato .hscheme y validación estandarizada de paquetes por @D4vidDf en [#443](https://github.com/D4vidDf/HyperBridge/pull/443)
* feat(studio): soporte de importación de fuentes personalizadas y selectores de paleta y familia tipográfica por @D4vidDf en [#446](https://github.com/D4vidDf/HyperBridge/pull/446)
* feat(widget): renderizado de fuentes personalizadas a bitmap y mejora de resolución por @D4vidDf en [#447](https://github.com/D4vidDf/HyperBridge/pull/447)
* feat(charging): modo de velocidad de carga, cálculo para doble celda y estimación de tiempo de carga Xiaomi por @D4vidDf en [#448](https://github.com/D4vidDf/HyperBridge/pull/448)
* feat(design): creación de diseños vía Widget Studio desde el flujo de añadir diseño por @D4vidDf en [#449](https://github.com/D4vidDf/HyperBridge/pull/449)
* feat(studio): fondo transparente y anulación de temas por contenedor por @D4vidDf en [#451](https://github.com/D4vidDf/HyperBridge/pull/451)
* feat(widget): soporte de imágenes de fondo en lienzo raíz y resolución visual mejorada por @D4vidDf en [#452](https://github.com/D4vidDf/HyperBridge/pull/452)
* feat: base de UI adaptativa para tablets, plegables y pantallas horizontales (Parte 1) por @D4vidDf en [#453](https://github.com/D4vidDf/HyperBridge/pull/453)
* feat(theme): modernización de Theme Manager con Material 3 Expressive y compartición de archivos por @D4vidDf en [#454](https://github.com/D4vidDf/HyperBridge/pull/454)
* feat(theme): interfaz de panel dividido y en cascada para Theme Creator en tablets y plegables por @D4vidDf en [#455](https://github.com/D4vidDf/HyperBridge/pull/455)
* feat(studio): diseño adaptativo en 3 columnas, desplazamiento de lienzo y ajustes fluidos por @D4vidDf en [#456](https://github.com/D4vidDf/HyperBridge/pull/456)
* feat(studio): personalización de marcadores de posición, renderizado en vivo y empaquetado por @D4vidDf en [#457](https://github.com/D4vidDf/HyperBridge/pull/457)
* refactor(studio): extracción de ImageConfigSelectorCard para fuentes de imagen y configuración por @D4vidDf en [#458](https://github.com/D4vidDf/HyperBridge/pull/458)
* feat(translator): diseño adaptativo de panel dividido y navegación en cascada en editor por @D4vidDf en [#460](https://github.com/D4vidDf/HyperBridge/pull/460)
* feat(translator): personalización granular de ranuras de la píldora, diseños contextuales y modos de contador por @D4vidDf en [#463](https://github.com/D4vidDf/HyperBridge/pull/463)
* fix(translator): restauración de traductores estándar y de mensaje al diseño de píldora rc1 por @D4vidDf en [#466](https://github.com/D4vidDf/HyperBridge/pull/466)
* docs: actualización de README para 0.6.0 y renovación de capturas por @D4vidDf en [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* fix(translator): uso de sameWidthDigitInfo en contador multimedia para evitar redimensionamiento por @D4vidDf en [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* feat(translator): inicio de temporizador y dirección configurables para traductores personalizados por @D4vidDf en [#471](https://github.com/D4vidDf/HyperBridge/pull/471)
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions por @D4vidDf en [#475](https://github.com/D4vidDf/HyperBridge/pull/475)
* fix: la isla permanente permanece oculta mientras se reproduce contenido multimedia (#445) por @noelpatata en [#476](https://github.com/D4vidDf/HyperBridge/pull/476)
* fix(progress): notificaciones continuas del navegador no activan barra de descarga (#231) por @noelpatata en [#477](https://github.com/D4vidDf/HyperBridge/pull/477)
* feat(settings): opción "Menos en horizontal" para omitir pop-up flotante al rotar por @noelpatata en [#478](https://github.com/D4vidDf/HyperBridge/pull/478)
* fix(privacy): ocultar notificaciones del puente en pantalla de bloqueo si el origen está oculto por @noelpatata en [#479](https://github.com/D4vidDf/HyperBridge/pull/479)
* i18n(es): traducciones al español para ajuste de flotación en horizontal y solución de problemas por @D4vidDf en [#483](https://github.com/D4vidDf/HyperBridge/pull/483)
* feat(system): isla de indicadores de privacidad para micrófono y cámara en uso (#481) por @noelpatata en [#486](https://github.com/D4vidDf/HyperBridge/pull/486)
* fix(call): finalizar isla de llamada cuando la app la reescribe como seguimiento (#226) por @noelpatata en [#487](https://github.com/D4vidDf/HyperBridge/pull/487)
* fix(call,nav): islas de llamada y navegación superan el límite predeterminado de 1 h (#168) por @noelpatata en [#488](https://github.com/D4vidDf/HyperBridge/pull/488)
* fix: la notificación del puente no repite el origen cuando la isla no se puede dibujar (#485) por @noelpatata en [#489](https://github.com/D4vidDf/HyperBridge/pull/489)
* feat(privacy): opciones de personalización de estilo de indicador (icono vs punto) y visibilidad de texto por @D4vidDf en [#491](https://github.com/D4vidDf/HyperBridge/pull/491)
* fix: corrección de duplicación de WhatsApp en cortina, parpadeo con múltiples mensajes y sincronización de contador por @D4vidDf en [#492](https://github.com/D4vidDf/HyperBridge/pull/492)
* release: HyperBridge v0.6.0 Stable por @D4vidDf en [#484](https://github.com/D4vidDf/HyperBridge/pull/484)

---

### 💖 Comunidad y agradecimientos

Un sincero agradecimiento a todas las personas que han contribuido con código, traducciones, pruebas y comentarios durante este hito:
* **[Sykeptical](https://github.com/sykeptical)** por los controles IPC de Grabación de Pantalla, integración de VPN y conceptos iniciales de deduplicación de mensajería.
* **@noelpatata / @noelpatata2** por los botones de Acciones Inteligentes, la isla de Indicadores de Privacidad, la isla de depuración USB/inalámbrica, la isla de estado de carga, el modo "Menos en horizontal", la privacidad en pantalla de bloqueo y las soluciones de ciclo de vida de llamadas/navegación.
* **@alexkoala** y **@solom185** por las traducciones localizadas.
* A todos los probadores y creadores del Community Showcase en Discord y GitHub.

**Registro completo de cambios**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0

---

## HyperBridge v0.6.0: La actualización espacial y de personalización 🚀

¡Te damos la bienvenida al lanzamiento oficial y estable de **HyperBridge v0.6.0**! 🎉

**v0.6.0** es nuestra versión más grande y transformadora hasta la fecha. A lo largo de múltiples iteraciones de desarrollo y versiones beta, HyperBridge ha evolucionado de un puente de notificaciones a un completo **estudio de micro-widgets espaciales**, un motor abierto de **traductores personalizados**, y un **compañero adaptativo para pantallas grandes** en Xiaomi HyperOS.

Ya sea que desees crear micro-widgets interactivos estilo KWGT para la Dynamic Island, localizar y personalizar las notificaciones de cualquier aplicación mediante expresiones regulares (regex), o monitorizar en tiempo real la carga de batería, indicadores de privacidad (cámara/micrófono), grabaciones de pantalla y sesiones VPN, la versión 0.6.0 te ofrece control total.

---

### 🌟 Aspectos destacados

#### 🎨 1. Diseños de Studio y Micro-Widgets Espaciales (Estilo KWGT)
Crea, personaliza y vincula micro-widgets interactivos que se representan directamente en tu Super Island de HyperOS como vistas nativas de Android (`RemoteViews`):
* **Árbol de nodos por capas**: Organiza, agrupa y estiliza contenedores (`Row`, `Column`, `Box`) junto con elementos de contenido (`Text`, `Button`, `Image`, `Progress`, `Shape`).
* **Modos de dimensionamiento espacial**: Diseña estructuras optimizadas para todas las dimensiones de la isla: **Small**, **Medium**, **Large**, **Extra-Large** y **Snapshot**.
* **Tokens dinámicos y fórmulas**: Vincula cargas útiles de notificaciones en tiempo real (`{notif.title}`, `{notif.text}`), tokens de reproducción multimedia (`{media.remaining}`), telemetría del dispositivo (`{device.battery}`), variables y fórmulas condicionales.
* **Visibilidad condicional (`showIf`)**: Muestra elementos de forma condicional (por ejemplo, mostrar el progreso solo durante descargas activas, o renderizar botones solo cuando haya una respuesta rápida disponible).
* **Acciones interactivas de botones**: Activa acciones de notificación, acciones inteligentes, respuestas rápidas, controles multimedia o enlaces directos personalizados directamente desde los botones de la isla, con cambio dinámico de iconos (ej. alternar play/pausa).
* **Tipografía y fuentes**: Importa fuentes personalizadas TTF/OTF directamente en el estudio, renderizadas en mapas de bits de alta resolución para una visualización nítida.
* **Libertad de estilo**: Soporte de lienzo raíz transparente, reemplazos de esquema de color por contenedor e imágenes de fondo en el lienzo raíz.
* **Simulador de escenarios en tiempo real**: Prueba tu diseño directamente dentro del editor frente a reproducciones de audio simuladas, mensajes OTP, descargas y llamadas entrantes.
* **Empaquetado portátil `.hwidget`**: Exportación en un toque, modales de importación por asociación de archivos e integración completa con copias de seguridad del sistema.

📖 **Aprende más en la documentación:**
* [Guía del Editor y Descripción General de Widget Studio](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-studio/)
* [Elementos y Propiedades de Nodos de Widgets](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-elements/)
* [Tokens Dinámicos, Fórmulas y Condiciones `showIf`](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-formulas-conditions/)
* [Esquemas de Color Personalizados y Reemplazos](https://hyper-bridge.app/es/docs/customization/custom-widget-color-schemes/)
* [Archivos `.hwidget`, Empaquetado y Distribución](https://hyper-bridge.app/es/docs/widget-studio/custom-widget-files-packaging/)

---

#### 🧩 2. Framework de Traductores Personalizados (`.htrans`) y RAW_PARAM_V2
Toma el control absoluto de cómo se muestran las notificaciones de aplicaciones de terceros en la Super Island:
* **Editor visual integrado de traductores**: Crea y prueba reglas personalizadas sin esperar actualizaciones de la aplicación.
* **Coincidencia flexible**: Extracción mediante patrones regex, mapeo dinámico de variables, asignación de acciones personalizadas y vinculación de temas.
* **Personalización granular de ranuras de píldora y extracciones contextuales**: Elige gráficos/textos personalizados para la ranura izquierda y modos categorizados para la ranura derecha—incluyendo Autodetección inteligente, códigos 2FA/OTP, detalles de vuelo y tarjeta de embarque, insignias de chat no leído (`+3`), porcentajes de progreso y contadores de reproducción transcurrido vs. restante (delimitados estrictamente a traductores personalizados para preservar el diseño clásico incorporado).
* **Temporizadores y cronómetros configurables**: Modos dedicados de inicio de temporizador (*Automático*, *Primer detectado* o *Marca de tiempo de la notificación*) y dirección ascendente/descendente para llamadas de voz, sesiones de juego y notificaciones continuas sin cronómetros nativos.
* **Contratos Super Island `RAW_PARAM_V2`**: Los creadores avanzados pueden omitir las plantillas estándar y construir contratos JSON nativos de HyperOS con distribuciones de isla dual (`smallIslandArea` y `bigIslandArea`), `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo` y `bgInfo`.
* **Adaptación a pantalla de bloqueo y privacidad**: Selector dedicado "Mostrar en pantalla de bloqueo" que conmuta dinámicamente `islandProperty` (0 bloqueado, 1 desbloqueado) para visibilidad en la pantalla de bloqueo, respetando estrictamente los ajustes de privacidad del sistema cuando la notificación de origen oculta contenido confidencial.
* **Control de alertas y orientación**: Selector "Flotar solo en la primera alerta" para suprimir avisos emergentes repetidos en notificaciones de progreso frecuente, además del **Modo "Menos en horizontal"** para omitir avisos flotantes con el dispositivo girado.
* **Importación/Exportación SAF**: Empaqueta y comparte paquetes independientes `.htrans` y `.htrans.zip` entre dispositivos.

📖 **Aprende más en la documentación:**
* [Guía de Traductores Personalizados y Editor Visual](https://hyper-bridge.app/es/docs/customization/custom-translators/)
* [Especificación Técnica de `.htrans` y `RAW_PARAM_V2`](https://hyper-bridge.app/es/docs/advanced/translators-specification/)
* [Ajustes de la Aplicación y Comportamiento de Notificaciones](https://hyper-bridge.app/es/docs/getting-started/app-settings/)

---

#### 📱 3. Rediseño Adaptativo para Pantallas Grandes, Plegables y DeX
Construido sobre paradigmas modernos de Window Size Class para aprovechar al máximo tabletas, plegables y pantallas panorámicas:
* **Espacio de trabajo Studio adaptable en 3 columnas**: Lienzo con desplazamiento panorámico, ajustes fluidos del viewport y barras de herramientas laterales dedicadas.
* **Paneles divididos y en cascada en el Creador de Temas**: Inspecciona configuraciones de tema en un lado mientras ajustas tokens de color y componentes en el otro.
* **Experiencia de traductor en doble panel**: Navegación en cascada para una localización y pruebas de traducción aceleradas.

📖 **Aprende más en la documentación:**
* [Interfaz Adaptativa para Tabletas, Plegables y Pantallas Grandes](https://hyper-bridge.app/es/docs/getting-started/adaptive-large-screens/)

---

#### ⚡ 4. Botones de Acciones Inteligentes según el Contexto
Botones interactivos inteligentes extraídos directamente de las notificaciones entrantes:
* **Copia de OTP en un toque**: Extrae automáticamente códigos de verificación por SMS y contraseñas de un solo uso para copiar al portapapeles al instante.
* **Abrir enlaces y llamar a números**: Detecta URLs y números de teléfono en mensajes para iniciar el navegador o llamar con un solo toque.
* **Seguimiento de paquetes**: Identifica códigos de seguimiento de empresas de paquetería para consultar envíos inmediatamente.
* **Indicaciones paso a paso**: Reconoce enlaces de mapas compartidos y direcciones físicas para iniciar la navegación de rutas al instante.
* **Selector de exclusión de apps Material 3 Expressive**: Filtra y añade aplicaciones a listas blancas o negras con controles de búsqueda.

📖 **Aprende más en la documentación:**
* [Guía de Acciones Inteligentes en Contexto](https://hyper-bridge.app/es/docs/features/smart-actions/)
* [Contribución de Idiomas y Patrones para Acciones Inteligentes](https://hyper-bridge.app/es/docs/contributing/smart-actions-languages/)

---

#### 🏝️ 5. Nuevas Islas del Sistema y Telemetría
Integración nativa ampliada para funciones centrales del dispositivo sin requerir root:
* **Isla de Indicadores de Privacidad**: Indicadores en vivo en la isla para el uso activo de micrófono y cámara, con estilos personalizables (iconos de sensores frente a puntos de color minimalistas), texto de estado opcional para una píldora ultracompacta y vista previa en tiempo real.
* **Isla de Estado de Carga del Sistema**: Isla en tiempo real con diseños configurables, previsualización en vivo, modo de visualización de velocidad de carga, cálculo de vatios para baterías de doble celda y estimación de tiempo de carga específica para dispositivos Xiaomi.
* **Controles de Grabación de Pantalla**: Conexión IPC directa con la Grabadora de Pantalla de Xiaomi (`com.miui.screenrecorder`) para pausar, reanudar y detener grabaciones desde la isla, con banner de previsualización al guardar.
* **Conectividad VPN**: Observador de red del sistema que registra duración en vivo, banderas de países, desconexión en un toque, orden de prioridad de proveedores y compatibilidad con el adaptador Cloudflare WARP.
* **Depuración USB e Inalámbrica**: Isla de estado automática que indica sesiones activas de depuración ADB.
* **Actualizaciones del Sistema**: Integración nativa con la Super Island para monitorizar el progreso de descarga e instalación de actualizaciones del sistema Xiaomi.

📖 **Aprende más en la documentación:**
* [Guía de Aplicaciones del Sistema e Islas de Telemetría](https://hyper-bridge.app/es/docs/features/system-apps/)
* [Descripción General de Dynamic Islands](https://hyper-bridge.app/es/docs/features/dynamic-islands/)

---

#### 🌟 6. Comunidad Showcase y Ecosistema de Temas
* **Plataforma Community Showcase**: Explora e instala creaciones de la comunidad en [hyper-bridge.app/showcase/](https://hyper-bridge.app/showcase/), con enlaces destacados dentro de la app.
* **Formato de Empaquetado `.hscheme`**: Especificación estandarizada de empaquetado de esquemas de color con validación estricta para compartir con total fiabilidad.
* **Gestor de Temas Material 3 Expressive**: Pantalla de temas rediseñada con animaciones fluidas y compartición de archivos con nombres legibles.
* **10 Plantillas Oficiales de HyperOS**: Compón estructuras utilizando diseños oficiales de Xiaomi (seguimiento de envíos, tarjeta de embarque, transferencia de progreso, tarjeta de llamada, cápsula multimedia, etc.).
* **Pantalla de Diseños en Bento Grid**: Navegación unificada para Temas, Widgets de Isla, Diseños Personalizados y Traductores Inteligentes.

📖 **Aprende más en la documentación:**
* [Descripción General del Centro de Diseño](https://hyper-bridge.app/es/docs/customization/design-hub/)
* [Diseños Personalizados y Plantillas Oficiales de HyperOS](https://hyper-bridge.app/es/docs/features/custom-designs/)
* [Creador de Temas y Esquemas de Color](https://hyper-bridge.app/es/docs/customization/theme-creator/)
* [Especificación de Empaquetado de Temas `.hscheme`](https://hyper-bridge.app/es/docs/advanced/theme-packaging-spec/)
* [Guía de Community Showcase](https://hyper-bridge.app/es/docs/customization/community-showcase/) y [Cómo Enviar Creaciones](https://hyper-bridge.app/es/docs/contributing/showcase-submission/)

---

#### ⚡ 7. Rendimiento y Motor de Notificaciones 2.0
* **Despacho en memoria con latencia cero**: La lectura de preferencias en la ruta crítica de notificaciones se trasladó a StateFlows en caché, eliminando cuellos de botella de E/S en SQLite/DataStore.
* **Control de generaciones y registro de expiración**: `SourceProcessingGeneration` y `ExpiredIslandRegistry` eliminan condiciones de carrera, islas fantasma y parpadeos.
* **Fiabilidad en mensajería, panel y desbloqueo**: El seguimiento de familias de presentación resuelve ráfagas de chats grupales ("chat storms") en WhatsApp, Telegram y Signal, corrigiendo la duplicación en el panel, la falta de acciones de descartar/responder, el parpadeo al desbloquear con múltiples mensajes pendientes y la duplicación de notificaciones cuando una isla no puede dibujarse.
* **Avatares AndroidX `MessagingStyle`**: Las fotos de perfil se muestran nítidas sin ser teñidas por los colores del tema del sistema.
* **Contadores multimedia monoespaciados y sincronización de búsqueda**: Integración del atributo nativo `sameWidthDigitInfo` de HyperOS en la Big Island para evitar saltos visuales y redimensionamientos durante la reproducción, junto con una sincronización precisa al avanzar o retroceder en las pistas.
* **Ciclos de vida de llamadas y navegación**: Clasifica estados de llamada Entrante, En curso, En espera y Finalizando con coincidencia de palabras completas para silenciar/reactivar, finaliza limpiamente las islas de llamada cuando se reescriben a finalizadas/perdidas, y extiende los tiempos de vida de las islas de llamadas y navegación más allá del límite de 1 hora de HyperOS.
* **Isla permanente y precisión en progresos**: Cede momentáneamente ante notificaciones de enfoque nativas antes de restaurarse suavemente, se mantiene visible mientras se reproduce contenido multimedia y evita que los porcentajes de descuento o notificaciones persistentes del navegador activen falsamente barras de progreso de descarga.
* **Compatibilidad con HyperOS 4 Beta**: Garantiza la visibilidad de la isla asegurando la aplicación explícita del parámetro `dismissible: false`.
* **Apertura directa de apps**: Las cápsulas de mensajería abren las aplicaciones de destino mediante intents de actividad directos, eliminando retardos por trampolines.

📖 **Aprende más en la documentación:**
* [Configuración de la Isla Permanente](https://hyper-bridge.app/es/docs/features/permanent-island/)
* [Respuesta Rápida e Islas de Mensajería](https://hyper-bridge.app/es/docs/features/inline-reply/)
* [Diagnóstico y Registro de Eventos de Notificación](https://hyper-bridge.app/es/docs/troubleshooting/diagnostics/)
* [Portal Completo de Documentación de HyperBridge](https://hyper-bridge.app/es/docs/)

---

### 📋 Qué ha cambiado a lo largo del hito 0.6.0

* l10n: Update Korean translation by @alexkoala in [#276](https://github.com/D4vidDf/HyperBridge/pull/276)
* feat(i18n): add comprehensive Arabic language translation by @solom185 in [#280](https://github.com/D4vidDf/HyperBridge/pull/280)
* chore: bump version to 0.6.0-dev1 and migrate changelogs to web documentation by @D4vidDf in [#281](https://github.com/D4vidDf/HyperBridge/pull/281)
* Epic/283: integrate features and enhancements from sykeptical fork into hyper bridge v060 by @D4vidDf in [#300](https://github.com/D4vidDf/HyperBridge/pull/300)
* Feature/app config screen by @D4vidDf in [#301](https://github.com/D4vidDf/HyperBridge/pull/301)
* feat: Smart Action buttons — OTP copy, open link, dial, track parcel (#270) by @noelpatata2 in [#303](https://github.com/D4vidDf/HyperBridge/pull/303)
* fix: permanent island no longer stays hidden behind long-lived media/focus notifications (#255) by @noelpatata2 in [#304](https://github.com/D4vidDf/HyperBridge/pull/304)
* feat(diagnostics): record silent drops, new islands and system removals by @noelpatata2 in [#308](https://github.com/D4vidDf/HyperBridge/pull/308)
* fix(i18n): restore broken special characters across translations (#309) by @D4vidDf in [#311](https://github.com/D4vidDf/HyperBridge/pull/311)
* fix: island TTL for message/standard islands now follows Auto-hide (#278) by @D4vidDf in [#312](https://github.com/D4vidDf/HyperBridge/pull/312)
* update dev branch by @D4vidDf in [#313](https://github.com/D4vidDf/HyperBridge/pull/313)
* feat(settings): add System Islands & Enhancements credit and update Spanish localizations by @D4vidDf in [#314](https://github.com/D4vidDf/HyperBridge/pull/314)
* refactor(ui): overhaul settings screens layout, navigation customization, and smart action app picker by @D4vidDf in [#315](https://github.com/D4vidDf/HyperBridge/pull/315)
* feat(smart-actions): Directions button for shared map links (#270) by @noelpatata2 in [#316](https://github.com/D4vidDf/HyperBridge/pull/316)
* feat(ui): introduce `FeaturedNotificationWarningBanner` and move warning UI to `ActiveAppsPage` by @D4vidDf in [#317](https://github.com/D4vidDf/HyperBridge/pull/317)
* feat(smart-actions): Directions button for street addresses (#270) by @noelpatata2 in [#318](https://github.com/D4vidDf/HyperBridge/pull/318)
* ci: add GitHub Actions workflow for PR test gating and debug APK artifact (#349) by @D4vidDf in [#352](https://github.com/D4vidDf/HyperBridge/pull/352)
* feat(translators): Custom Translators Framework (.htrans), Visual Editor, Dynamic Engine, Theme Bundling & SAF Sharing (#271) by @D4vidDf in [#353](https://github.com/D4vidDf/HyperBridge/pull/353)
* feat: add system update island integration and customization settings by @D4vidDf in [#365](https://github.com/D4vidDf/HyperBridge/pull/365)
* fix: message island tap opens the app again on Android 15+ (#359) by @noelpatata in [#366](https://github.com/D4vidDf/HyperBridge/pull/366)
* fix: only group bridged islands on Android 16+, where force grouping exists (#358) by @noelpatata in [#368](https://github.com/D4vidDf/HyperBridge/pull/368)
* feat: add RAW_PARAM_V2 presentation mode with custom variables and actions by @D4vidDf in [#369](https://github.com/D4vidDf/HyperBridge/pull/369)
* fix: drop the island group summary once no island is left (#372) by @noelpatata in [#373](https://github.com/D4vidDf/HyperBridge/pull/373)
* fix: message island tap opens the app through an activity, not a broadcast trampoline (#371, #382) by @noelpatata in [#386](https://github.com/D4vidDf/HyperBridge/pull/386)
* feat(design): Visual Island Template Composer with 10 official HyperOS templates, Design Hub Bento Grid & Design Manager (#272, #327, #383, #385) by @D4vidDf in [#390](https://github.com/D4vidDf/HyperBridge/pull/390)
* fix: ensure small and big island visibility on HyperOS 4 Beta by setting dismissible to false by @D4vidDf in [#393](https://github.com/D4vidDf/HyperBridge/pull/393)
* refactor(strings): optimize string resources for Crowdin quota and streamline documentation guides by @D4vidDf in [#399](https://github.com/D4vidDf/HyperBridge/pull/399)
* fix(messaging): support AndroidX MessagingStyle avatars and prevent photo tinting (#395) by @D4vidDf in [#406](https://github.com/D4vidDf/HyperBridge/pull/406)
* fix(call): match mute/unmute keywords as whole words by @noelpatata in [#408](https://github.com/D4vidDf/HyperBridge/pull/408)
* PR: KWGT-Style Micro-Widgets Studio & Spatial Island Builder (#273, Phase 5) by @D4vidDf in [#411](https://github.com/D4vidDf/HyperBridge/pull/411)
* fix(progress): a discount percentage is not download progress (#408 follow-up) by @noelpatata in [#412](https://github.com/D4vidDf/HyperBridge/pull/412)
* feat: custom design translator persistence, file association import modals, and full backup support for translators/designs by @D4vidDf in [#413](https://github.com/D4vidDf/HyperBridge/pull/413)
* fix: decouple widget ID and assets when duplicating a custom design by @D4vidDf in [#414](https://github.com/D4vidDf/HyperBridge/pull/414)
* feat(translator): customizable compact pill media order and custom widget island styling by @D4vidDf in [#415](https://github.com/D4vidDf/HyperBridge/pull/415)
* feat(translator): add 'float only on first alert' toggle to suppress repeated heads-up pop-ups on updates by @D4vidDf in [#416](https://github.com/D4vidDf/HyperBridge/pull/416)
* chore: update SDK versions, dependencies, and Material 3 theme configuration by @D4vidDf in [#418](https://github.com/D4vidDf/HyperBridge/pull/418)
* feat(studio): update button shape selector options and add shape serialization test by @D4vidDf in [#419](https://github.com/D4vidDf/HyperBridge/pull/419)
* fix(nav): preserve navigation stack and home screen tab across configuration changes by @D4vidDf in [#420](https://github.com/D4vidDf/HyperBridge/pull/420)
* feat(system): charging status island by @noelpatata in [#424](https://github.com/D4vidDf/HyperBridge/pull/424)
* feat(charging): add customizable layout design options and live preview for charging island by @D4vidDf in [#426](https://github.com/D4vidDf/HyperBridge/pull/426)
* feat(design): link featured banner cards to showcase pages by @D4vidDf in [#427](https://github.com/D4vidDf/HyperBridge/pull/427)
* feat(design): redesign share bottom sheet with static previews, export selector, and optional linked translator by @D4vidDf in [#428](https://github.com/D4vidDf/HyperBridge/pull/428)
* feat(ui): redesign Design & Translator Manager cards with overflow menu and delete confirmation by @D4vidDf in [#429](https://github.com/D4vidDf/HyperBridge/pull/429)
* feat(system): USB and wireless debugging island by @noelpatata in [#430](https://github.com/D4vidDf/HyperBridge/pull/430)
* feat(vpn): introduce VPN Island customization screen, detection modes by @D4vidDf in [#431](https://github.com/D4vidDf/HyperBridge/pull/431)
* refactor(island): remove custom micro-widget binding and source management from permanent island by @D4vidDf in [#432](https://github.com/D4vidDf/HyperBridge/pull/432)
* feat(translator): add show on lock screen behavior override and dynamic property switching by @D4vidDf in [#433](https://github.com/D4vidDf/HyperBridge/pull/433)
* feat(packaging): introduce .hscheme format and standardize package file validation by @D4vidDf in [#443](https://github.com/D4vidDf/HyperBridge/pull/443)
* feat(studio): support custom font imports and revamp palette and font family pickers by @D4vidDf in [#446](https://github.com/D4vidDf/HyperBridge/pull/446)
* feat(widget): render custom fonts to bitmap, support button typefaces, and improve font resolution by @D4vidDf in [#447](https://github.com/D4vidDf/HyperBridge/pull/447)
* feat(charging): introduce charging speed display mode, dual-cell wattage support, and Xiaomi charge time estimation by @D4vidDf in [#448](https://github.com/D4vidDf/HyperBridge/pull/448)
* feat(design): enable custom design creation via Widget Studio from add design flow by @D4vidDf in [#449](https://github.com/D4vidDf/HyperBridge/pull/449)
* feat(studio): add transparent background support and per-container color scheme overrides by @D4vidDf in [#451](https://github.com/D4vidDf/HyperBridge/pull/451)
* feat(widget): support picture backgrounds on root canvas and improve notification visual resolution by @D4vidDf in [#452](https://github.com/D4vidDf/HyperBridge/pull/452)
* feat: adaptive UI foundation for tablets, foldables, and landscape screens (Part 1) by @D4vidDf in [#453](https://github.com/D4vidDf/HyperBridge/pull/453)
* feat(theme): modernize Theme Manager with Material 3 Expressive list items and named file sharing by @D4vidDf in [#454](https://github.com/D4vidDf/HyperBridge/pull/454)
* feat(theme): adaptive split-pane and cascading panes UI for Theme Creator on tablets and foldables by @D4vidDf in [#455](https://github.com/D4vidDf/HyperBridge/pull/455)
* feat(studio): introduce adaptive 3-column layout, canvas panning, and fluid viewport adjustments by @D4vidDf in [#456](https://github.com/D4vidDf/HyperBridge/pull/456)
* feat(studio): introduce preview placeholder customization, live preview rendering, and package bundling by @D4vidDf in [#457](https://github.com/D4vidDf/HyperBridge/pull/457)
* refactor(studio): extract ImageConfigSelectorCard for image source and configuration by @D4vidDf in [#458](https://github.com/D4vidDf/HyperBridge/pull/458)
* feat(translator): introduce adaptive split-pane layout and cascading navigation in translator editor by @D4vidDf in [#460](https://github.com/D4vidDf/HyperBridge/pull/460)
* feat(translator): introduce granular pill slot customization, contextual right designs, and media counter modes by @D4vidDf in [#463](https://github.com/D4vidDf/HyperBridge/pull/463)
* fix(translator): restore standard and message translators to rc1 pill design by @D4vidDf in [#466](https://github.com/D4vidDf/HyperBridge/pull/466)
* docs: update README for 0.6.0 and refresh screenshots by @D4vidDf in [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* fix(translator): use sameWidthDigitInfo for media counter to prevent island resizing by @D4vidDf in [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* feat(translator): add configurable timer start mode and direction for custom translators by @D4vidDf in [#471](https://github.com/D4vidDf/HyperBridge/pull/471)
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions by @D4vidDf in [#475](https://github.com/D4vidDf/HyperBridge/pull/475)
* fix: permanent island stays hidden while a media player is playing (#445) by @noelpatata in [#476](https://github.com/D4vidDf/HyperBridge/pull/476)
* fix(progress): ongoing browser notifications are not download progress (#231) by @noelpatata in [#477](https://github.com/D4vidDf/HyperBridge/pull/477)
* feat(settings): add "Less in landscape" option to skip the heads-up popup when rotated by @noelpatata in [#478](https://github.com/D4vidDf/HyperBridge/pull/478)
* fix(privacy): keep bridge notifications off the lock screen when the source is hidden there by @noelpatata in [#479](https://github.com/D4vidDf/HyperBridge/pull/479)
* i18n(es): add Spanish translations for landscape float setting and troubleshooting by @D4vidDf in [#483](https://github.com/D4vidDf/HyperBridge/pull/483)
* release: HyperBridge v0.6.0 Stable by @D4vidDf in [#484](https://github.com/D4vidDf/HyperBridge/pull/484)
* feat(system): privacy indicators island for mic and camera in use (#481) by @noelpatata in [#486](https://github.com/D4vidDf/HyperBridge/pull/486)
* fix(call): end the call island when the app rewrites the call into a follow-up (#226) by @noelpatata in [#487](https://github.com/D4vidDf/HyperBridge/pull/487)
* fix(call,nav): call and navigation islands outlive HyperOS's 1 h default (#168) by @noelpatata in [#488](https://github.com/D4vidDf/HyperBridge/pull/488)
* fix: the bridge notification repeats the source when the island is not drawn (#485) by @noelpatata in [#489](https://github.com/D4vidDf/HyperBridge/pull/489)
* feat(privacy): add indicator style (icon vs dot) and text visibility customization options by @D4vidDf in [#491](https://github.com/D4vidDf/HyperBridge/pull/491)
* fix: resolve WhatsApp shade duplication, unlock flicker with multiple messages, and media seek counter by @D4vidDf in [#492](https://github.com/D4vidDf/HyperBridge/pull/492)

---

### 💖 Comunidad y Agradecimientos
Un sincero agradecimiento a todas las personas que contribuyeron con código, traducciones, pruebas y sugerencias durante este gran hito:
* **[Sykeptical](https://github.com/sykeptical)** por los controles IPC fundamentales para la Grabación de Pantalla, la integración de VPN y los conceptos de deduplicación de mensajería.
* **@noelpatata / @noelpatata2** por los botones de Acciones Inteligentes, la isla de Indicadores de Privacidad, la isla de depuración USB/inalámbrica, la isla de estado de carga, el modo "Menos en horizontal", la privacidad en pantalla de bloqueo y las correcciones del ciclo de vida de llamadas/navegación.
* **@alexkoala** y **@solom185** por las traducciones localizadas.
* A todas nuestras personas tester y creadoras de la Comunidad Showcase en Discord y GitHub.

**Changelog Completo**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0

---

## HyperBridge v0.6.0-rc5 🚀 — Quinta Release Candidate

### ✨ Nuevas funciones y mejoras

* **Isla de indicadores de privacidad:**
  * Se añadieron indicadores en tiempo real en la isla para el uso del micrófono y la cámara ([#481](https://github.com/D4vidDf/HyperBridge/issues/481), [#486](https://github.com/D4vidDf/HyperBridge/pull/486)).
  * **Opciones de personalización:** Elige entre iconos de sensores o puntos de color minimalistas, activa o desactiva el texto de estado para una apariencia de píldora ultracompacta y previsualiza tu configuración en tiempo real ([#491](https://github.com/D4vidDf/HyperBridge/pull/491)).
  * **Privacidad en pantalla de bloqueo:** Las notificaciones de Hyper Bridge ahora respetan estrictamente los ajustes de privacidad de la pantalla de bloqueo y ocultan el contenido sensible cuando la aplicación de origen lo hace ([#479](https://github.com/D4vidDf/HyperBridge/pull/479)).
* **Modo "Menos en horizontal":** Se añadió una opción para omitir las ventanas emergentes flotantes (heads-up) mientras el dispositivo está en orientación horizontal ([#478](https://github.com/D4vidDf/HyperBridge/pull/478)).
* **Duración extendida para llamadas y navegación:** Se añadieron extensiones de tiempo de espera para que las islas de llamadas y navegación persistan más allá del límite de cierre automático predeterminado de 1 hora de HyperOS ([#168](https://github.com/D4vidDf/HyperBridge/issues/168), [#488](https://github.com/D4vidDf/HyperBridge/pull/488)).

### 🐛 Correcciones de errores y fiabilidad

* **Mensajería y traductores personalizados:**
  * Corregida la duplicación en el panel de notificaciones y la falta de acciones de descartar/responder para WhatsApp y otros traductores personalizados ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
  * Resuelto el parpadeo al desbloquear y las notificaciones que desaparecían al desbloquear el dispositivo con múltiples mensajes pendientes ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
* **Reproducción multimedia:**
  * Corregida la desincronización del temporizador de progreso multimedia y del contador al avanzar o retroceder en pistas de audio ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
  * Corregido el problema por el cual la isla permanente permanecía oculta mientras un reproductor multimedia estaba reproduciendo activamente ([#445](https://github.com/D4vidDf/HyperBridge/issues/445), [#476](https://github.com/D4vidDf/HyperBridge/pull/476)).
* **Cierre de islas y manejo de fallbacks:**
  * Finalización limpia de las islas de llamada cuando una notificación de llamada en curso se reescribe como una notificación de llamada finalizada o perdida ([#226](https://github.com/D4vidDf/HyperBridge/issues/226), [#487](https://github.com/D4vidDf/HyperBridge/pull/487)).
  * Corregido el problema por el que las notificaciones de Hyper Bridge repetían el contenido de origen cuando HyperOS no podía dibujar la isla ([#485](https://github.com/D4vidDf/HyperBridge/issues/485), [#489](https://github.com/D4vidDf/HyperBridge/pull/489)).
  * Se evitó que las notificaciones persistentes del navegador activaran falsamente barras de progreso de descarga ([#231](https://github.com/D4vidDf/HyperBridge/issues/231), [#477](https://github.com/D4vidDf/HyperBridge/pull/477)).

### 🌐 Localización

* **Español (es):** Se añadieron y actualizaron las traducciones al español para los ajustes del modo horizontal, indicadores de privacidad y solución de problemas ([#483](https://github.com/D4vidDf/HyperBridge/pull/483)).

### ⚙️ CI y desarrollo

* Se añadió un flujo de trabajo automatizado de GitHub Actions para validación de pruebas en PRs y subida de artefactos APK de depuración ([#349](https://github.com/D4vidDf/HyperBridge/pull/349)).
* Se configuraron permisos explícitos de lectura en flujos de trabajo para resolver alertas de escaneo de código ([#475](https://github.com/D4vidDf/HyperBridge/pull/475)).

---

### What's Changed
* ci: add GitHub Actions workflow for PR test gating and debug APK arti… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/349
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/475
* fix: permanent island stays hidden while a media player is playing (#445) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/476
* fix(progress): ongoing browser notifications are not download progress (#231) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/477
* feat(settings): add "Less in landscape" option to skip the heads-up popup when rotated by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/478
* i18n(es): add Spanish translations for landscape float setting and tr… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/483
* fix: the bridge notification repeats the source when the island is not drawn (#485) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/489
* fix(call): end the call island when the app rewrites the call into a follow-up (#226) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/487
* feat(system): privacy indicators island for mic and camera in use (#481) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/486
* feat(privacy): add indicator style (icon vs dot) and text visibility customization options by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/491
* fix(privacy): keep bridge notifications off the lock screen when the source is hidden there by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/479
* fix(call,nav): call and navigation islands outlive HyperOS's 1 h default (#168) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/488
* fix: resolve WhatsApp shade duplication, unlock flicker with multiple messages, and media seek counter by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/492

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc4...v0.6.0-rc5

---

## HyperBridge v0.6.0-rc4 🚀 — Cuarta Release Candidate

¡Te damos la bienvenida a la **cuarta Release Candidate (RC4) de HyperBridge 0.6.0**! 🚀

A medida que nos acercamos al lanzamiento final de **0.6.0**, esta versión incorpora importantes mejoras en el seguimiento del tiempo multimedia y temporizadores en vivo en los Traductores Personalizados, junto con mejoras en la documentación y traducciones actualizadas en múltiples idiomas.

---

### ✨ Funciones y mejoras

* **Temporizadores y cronómetros configurables para traductores personalizados ([#468](https://github.com/D4vidDf/HyperBridge/issues/468), [#471](https://github.com/D4vidDf/HyperBridge/pull/471)):**
  * Se añadieron opciones dedicadas de configuración de temporizador en **Progreso y tiempo** y en la **Ranura derecha de la píldora compacta** cuando se selecciona `Temporizador`.
  * **Modos de referencia de inicio:** Elige entre *Automático (desde la notificación)*, *Primera detección (cronómetro / inicio de llamada)* o *Marca de tiempo de la notificación*.
  * **Dirección:** Cuenta progresiva (cronómetro de tiempo transcurrido) o cuenta regresiva (tiempo restante).
  * Ideal para llamadas de voz de Discord, sesiones de juego y notificaciones en curso que no exponen cronómetros nativos de Android. El tiempo de la sesión permanece anclado y no se reinicia con las actualizaciones de la notificación.

* **Actualizaciones de documentación y recursos ([#467](https://github.com/D4vidDf/HyperBridge/pull/467)):**
  * README actualizado con secciones detalladas para experiencias en teléfonos y diseños adaptativos en tablets y plegables.
  * Capturas de pantalla renovadas en alta resolución para la pantalla de Diseño, Widget Studio y vistas divididas de Traductores Personalizados.

* **Actualizaciones de localización:**
  * Traducciones actualizadas en alemán, chino tradicional, coreano, español, francés, húngaro, indonesio, italiano, polaco, portugués y turco.

---

### 🐛 Correcciones de errores

* **Corregido el cambio de tamaño de la isla en el contador multimedia ([#469](https://github.com/D4vidDf/HyperBridge/issues/469), [#470](https://github.com/D4vidDf/HyperBridge/pull/470)):**
  * Integrado `sameWidthDigitInfo` nativo de Xiaomi HyperOS en la isla grande para los contadores de reproducción multimedia.
  * Corregida la vibración visual y el cambio constante de tamaño de la isla causados por fuentes de ancho variable al contar el tiempo transcurrido o restante de la pista.
  * SystemUI ahora actualiza el temporizador de forma fluida en modo nativo de cuenta progresiva/regresiva durante la reproducción y muestra dígitos monoespaciados de ancho fijo cuando está en pausa.

---

### What's Changed
* `docs: update README for 0.6.0 and refresh screenshots` by @D4vidDf in [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* `fix(translator): use sameWidthDigitInfo for media counter to prevent island resizing` by @D4vidDf in [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* `feat(translator): add configurable timer start mode and direction for custom translators` by @D4vidDf in [#471](https://github.com/D4vidDf/HyperBridge/pull/471)

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc3...v0.6.0-rc4

---

## HyperBridge v0.6.0-rc3 🚀 — Tercera Release Candidate

¡Te damos la bienvenida a la **tercera Release Candidate (RC3) de HyperBridge 0.6.0**! 🚀

Mientras finalizamos el lanzamiento de **0.6.0**, nuestro enfoque sigue centrado en el pulido, la estabilidad y el respeto a los comportamientos predeterminados. Esta versión garantiza que los traductores de notificaciones integrados mantengan su diseño clásico probado, manteniendo las nuevas opciones avanzadas de personalización de la píldora estrictamente en los traductores dinámicos personalizados.

---

### 🐛 Correcciones de errores y refinamientos

* **Restauración del diseño clásico de píldora para traductores integrados ([#465](https://github.com/D4vidDf/HyperBridge/issues/465))**: 
  - Se restauró el diseño predeterminado de la píldora compacta en `StandardTranslator` y `MessageTranslator` a su disposición exacta de **0.6.0-rc1**.
  - Las configuraciones granulares de ranuras y los modos de visualización del lado derecho (como extracciones de OTP, detalles de tarjetas de embarque y modos de contador multimedia personalizados) ahora se aplican exclusivamente a las reglas dinámicas configuradas por el usuario (`DynamicTranslator` y `CustomWidgetTranslator`).

---

### What's Changed

* fix(translator): restore standard and message translators to rc1 pill design by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/466
* chore(build): bump version to 0.6.0-rc3 by @D4vidDf

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc2...v0.6.0-rc3

---

## HyperBridge v0.6.0-rc2 🚀 — Segunda Release Candidate

¡Te damos la bienvenida a la **segunda Release Candidate (RC2) de HyperBridge v0.6.0**! 🎉

A medida que nos acercamos al lanzamiento estable definitivo de **0.6.0**, nuestro enfoque de desarrollo continúa centrado estrictamente en la **estabilización, corrección de errores y refinamiento de la experiencia de usuario**. Esta segunda release candidate aborda comentarios clave de la comunidad de [#462](https://github.com/D4vidDf/HyperBridge/issues/462), incorporando una renovación completa de la personalización de la píldora compacta, extracciones contextuales inteligentes y modos de contador de reproducción multimedia.

---

### 🌟 Novedades y aspectos destacados

#### 💊 Renovación completa de la personalización de ranuras de la píldora
Toma el control total sobre lo que aparece a ambos lados de la píldora tipo isla de HyperOS:
* **Fuentes gráficas de la ranura izquierda**: Elige entre Icono de la app, Icono de notificación, Avatar del remitente, Carátula del álbum multimedia, Icono de tema personalizado u Oculto.
* **Fuentes de texto de la ranura izquierda**: Elige entre Título de notificación, Cuerpo del mensaje, Nombre del remitente, Nombre de la app, Título de pista multimedia, Artista multimedia, Plantilla personalizada (`{token}`) o Ninguno.
* **Selector categorizado de la ranura derecha**: Organizado en 4 secciones limpias en el editor:
  * 🧠 **Inteligente y contextual**: Autodetección inteligente, Código de verificación OTP, Tarjeta de embarque, Porcentaje de progreso, Temporizador.
  * 💬 **Contenido de la notificación**: Título de notificación, Cuerpo del mensaje, Nombre del remitente, Contador de mensajes no leídos.
  * 🎵 **Multimedia y reproducción**: Título de pista, Nombre del artista, Contador multimedia.
  * 🎨 **Personalizado y minimalista**: Texto destacado, Vacío.

#### ⏱️ Contador de reproducción multimedia: Tiempo transcurrido vs. restante
* Posibilidad de elegir tu **Modo de contador multimedia** preferido:
  * **Tiempo transcurrido** (ej. `02:45`)
  * **Tiempo restante** (ej. `-01:15`)
* Se añade el token de variable `{media.remaining}` en micro-widgets personalizados, plantillas y traductores dinámicos.
* Mejora en la extracción de la posición de reproducción para transmisiones, podcasts y pistas de audio sin metadatos de duración o con duración cero en Spotify, YouTube Music, Apple Music y más.

#### ✈️ Extracciones inteligentes para la píldora
* **Código de verificación OTP / 2FA**: Aísla automáticamente códigos de verificación de 4 a 8 dígitos de SMS y notificaciones de seguridad entrantes (`smart_action.OTP.code`).
* **Detalles de vuelo y tarjeta de embarque**: Extrae números de vuelo (ej. `IB3821`), puertas asignadas (ej. `Puerta B12`), asientos (ej. `Asiento 14A`) y hora de embarque.
* **Insignia de contador de chats no leídos**: Muestra insignias con el recuento de mensajes entrantes o no leídos (`+3`).

---

### 🐛 Correcciones de errores y mejoras

* **Corrección de ranura derecha vacía en la píldora ([#462](https://github.com/D4vidDf/HyperBridge/issues/462))**: Corregido el indicador de tipo de renderizado de texto de SystemUI de HyperOS y el fallback de título vacío que causaban que el lado derecho de la píldora se mostrara en blanco en las plantillas estándar.
* **Corrección de estado falso de "Llamada entrante" ([#462](https://github.com/D4vidDf/HyperBridge/issues/462))**: Desacoplada la presentación de la plantilla Call Kit del motor de llamadas activas para que las notificaciones regulares no activen temporizadores de llamada ni etiquetas de "Llamada entrante".
* **Corrección de contador multimedia ausente en el traductor estándar**: Las notificaciones multimedia estándar ahora resuelven y muestran correctamente los contadores en vez de dejar la ranura derecha vacía.
* **Vista previa interactiva en tiempo real**: La vista previa compacta de la píldora en el Editor de Traductores ahora refleja de inmediato el icono/texto izquierdo, la ranura derecha y los modos de contador transcurrido vs. restante.
* **Localización**: Traducciones completas en inglés y español para todas las nuevas opciones de ranura de píldora y contador multimedia.

---

### What's Changed

* feat(translator): introduce granular pill slot customization, contextual right designs, and media counter modes by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/463
* chore(build): bump version to 0.6.0-rc2 by @D4vidDf

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc1...v0.6.0-rc2

---

## HyperBridge v0.6.0-rc1 🚀 — First Release Candidate

Welcome to the **first Release Candidate (RC1) of HyperBridge v0.6.0**! 🎉

> [!IMPORTANT]
> ### 🛑 Feature Freeze & Stabilization Phase
> With **v0.6.0-rc1**, HyperBridge officially enters its final development stage before the general 0.6.0 release.
> 
> Starting now, our main focus is on **fixing remaining issues, polishing edge cases, and ensuring overall performance and stability**. All new feature additions are paused for the 0.6.0 cycle and will land in future releases after 0.6.0 is out.
> 
> Please test this build and report any remaining issues on GitHub!

---

### 📱 Highlights: Redesigned for Tablets & Foldables

This release candidate introduces a major overhaul of the large-screen experience. Instead of simply stretching mobile phone layouts, HyperBridge now natively adapts to wide viewports, foldable postures, and landscape screens:

* **Adaptive UI Foundation**: Built on modern Window Size Class paradigms to ensure responsive, layout-aware rendering across tablets, foldables, and desktop/DeX modes ([#453](https://github.com/D4vidDf/HyperBridge/pull/453)).
* **Adaptive 3-Column Widget Studio**: Full advantage is now taken of wide displays by organizing design controls into an adaptive 3-column workspace featuring canvas panning and fluid viewport adjustments ([#456](https://github.com/D4vidDf/HyperBridge/pull/456)).
* **Split-Pane & Cascading Panes in Theme Creator**: Manage and edit themes without losing context. Inspect configurations on one side while adjusting color tokens, properties, and components on the other ([#455](https://github.com/D4vidDf/HyperBridge/pull/455)).
* **Adaptive Translator Experience**: The translation editor now features a dual-pane layout with cascading navigation, making string localization significantly faster and more intuitive on larger screens ([#460](https://github.com/D4vidDf/HyperBridge/pull/460)).

---

### 🎨 Widget Studio & Typography Overhaul

* **Custom Font Imports & Typeface Rendering**: Import your own TTF/OTF custom fonts directly into Widget Studio! Custom fonts are rendered to high-res bitmaps for widgets, button typefaces are fully customizable, and font resolution across notifications has been enhanced ([#446](https://github.com/D4vidDf/HyperBridge/pull/446), [#447](https://github.com/D4vidDf/HyperBridge/pull/447)).
* **Transparent Backgrounds & Container Color Overrides**: Gain finer control over visual hierarchy with per-container theme overrides and root canvas transparent background support ([#451](https://github.com/D4vidDf/HyperBridge/pull/451)).
* **Canvas Picture Backgrounds**: Set rich image backgrounds directly on the root canvas with improved notification visual fidelity ([#452](https://github.com/D4vidDf/HyperBridge/pull/452)).
* **Live Previews & Placeholders**: Customize preview placeholders, inspect live preview rendering in real time, and export designs directly with improved package bundling ([#457](https://github.com/D4vidDf/HyperBridge/pull/457)).
* **Direct Studio Design Creation**: Create custom designs directly via Widget Studio straight from the "Add Design" flow ([#449](https://github.com/D4vidDf/HyperBridge/pull/449)).
* **Refactored Image Selector**: Streamlined image source and configuration selection with the new `ImageConfigSelectorCard` component ([#458](https://github.com/D4vidDf/HyperBridge/pull/458)).

---

### 📦 Theme Management & `.hscheme` Packaging

* **New `.hscheme` Packaging Format**: Introduced the standardized `.hscheme` format with strict validation for dependable theme importing, exporting, and sharing ([#443](https://github.com/D4vidDf/HyperBridge/pull/443)).
* **Material 3 Expressive Theme Manager**: Redesigned Theme Manager utilizing Material 3 Expressive list items, smoother list animations, and human-friendly named file sharing ([#454](https://github.com/D4vidDf/HyperBridge/pull/454)).

---

### ⚡ Battery & Charging Improvements

* **Charging Speed Display & Dual-Cell Support**: Introduced a dedicated charging speed display mode, accurate wattage calculation for dual-cell batteries, and vendor-specific charge time estimation for Xiaomi/HyperOS devices ([#448](https://github.com/D4vidDf/HyperBridge/pull/448)).

---

### What's Changed
* feat(packaging): introduce .hscheme format and standardize package file validation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/443
* feat(studio): support custom font imports and revamp palette and font family pickers by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/446
* feat(widget): render custom fonts to bitmap, support button typefaces, and improve font resolution by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/447
* feat(charging): introduce charging speed display mode, dual-cell wattage support, and Xiaomi charge time estimation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/448
* feat(design): enable custom design creation via Widget Studio from add design flow by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/449
* feat(studio): add transparent background support and per-container color scheme overrides by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/451
* feat(widget): support picture backgrounds on root canvas and improve notification visual resolution by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/452
* feat: adaptive UI foundation for tablets, foldables, and landscape screens (Part 1) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/453
* feat(theme): modernize Theme Manager with Material 3 Expressive list items and named file sharing by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/454
* feat(theme): adaptive split-pane and cascading panes UI for Theme Creator on tablets and foldables by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/455
* feat(studio): introduce adaptive 3-column layout, canvas panning, and… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/456
* feat(studio): introduce preview placeholder customization, live preview rendering, and package bundling by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/457
* refactor(studio): extract ImageConfigSelectorCard for image source an… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/458
* feat(translator): introduce adaptive split-pane layout and cascading navigation in translator editor by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/460

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta5...v0.6.0-rc1

---

## HyperBridge v0.6.0-beta5 🚀

### 🌟 New: Community Showcase is Live!

We're excited to announce the launch of our new **[Official Community Showcase](https://hyper-bridge.app/showcase/)**! 

Users will soon be able to share their own custom creations directly with the community. To start off, **4 custom color schemes** are currently available to explore and download, with many more designs, templates, and presets rolling out over time.

> [!NOTE]
> The Showcase platform is brand new and in active development, so you might run into occasional rough edges or issues. If you notice any bugs or have suggestions, please feel free to report them on our [GitHub Issues](https://github.com/D4vidDf/HyperBridge-site/issues) or Discord!

---

### 🚀 Highlights & Features

- **⚡ Charging Island & Customization**: Added an interactive system Charging Status Island with customizable layout designs and real-time previews in settings (#424, #426).
- **🛠️ USB & Wireless Debugging Island**: Introduced an automatic island indicating active USB or wireless ADB debugging sessions (#430).
- **🔒 VPN Island Customization**: Full customization screen for the VPN Island, supporting multiple detection modes, provider priority sorting, and Cloudflare WARP adapter support (#431).
- **📱 Lock Screen Support for Custom Translators**: Added a "Show on lock screen" toggle in custom translator behavior settings. Dynamically manages `islandProperty` (0 while locked, 1 upon unlock) so islands display on the keyguard and dismiss/timeout properly once unlocked (#433).
- **🎨 Design & Translator Manager Overhaul**: Redesigned cards with clean overflow menus and delete confirmations, plus an upgraded share bottom sheet with static previews and export selectors (#428, #429).
- **🔗 Showcase Integration**: Featured banner cards in the app now link directly to their respective showcase pages (#427).
- **🧹 Island Architecture Cleanup**: Decoupled custom micro-widget bindings and source management from the permanent island (#432).

---

### What's Changed
* feat(system): charging status island by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/424
* feat(charging): add customizable layout design options and live preview for charging island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/426
* feat(design): link featured banner cards to showcase pages by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/427
* feat(design): redesign share bottom sheet with static previews, export selector, and optional linked translator by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/428
* feat(ui): redesign Design & Translator Manager cards with overflow menu and delete confirmation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/429
* feat(system): USB and wireless debugging island by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/430
* feat(vpn): introduce VPN Island customization screen, detection modes… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/431
* refactor(island): remove custom micro-widget binding and source management from permanent island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/432
* feat(translator): add show on lock screen behavior override and dynamic property switching by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/433

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta4...v0.6.0-beta5

---

## HyperBridge v0.6.0-beta4 🚀

Welcome to **v0.6.0-beta4**! This release introduces the all-new **Studio Design** & Spatial Island Builder, completing our initial development roadmap for 0.6.0 ([#268](https://github.com/D4vidDf/HyperBridge/issues/268)), alongside translator persistence, navigation state preservation, and critical fixes for messaging, calls, and progress tracking.

---

### 🎨 Spotlight: Studio Design & Micro-Widgets

With Beta 4, HyperBridge evolves beyond fixed notification layouts. The new **Design Hub & Studio Design** empowers you to visually construct, style, and bind completely custom micro-widgets that render directly inside your Dynamic Island as rich native views.

#### 🧱 Building Blocks: The Hierarchical Node System
The Studio features a layer-based tree editor inspired by KWGT and modern UI builders. You can arrange, nest, lock, and style a wide variety of specialized **Node Types**:

* **Layout Containers (`Row`, `Column`, `Box`):**  
  Structure complex layouts with responsive spacing, alignments, and nesting. Group elements together to build balanced, multi-column or stacked widget cards.
* **Text Nodes:**  
  Display static labels or bind dynamic notification tokens (e.g., `{notif.title}`, `{notif.text}`, `{device.battery}`). Includes full control over typography, font families, sizing modes (fixed, fit-width, fit-box), auto-scrolling marquee for long titles, drop shadows, and blend modes.
* **Button Nodes:**  
  Turn your island into an interactive control center. Buttons can trigger:
  * **Notification Actions:** Trigger action buttons directly from the notification (e.g., Archive, Mark as Read, Accept).
  * **Interactive Triggers:** Quick inline reply, app launching, or custom deep links.
  * **Smart Actions:** One-tap OTP copying, map navigation, or web shortcuts.
  * **Media Controls:** Play/pause, next, and previous track controls.
  * **Styling & Overrides:** Customize shapes (rounded rect, pill, circle, squircle), icons, sub-icons, borders, and set **conditional state overrides** (e.g., automatically swap between Play and Pause icons when media state changes).
* **Image Nodes:**  
  Display notification large icons, app icons, media album artwork, or custom imported assets with border radii and color tinting options.
* **Progress Nodes:**  
  Visualize live progress (downloads, timers, media playback, battery level) with configurable tracks, linear fills, multi-color gradient thresholds, and optional thumb indicators.
* **Shape Nodes:**  
  Add backgrounds, dividing lines, accent pills, and decorative containers with custom corner radiuses, strokes, and solid/gradient fills.

#### 🏝️ Powering Custom Views on the Island
* **Native Island Rendering:**  
  Your custom widget documents are compiled directly into native Android views (`RemoteViews`) and presented dynamically within the HyperIsland overlay.
* **Spatial Size Adaptation:**  
  Design and preview custom layouts across all island configurations: **Small**, **Medium**, **Large**, **Extra-Large**, and **Snapshot**.
* **Conditional Visibility (`showIf`):**  
  Nodes can react intelligently to notification payload data. You can set rules to display certain nodes only when specific conditions are met (e.g., *"only show this button if the notification has an inline reply"*, *"only show progress when a download is active"*, or *"hide icon if empty"*).
* **Live Scenario Switcher:**  
  Preview and stress-test your design right inside the Studio against simulated real-world scenarios—including live audio playback, OTP messages, active downloads, and incoming calls.
* **Translator Integration & Persistence:**  
  Pair your custom widget documents with custom notification translators, configure compact pill media ordering, and save or duplicate designs with decoupled assets.
* **Shareable Import / Export & Full Backups:**  
  Import and export designs via `.hwidget` files, complete with file-association import modals and full system backup support.

📖 **Learn More & Read the Guide:**  
Find detailed walkthroughs, variable cheat sheets, and tutorials in the official documentation:  
👉 **[Custom Widget Studio Documentation](https://hyper-bridge.app/docs/customization/custom-widget-studio/)**

> ⚠️ **Early Development & Roadmap Notice:**  
> This milestone completes the initial feature development roadmap for **HyperBridge 0.6.0** ([#268](https://github.com/D4vidDf/HyperBridge/issues/268)). However, **Studio Design is in an early development phase**—minor errors, layout quirks, and unexpected scenarios may still occur.  
> Completing the initial roadmap does **not** mean 0.6.0 is ready for stable release yet. We are entering an extensive testing and refinement phase to address edge cases, optimize performance, and fine-tune customization across various device form factors.

---

### 🚀 Translator & Notification Enhancements
- **Custom Widget Island Styling:** Translators can now bind directly to custom widget documents and adjust compact pill media ordering per application.
- **Float Only on First Alert:** Added a dedicated toggle in translator settings to suppress repeated heads-up pop-ups when notifications frequently refresh their progress or contents.
- **AndroidX MessagingStyle Avatars:** Full support for `MessagingStyle` contact profile avatars on messaging islands, fixing an issue where user avatar pictures were incorrectly tinted with system theme colors.
- **Whole-Word Call Matching:** Refined call keyword classification so mute and unmute keywords are matched strictly as whole words, avoiding false-positive triggers on similar text.
- **Discount Keyword Progress Filter:** Added keyword filtering to prevent e-commerce promotional discount percentages from being falsely categorized as active download progress.

---

### 🛠️ Fixes & Improvements
- **Navigation & Screen State Retention:** Fixed an issue where rotating the device or switching between Light and Dark mode would wipe the navigation backstack and kick the user back to the Home Active apps tab. The navigation stack, current screen, and active tab (`Active`, `Library`, `Design`) are now properly preserved across configuration changes.
- **Material 3 & Dependency Updates:** Updated core SDK versions, dependencies, and Material 3 theme configurations for improved system compatibility and smoother UI rendering.

---

### What's Changed
* fix(messaging): support AndroidX MessagingStyle avatars and prevent photo tinting (#395) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/406
* PR: KWGT-Style Micro-Widgets Studio & Spatial Island Builder (#273, Phase 5) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/411
* fix(call): match mute/unmute keywords as whole words by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/408
* feat: custom design translator persistence, file association import modals, and full backup support for translators/designs by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/413
* fix: decouple widget ID and assets when duplicating a custom design by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/414
* feat(translator): customizable compact pill media order and custom widget island styling by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/415
* feat(translator): add 'float only on first alert' toggle to suppress repeated heads-up pop-ups on updates by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/416
* chore: update SDK versions, dependencies, and Material 3 theme configuration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/418
* fix(progress): a discount percentage is not download progress (#408 follow-up) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/412
* feat(studio): update button shape selector options and add shape serialization test by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/419
* fix(nav): preserve navigation stack and home screen tab across configuration changes by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/420

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta3...v0.6.0-beta4

---

## HyperBridge v0.6.0-beta3 🚀

Welcome to **v0.6.0-beta3**! This release introduces the all-new **Design Hub** with a Bento Grid layout, a visual **Island Template Composer** supporting all 10 official Xiaomi HyperOS island layouts, critical fixes for Xiaomi HyperOS 4 Beta compatibility, and a streamlined documentation section.

---

### 🎨 Visual Island Template Composer & New Design Hub
- **Redesigned Design Screen:** A modern Bento Grid interface that puts Themes, Island Widgets, Custom Designs, and Smart Translators at your fingertips.
- **10 Official HyperOS Island Templates:** Compose rich Dynamic Island layouts directly within the app using official templates—ranging from delivery tracking, boarding passes, progress transfers, and call cards to media capsules.
- **Visual Design Manager:** Easily filter, inspect, preview, and toggle active custom designs per app or system-wide.
- 📖 **Learn more in the docs:**
  - [Customization Overview](https://hyper-bridge.app/docs/customization/)
  - [Design Hub Guide](https://hyper-bridge.app/docs/customization/design-hub/)
  - [Custom Designs & Templates](https://hyper-bridge.app/docs/customization/custom-designs/)
  - [Theme Creator](https://hyper-bridge.app/docs/customization/theme-creator/)
  - [Widgets Guide](https://hyper-bridge.app/docs/customization/widgets-guide/)

> ⚠️ **Note on the Featured Section:**  
> The **Featured** section on the Design screen is currently a work in progress (preview placeholders). In the stable **HyperBridge 0.6.0** final release, this carousel will directly connect to the official website and community hub, allowing users to discover, browse, download, and install community themes, custom designs, and smart translators with a single tap.

---

### 🚀 Streamlined Guides & Direct Documentation Access
- In-app help sheets and guide links have been consolidated into clean, direct section cards pointing straight to official, up-to-date online guides:
  - 🎨 **[Customization](https://hyper-bridge.app/docs/customization/):** Themes, templates, custom translators, and island widgets.
  - ⚡ **[Features](https://hyper-bridge.app/docs/features/):** System apps integration (Timer, Recorder, Screen Recording), Smart Actions, Inline Reply, and Permanent Island.
  - 🛠️ **[Advanced](https://hyper-bridge.app/docs/advanced/):** Shizuku override, troubleshooting, diagnostics, and power-user configurations.
  - 🧩 **[Custom Translators Specification](https://hyper-bridge.app/docs/customization/custom-translators/):** Build regex and condition-based interceptors for any notification.

---

### 🛠️ Fixes & Improvements
- **HyperOS 4 Beta Compatibility:** Fixed an issue where standard and messaging notification islands were skipped by the system on HyperOS 4 Beta by ensuring the `dismissible` island parameter is explicitly set to `false`.
- **Direct App Launching from Messaging Islands:** Tapping on message island capsules now opens the target application reliably via a direct activity intent rather than an intermediate broadcast trampoline.
- **String Quota & Performance Optimization:** Massive reduction and deduplication of app string resources to keep Crowdin hosted translations within limits, while keeping guides richer and always current on the website.

---

### What's Changed
* fix: message island tap opens the app through an activity, not a broadcast trampoline (#371, #382) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/386
* fix: ensure small and big island visibility on HyperOS 4 Beta by setting dismissible to false by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/393
* feat(design): Visual Island Template Composer with 10 official HyperOS templates, Design Hub Bento Grid & Design Manager (#272, #327, #383, #385) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/390
* refactor(strings): optimize string resources for Crowdin quota and streamline documentation guides by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/399

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta2...v0.6.0-beta3

---
## HyperBridge v0.6.0-beta1 🚀

Welcome to **HyperBridge v0.6.0-beta1**! This milestone release marks the arrival of the all-new **Custom Translators Framework (`.htrans`)**, powerful **RAW_PARAM_V2 presentation modes**, built-in **Visual Translator Editor**, **System Update Islands**, and key stability fixes for Android 15 & 16.

---

{{< alert icon="triangle-exclamation" >}}
### ⚠️ Beta Notice: Custom Translators & Full Engine Rework
This release includes a **complete architectural rework of our translation engine** and the very first public implementation of the Custom Translators system. 

Because this is a major transition:
- Some advanced features, custom edge-case layouts, or specific token interpolations may still behave unexpectedly or contain bugs.
- Certain legacy behaviors or templates may require minor adjustments.

**We need your feedback!** If you encounter any bugs, crashes, broken presentations, or missing features, please let us know by [opening a GitHub Issue](https://github.com/D4vidDf/HyperBridge/issues/new/choose) or posting in our [Discussions](https://github.com/D4vidDf/HyperBridge/discussions). Your reports directly help us stabilize the engine for the final 0.6.0 release.
{{< /alert >}}

---

### 🌟 Highlights & Major Features

#### 🧩 Custom Translators Framework (`.htrans`)
Take total control over how any app's notifications render on Xiaomi HyperOS Super Island. Define custom matching rules, regex extractions, variable tokens, dynamic actions, and theme bindings without waiting for app updates.
- **Import, Export & Share**: Seamlessly package `.htrans` or `.htrans.zip` packages with embedded artwork and share them across devices via Storage Access Framework (SAF).
- **Built-in Visual Editor**: Build and test translators directly inside the HyperBridge app.

📖 **Learn more in our documentation:**
- [Custom Translators Overview](https://hyper-bridge.app/docs/customization/custom-translators/)
- [Translators Specification & Schema Reference](https://hyper-bridge.app/docs/advanced/translators-specification/)
- [Theme Creator & Bundling Guide](https://hyper-bridge.app/docs/customization/theme-creator/)

---

#### ⚡ Advanced Custom Translations: `RAW_PARAM_V2` Mode
For advanced creators, the new `RAW_PARAM_V2` presentation mode lets you bypass standard layout constraints and write pure HyperOS Super Island JSON contracts with dynamic token interpolation (`{notif.title}`, `{media.artist}`, `{var.custom}`, `{pic.key}`).
- **Dynamic Elements**: Full support for `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo`, and `bgInfo` (color & picture background).
- **Dual Island Layouts**: Full custom configurations for both `smallIslandArea` and `bigIslandArea` (`imageTextInfoLeft` / `imageTextInfoRight`).
- **Dynamic Variables & Actions**: Extract progress percentages, live timestamps (`startText`/`endText`), and map custom intents or smart actions on the fly.

🔗 **Official Xiaomi Specifications & Guides:**
- [Official Xiaomi HyperOS Focus Notification & Island Parameters Guide](https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2131)
- [Official Xiaomi Super Island Template Library Specification (PDF)](https://mag-admin.cnbj1.mi-fds.com/mag-admin/island/%E5%B0%8F%E7%B1%B3%E8%B6%85%E7%BA%A7%E5%B2%9B%E6%A8%A1%E6%9D%BF%E5%BA%9320260129.pdf?GalaxyAccessKeyId=5151729087601&Expires=9223372036854775807&Signature=BAXCOHXbEjDgaKSfEnU3UScw4KQ%3D)

---

#### 🔄 System Update Island Integration
HyperBridge now brings a native-like experience to Xiaomi System Updates:
- Track download and install progress directly on the Super Island.
- Dedicated customization and timeout settings within the app.

---

### 🐛 Fixes & Improvements

- **Android 15+ Message Interaction**: Fixed an issue where tapping a messaging island did not open the target application.
- **Android 16+ Island Grouping**: Fixed force-grouping behavior so bridged islands are only grouped where Android 16+ grouping APIs exist.
- **Summary Island Clean-up**: Fixed an issue where the island group summary lingered after all individual islands were dismissed.
- **CI / Quality Gating**: Added GitHub Actions workflow for automated PR test verification and APK artifact generation.

---

### 📋 What's Changed

* ci: add GitHub Actions workflow for PR test gating and debug APK artifact (#349) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/352
* feat: add system update island integration and customization settings by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/365
* fix: only group bridged islands on Android 16+, where force grouping exists (#358) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/368
* feat(translators): Custom Translators Framework (.htrans), Visual Editor, Dynamic Engine, Theme Bundling & SAF Sharing (#271) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/353
* feat: add RAW_PARAM_V2 presentation mode with custom variables and actions by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/369
* fix: message island tap opens the app again on Android 15+ (#359) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/366
* fix: drop the island group summary once no island is left (#372) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/373

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-dev4...v0.6.0-beta1

---

## HyperBridge v0.6.0-dev2 🚀

Hyper Bridge **v0.6.0-dev2** is the second development release of the v0.6.0 cycle!

This milestone introduces contextual **Smart Action Buttons** (one-tap OTP copy, URL opening, dialing, parcel tracking, and directions), resolves critical permanent island yielding and auto-hide TTL behaviors, enhances the real-time **Diagnostics engine**, overhauls settings navigation and M3 Expressive UI layouts, repairs multi-language character encodings, and brings a redesigned **Featured Notification Warning Banner**.

---

### ⚡ Context-Aware Smart Action Buttons

* **One-Tap OTP Copy**: Automatically detects one-time passwords and SMS verification codes from incoming message notifications and renders a dedicated copy button directly on the island.
* **Open Links & Dial Numbers**: Intelligent pattern detection extracts URLs and telephone numbers from notification bodies, letting you open links or start phone calls with a single tap.
* **Track Parcels**: Automatically recognizes carrier package tracking numbers and enables instant shipment lookups.
* **Turn-by-Turn Directions**: Identifies shared map links (Google Maps, etc.) and street addresses in message text, offering an immediate **Directions** action button.
* **M3 Expressive App Exclusion Picker**: Choose exactly which apps should or shouldn't generate Smart Actions via a redesigned Material 3 Expressive bottom sheet with instant search and filter controls.

#### ⚙️ How to Enable Smart Actions
* **Globally**: Navigate to **Settings** → **Global Settings** → toggle **Smart Actions** on.
* **Per-App**: Open any application in the app list (Active Apps or Library) → **Island Behavior** → customize or override Smart Action buttons specifically for that app.

---

### 🏝️ Island Lifecycle & Timing Fixes

* **Permanent Island Yielding Overhaul**: Fixed an issue where the Permanent Island remained hidden indefinitely behind long-lived native focus or media notifications ([#255](https://github.com/D4vidDf/HyperBridge/issues/255)). It now yields to native islands only momentarily on new events before gracefully restoring.
* **Accurate Auto-Hide TTL**: Message and standard islands now strictly honor the user-configured Auto-Hide timeout (TTL) ([#278](https://github.com/D4vidDf/HyperBridge/issues/278)), ensuring stale islands dismiss reliably and never remain stuck on screen.

---

### 🩺 Enhanced Diagnostics & Observability

* **Silent Drop Tracking**: The Diagnostics event feed now records silent drops along with exact classification reasons (e.g. blocked keywords, DND, group summaries, or rate limits).
* **System Removals & Spawns**: Real-time event auditing for island additions, updates, and dismissals, giving users and developers clear transparency into notification pipeline decisions.

---

### 🎨 Settings Refinement & Material 3 Expressive UI

* **Streamlined Settings Hierarchy**: Global Settings is now front-and-center as the primary entry point, with descriptive subtitles outlining island behavior, engine selection, inline replies, and smart actions.
* **Guides & Help Reorganization**: Moved system setup and permission walkthroughs into a consolidated "Guides and help" section for cleaner navigation.
* **Redesigned Featured Notification Banner**: Replaced intrusive dialogs/banners with an expressive `FeaturedNotificationWarningBanner` located cleanly beneath the top app bar exclusively on the Active Apps page, complete with an expandable detail dialog.
* **Consistent Component Padding**: Standardized card margins, toggle alignments, and content-to-action spacing across all configuration subscreens.

---

### 🌍 Translations & Encoding Repairs

* **Mojibake / Character Encoding Repair**: Fixed corrupted special characters across community translations (Russian, Ukrainian, Polish, French, Hungarian, Indonesian, etc.) ([#309](https://github.com/D4vidDf/HyperBridge/issues/309)) and integrated automated sanitization tooling.
* **Spanish Localizations & Credits**: Added full Spanish translations (`values-es-rES` and `values-es-rEM`) for call stages and new settings strings, alongside community credits for System Islands & Enhancements.

---

### What's Changed
* feat: Smart Action buttons — OTP copy, open link, dial, track parcel (#270, Phase 2) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/303
* fix: permanent island no longer stays hidden behind long-lived media/focus notifications (#255) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/304
* feat(diagnostics): record silent drops, new islands and system removals by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/308
* fix(i18n): restore broken special characters across translations and preserve community updates (#309) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/311
* fix: island TTL for message/standard islands now follows Auto-hide (#278) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/312
* update dev branch by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/313
* feat(settings): add System Islands & Enhancements credit and update Spanish localizations by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/314
* refactor(ui): overhaul settings screens layout, navigation customization, and smart action app picker by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/315
* feat(ui): introduce `FeaturedNotificationWarningBanner` and move warning UI to `ActiveAppsPage` by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/317
* feat(smart-actions): Directions button for shared map links (#270) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/316
* feat(smart-actions): Directions button for street addresses (#270) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/318

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-dev1...v0.6.0-dev2

---

## HyperBridge v0.6.0-dev1 🚀

Hyper Bridge **v0.6.0-dev1** is the first development release of the v0.6.0 cycle! 

This release introduces native system islands for Screen Recording and VPN, overhauls the core notification lifecycle for zero-latency performance, integrates messaging deduplication and call state machines, adds step-by-step floating notification setup guidance, connects to the new web documentation & changelog platform, brings brand-new dedicated **Diagnostics** and **Bug Report** screens, and completely redesigns the per-app configuration experience with dedicated subscreens and integrated Island Widget management.

---

### 📱 Redesigned App Configuration Screen & Subscreens

* **Full-Screen Workspace Migration**: Migrated away from cramped modal bottom sheets on the Active Apps and Library tabs to a dedicated full-screen `AppConfigScreen` with complete gesture and hardware back-stack support.
* **Expressive Card Grouping**: Replaced cluttered inline accordion dropdowns with 3 distinct connected card groups using variable-corner shapes inspired by the Theme Creator:
  1. *Core Behavior & Filters* (Active Notification Types, Island Behavior, Blocked Terms).
  2. *Island Widgets* (Per-app widget management).
  3. *Future Extensions* (Custom Design & Custom Translators with prominent **"COMING SOON"** badges).
* **Dedicated Subscreen Navigation**: Smooth horizontal animated transitions into dedicated subscreen containers (`SubscreenScaffold`), complete with tonal back buttons matching the `InfoScreen` design.
* **Streamlined Island Behavior**: "Use Global Defaults" is now the top-level option; tweaking any slider or toggle seamlessly converts settings into custom overrides, while re-enabling global defaults instantly clears overrides back to defaults.
* **Blocked Terms Vertical List**: Blocked keywords are now organized in clean, separate containers featuring an input box card on top and an expressive vertical list below with one-tap removal.
* **Future Extension Previews**: Added dedicated placeholder subscreens for upcoming community Custom Designs and Custom Translators with direct links to track progress on GitHub.

---

### 🧩 Unified Island Widgets Management

* **Reusable App-Filtered Widget Picker**: Clicking "Add Widget" in the app configuration screen opens the unified `WidgetPickerScreen` automatically filtered to providers from that specific application, auto-expanding its widget list and adapting the title to "Select Widget".
* **Live Configuration & Editing**: Selecting any widget immediately transitions into `WidgetConfigScreen` to configure custom sizes, render modes, timeouts, and shade overlays. Configured widgets in the app list can also be tapped directly or edited via an edit icon button.
* **Adaptive Live Previews**: Widget previews in the list dynamically scale their container height to match the configured `WidgetSize` (`SMALL`, `MEDIUM`, `LARGE`, `XLARGE`, `ORIGINAL`), with proper measure and layout constraints for crisp rendering.
* **Floating Action Button**: Moved the "Add Widget" trigger to a prominent `FloatingActionButton` with comfortable bottom scroll padding.

---

### 🌐 New Documentation Website & Offloaded Changelogs
* **Dedicated Docs Platform**: We have launched our official documentation website! Complete changelogs, setup guides, and technical explanations have moved to the web to keep the app lightweight and documentation easily searchable.
* **Direct In-App Navigation**: The Info screen now links directly to the online documentation and release notes, ensuring you always have access to the latest guides and version history.

---

### 🔍 New Diagnostics & Bug Report Screens

#### 🩺 Real-Time Diagnostics Screen
* **Subsystem Health Checks**: Live status indicators for Notification Listener Service connection, `POST_NOTIFICATIONS` permission, HyperOS Island hardware support, and Featured Notification permissions.
* **Live System Metrics**: Instant visibility into active island counts, active widget tracking, and selected allowed apps.
* **Rolling Sanitized Event Log**: An in-app diagnostic log viewer showing recent notification events and translation statuses in real-time, making it effortless to see why a particular notification did or didn't become an island.
* **Material 3 Expressive Design**: Clean card-based layout with full Compose preview support for faster development and inspection.

#### 🐛 Streamlined Bug Report Screen
* **Automated System Profiling**: Gathers device model, Android version, HyperOS build, active settings, and bridge status automatically.
* **Privacy-Sanitized Exports**: Sensitive text, notification content, and personal information are automatically scrubbed and redacted.
* **One-Tap GitHub Ready Formatting**: Formats your issue into a structured, clean Markdown template and copies it directly to your clipboard so you can paste it straight into GitHub Issues.

---

### 🚀 Key Highlights & New System Islands

#### 🎥 Native Xiaomi Screen Recording System Island
* **Live Recording Ticker**: Dynamic island ticker displaying active recording duration in real time.
* **Direct IPC Controls**: Full interaction with Xiaomi’s screen recorder service (`com.miui.screenrecorder`) via IPC to pause, resume, and stop recordings directly from the island.
* **Saved Completion Banner**: Quick-access summary and preview banner with action handlers when a screen recording finishes saving.
* **Dedicated Settings**: Custom configuration screen to adjust screen recording island behavior.

#### 🛡️ VPN Connectivity & System Island
* **System-Level Observer**: Monitors VPN network capabilities (`TRANSPORT_VPN`) natively without needing root or Shizuku.
* **Known Provider Adapters**: Out-of-the-box support for popular VPN providers (WireGuard, OpenVPN, Cloudflare 1.1.1.1 WARP, ProtonVPN, Tailscale, Mullvad, and more).
* **Active Status & Disconnect**: Displays live connected duration, country flag resolution, and offers a one-tap disconnect button right from the island.
* **System Integrations Tab**: Conveniently manage VPN and system island toggles separate from regular apps.

---

### ⚡ Performance & Core Lifecycle Overhaul

* **Zero-Latency In-Memory Dispatch**: Moved preference lookups on the hot notification path to cached in-memory state flows, eliminating SQLite/DataStore I/O bottlenecks.
* **Generation Gating (`SourceProcessingGeneration`)**: Automatically supersedes outdated translation jobs during rapid notification updates.
* **Expiry Registry (`ExpiredIslandRegistry`)**: Tracks expired notification state to eliminate ghost islands, resurrecting dismissed notifications, and visual flicker.
* **`IslandUpdateResolver`**: Reconciles incoming changes against existing active islands, updating state smoothly in-place.

---

### 💬 Messaging & Call Enhancements

* **Presentation Family Tracking**: Correlates group summaries and per-conversation child notifications across apps like WhatsApp, Telegram, and Signal.
* **Fingerprint Deduplication**: Identifies and suppresses duplicate notification popups during rapid message bursts ("chat storms").
* **Call Lifecycle State Machine**: Classifies and manages Incoming, Ongoing, Held, and Ending call states with dedicated microphone live/muted indicators.

---

### 🎨 UI & Setup Guidance

* **Floating Notification Setup**: Step-by-step guidance to disable Xiaomi's native floating heads-up notifications per app to avoid visual duplication over islands.
* **System Integrations Section**: Separates built-in system modules (Screen Recording, VPN) from standard third-party apps for clearer management.

---

### 🛠️ Stability & Framework Fixes

* **SecurityException Guard**: Safely guarded calls to `NotificationListenerService.activeNotifications` before the listener service connects or after disconnection.
* **Safe Intent Dispatch**: Guarded against null or canceled `PendingIntent` executions.
* **Unit Test Coverage**: Comprehensive suite of **243 passing unit tests** covering all reducers, trackers, and translation policies.

---

### 💖 Community & Credits
Special thanks to **[Sykeptical](https://github.com/sykeptical)** for their foundational contributions to Screen Recording controls, messaging deduplication, call state handling, and VPN integration originally developed in their fork and integrated into HyperBridge v0.6.0.

---

### What's Changed
* l10n: Update Korean translation by @alexkoala in https://github.com/D4vidDf/HyperBridge/pull/276
* feat(i18n): add comprehensive Arabic language translation by @solom185 in https://github.com/D4vidDf/HyperBridge/pull/280
* chore: bump version to 0.6.0-dev1 and migrate changelogs to web docum… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/281
* Epic/283 epic port integrate features and enhancements from sykeptical fork into hyper bridge v060 by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/300
* Feature/app config screen by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/301

### New Contributors
* @solom185 made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/280

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0-dev1

---

## v0.5.7: Actualización de Rendimiento y Sincronización `Latest`

**Optimizaciones y correcciones**

- **Optimización de código:** Actualización a la última versión del Plugin de Gradle para Android y habilitación de R8 para una app más pequeña y rápida.

- **Estabilidad:** Mejora en la sincronización de notificaciones y corrección de un error donde las notificaciones originales a veces se eliminaban prematuramente (PR #258).

---

## v0.5.6: Modo Horizontal y Correcciones de Estabilidad

**Correcciones y Mejoras**

- **Estabilidad de System UI:** Validación de highlightColor antes de enviarlo a SystemUI para evitar cierres.

- **Isla Permanente:** Solucionado un problema por el que la isla permanente desaparecía tras recibir notificaciones o desbloquear el dispositivo.

- **Modo Horizontal:** Añadida opción para ocultar la isla permanente en orientación horizontal.

---

## v0.5.5: Mensajería y Correcciones

**Live Updates e Islas**

- **Iconos:** Solucionado un problema por el que el icono de la aplicación original no se mostraba correctamente en los Live Updates de Android 16.

- **Respuestas Rápidas:** Ahora puedes usar las respuestas rápidas directamente desde las notificaciones de Live Updates.

- **Cierre de Islas:** Solucionado un problema por el que las islas no se cerraban correctamente al descartarlas.


**Renovación de Agrupación de Mensajes**

- **Desduplicación:** Se ha rediseñado por completo la forma en que se agrupan las notificaciones de mensajería (como WhatsApp) para evitar islas duplicadas.


**Correcciones y Estabilidad**

- **Migración de Actualización:** Se ha solucionado un error crítico por el que la actualización de la aplicación no activaba correctamente la lógica de migración de la base de datos.

- **Valores predeterminados:** Se ha desactivado "Mostrar en panel" por defecto en la pantalla de inicio.

- **Localización:** Se han corregido los caracteres corruptos en las cadenas traducidas.

---

## v0.5.2: Respuesta Rápida, Rendimiento y Estabilidad

**¡Nueva Respuesta Rápida!**

- **Respuesta Rápida:** ¡Ahora puedes responder a los mensajes directamente desde la isla sin abrir la app!

- **Personalización:** Personaliza completamente el aspecto del nuevo editor de respuestas rápidas a nivel global o por aplicación.

- **Ajustes Globales:** Accede a la nueva sección de personalización de Respuestas directamente desde los Ajustes Globales -> Respuesta Rápida.



**Actualización de Rendimiento y Estabilidad**

- **Creador de Temas:** Se resolvió un cierre inesperado al cargar conjuntos de iconos grandes.

- **Mejora en la Bienvenida:** Eliminado un error de "Aplicación no Responde" (ANR) en la primera pantalla.

- **Selector de Widgets:** Prevenidos cierres y errores de falta de memoria (OOM) causados por vistas previas gigantes.

- **Diseño Más Robusto:** Solucionados problemas de restricciones de diseño en Jetpack Compose al achicar menús.

- **Copias de Seguridad:** Mejorado el análisis de JSON, evitando errores de OOM al restaurar archivos grandes.

- **Inicio Rápido:** Reducción significativa de los bloqueos de la interfaz, acelerando el inicio de la app en dispositivos de gama media.

- **Servicio en Segundo Plano:** Arquitectura de memoria del Notification Listener completamente rediseñada, reduciendo el consumo en segundo plano al 0% y mejorando la batería.

---

## v0.5.1: Correcciones y Mejoras

**Correcciones y Estabilidad**

Corrección de Duplicados en WhatsApp: Resuelto un problema que causaba que aparecieran notificaciones duplicadas de WhatsApp.

Corrección de Parpadeos y Cierres: Solucionado un cierre inesperado causado al recibir múltiples notificaciones en un corto período. La aplicación ahora actualiza las notificaciones de manera segura, eliminando el parpadeo y mejorando la estabilidad.

Intenciones Restauradas: Corregido un problema donde al hacer clic en una notificación destacada, la app te dirigía incorrectamente a la pantalla de solución de problemas en lugar de abrir la aplicación original.


**Características y Mejoras**

Eliminar Isla al Descartar: Añadida una nueva opción para eliminar automáticamente la isla si se descarta la notificación original del sistema.

Diagnóstico de Notificaciones: Añadida una nueva pantalla de verificación durante la configuración inicial para comprobar si tu dispositivo Xiaomi es compatible con las Notificaciones Destacadas.

Integración de Estado del Sistema: El estado de los permisos de Notificaciones Destacadas ahora se monitoriza continuamente y se muestra dentro de la pantalla de Estado del Sistema.

Pantalla de Solución de Problemas: Añadida una pantalla dedicada que guía a los usuarios sobre cómo habilitar los permisos ocultos del sistema (o usar Shizuku).

Terminología Más Clara: Renombrada la sección de "Actualizaciones en Vivo" en el menú de ajustes a "Gestión de Notificaciones" para reflejar mejor su propósito.

Pulido de Interfaz en Ajustes: Restauradas las esquinas redondeadas faltantes en la opción "Isla Permanente" en la lista de Ajustes Globales.

Traducciones al Español: Añadidas traducciones completas al español para todos los nuevos diálogos de solución de problemas, verificaciones del sistema y ajustes.

---

## v0.5.0: La actualización en vivo

**Soporte para ROMs CN**

- Habilita la nueva solución Sui & Shizuku para disfrutar de Hyper Islands en tus dispositivos con ROMs HyperOS CN (China) sin soporte nativo.


**Mejoras del Motor de Temas**

- Selección de Motor: Ahora puedes elegir motores de animación por aplicación o globalmente.

- Solución Shizuku: Opción agregada directamente a la pestaña Motor del Editor de Temas.

- Controles de Comportamiento: Tiempos de espera personalizados y lógica de ventanas emergentes son ahora totalmente compatibles.


**Isla Permanente Inteligente**

- Siempre Visible: Mantén la isla en pantalla incluso sin notificaciones activas.

- Ocultar Automáticamente: La isla permanente ahora se oculta automáticamente cuando se muestra un widget activo en la pantalla.


**Tintado Inteligente de Iconos**

- El nuevo sistema de detección analiza automáticamente los iconos de notificación extraídos y los tiñe inteligentemente de blanco si son oscuros o monocromáticos.


**Descargas y Progreso**

- Nuevo Diseño Dedicado para Descargas: Diseños de descarga y progreso separados con diseños visuales dedicados.

- Soporte de Progreso de Texto: Texto de porcentaje analizado (por ejemplo, "12%") para actualizaciones de aplicaciones incluso sin barras de progreso nativas.

- Filtrado Inteligente: Verificación de progreso basada en texto restringida a descargas de tiendas e instaladores para evitar activaciones falsas en otras notificaciones de estado.


**Correcciones de Mensajería**

- Se corrigió la falta de avatares del remitente en aplicaciones como Telegram (ahora extrae correctamente los datos "sender_person").

- Se resolvieron problemas con notificaciones agrupadas (resúmenes de chat) que no activaban las islas.

- Se corrigieron errores de desaparición de la isla causados por condiciones de carrera en la actualización de notificaciones.


**Sistema y Configuración Inicial**

- Nueva Pantalla de Bienvenida: Un proceso de configuración completamente nuevo y más fácil para los permisos críticos.

- Corrección de Inicio: El servicio ahora se inicia inmediata y confiablemente después de reiniciar.

- Alertas más Inteligentes: Las descargas y medios se actualizan silenciosamente, mientras que las actualizaciones de mensajes activan animaciones emergentes de manera confiable.

- Navegación: Transiciones de aplicaciones más rápidas y fluidas

---

## v0.4.2: Actualización Rápida

- **Corrección de errores:** Se solucionó un error crítico que provocaba el cierre de la aplicación al abrir la configuración en Chino Tradicional.

- **Mejoras generales:** Corrección de errores menores y mejoras de estabilidad para que la Isla funcione sin problemas.

---

## v0.4.0: La Actualización de Personalización

**Theme Engine 🎨**

¡La actualización más grande hasta la fecha! Ahora puedes personalizar completamente la experiencia visual de la isla dinámica.

- **Creador de temas:** Diseña temas directamente en tu teléfono con cambios en tiempo real.

- **Control avanzado:** Elegir exactamente cómo se muestran los iconos, personalizar colores y formas de notificación de llamadas, y configurar aplicaciones individuales.

- **Colores Inteligentes:** Extraer automáticamente los colores de acento de los iconos de la aplicación.

- **Personalización por acción (Beta):** Ajusta el aspecto de las acciones de notificación específicas.

- **Compartir:** Exporta e importa temas como paquetes <i>. hbr</i>.



**Soporte para Widgets🧩**

Ancla Widgets a la isla para un rápido acceso, incluso en tu **Pantalla de Bloqueo**!

- Elija entre **modo interactivo** o **Snapshot** para aquellas aplcaciones que tengan problemas para cargar la información.



**Motor de notificación 2.0. ⚡**

Una completa reescritura de la lógica para una mejor estabilidad:

- **Análisis más inteligente:** Problemas arreglados donde las notificaciones mostraban los nombres de los paquetes (ej. com.whatsapp) en lugar del contenido del mensaje.

- **Anti-Flicker:** Nuevo hashing de contenido previene actualizaciones redundantes.

- **Notificaciones Fantasmas:** Resuelto varios problemas que hacían que las notificaciones se mantuvieran auqnue la notificación original ya no estaba presente



**Refresco visual ✨**

- Pestaña "Diseño": Nueva pantalla que permite crear tus propios temas o usar Widgets.

- Nuevos botones de "Texto" para acciones de notificación más claras.

- Añadido soporte para 🇮🇩 Indonesia y 🇹🇷 Turco.



<i>Nota: Esta versión incluye cambios significativos en la arquitectura. Por favor, informe de cualquier error en GitHub!</i>

---

## v0.3.1: Actualización de Copias y Idiomas

**Copia de Seguridad y Restauración 📦**

¡Nueva función para usuarios avanzados! Exporta de forma segura tu configuración, listas de bloqueo y prioridades a un archivo .hbr y restáuralos cuando quieras.


**Nuevos Idiomas 🌍**

Añadido soporte para:

- 🇩🇪 Alemán

- 🇷🇺 Ruso

- 🇺🇦 Ucraniano (Mejorado)

<i>Además: Nuevo selector de idioma en la app para cambiarlo sin afectar a los ajustes del sistema.</i>


**Renovación Visual 🎨**

La aplicación se ha actualizado al diseño **Material 3 Expressive**. Disfruta de cabeceras más grandes, formas más redondeadas y una experiencia más fluida.


**Privacidad y Configuración 🛡️**

- Onboarding mejorado con una página de Privacidad dedicada que aclara la arquitectura offline.

- Verificaciones de compatibilidad más estrictas para asegurar la mejor experiencia en HyperOS 3.0.


**Correcciones 🛠️**

- Solucionado un error crítico donde la configuración se perdía al reiniciar (migración a base de datos).

- Corregido el botón "Salir" en la isla de Navegación (ahora muestra texto en lugar de un icono).

- Corregida la carga del icono de la App en Ajustes.

---

## v0.3.0: La Actualización Global

**Notificación Oculta 👻**

Nueva opción para ocultar notificaciones del panel del sistema manteniendo la Isla activa. ¡Revisa los Ajustes Globales!


**Nuevos Idiomas 🌍**

¡Un agradecimiento especial a la comunidad por estas traducciones!

- 🇧🇷 Portugués (Brasil)

- 🇵🇱 Polaco

- 🇰🇷 Coreano

- 🇺🇦 Ucraniano


**Personalización de Navegación 🧭**

Ahora puedes elegir qué información aparece a la izquierda y derecha de la Isla de Navegación (Distancia, Hora de llegada, Instrucción).


**Protección Anti-Spoilers 🛡️**

Nueva función de "Términos Bloqueados". Define palabras globalmente o por aplicación para evitar que ciertas notificaciones aparezcan en la Isla.


**Mejoras en Llamadas 📞**

Mejorada la lógica de detección para soportar más aplicaciones de VoIP y Teléfono.


**Correcciones y Mejoras 🛠️**

- Solucionado un error crítico donde la app se quedaba cargando tras reiniciar.

- Corregido error donde las notificaciones mostraban el nombre del paquete (ej. "com.google…") en lugar del contenido.

- Rediseñado el panel de Configuración de App.

- Mejorada la pantalla de Comprobación de Compatibilidad con info detallada.

---

## v0.2.0: La Actualización de Información

- **Progreso Avanzado:** Soporte para "Pasos" (ej. 1 de 3) y barras de progreso con iconos en el panel de notificaciones.

- **Sistema de Prioridad:** Nuevos ajustes de "Comportamiento". Elige el orden de aparición de las islas.

- **Filtros Inteligentes:** Detección mejorada de duplicados.

- **Mejoras Visuales:** Diseño de navegación mejorado.

- **Configuración por Aplicación:** Personaliza la duración y tiempo de muestra por aplicación.

---

## v0.1.0: La Actualización Expresiva

- **Nuevo Diseño :** Hyper Bridge ahora usa Material 3 Expressive con nuevas animaciones.

- **Mejoras en HyperIsland:** El texto ahora aparece a la derecha y muestra un tick verde para descargas completas.

- **Configuración por aplicación:** Ahora puedes personalizar que tipos de notificación se puede mostrar para cada aplicación.

- **Filtros Inteligentes:** Hyper Bridge ahora bloquea notificaciones duplicadas y ahorra batería.

- **Nueva Biblioteca:** Filtra aplicaciones por categoría y orden.

- **Idiomas:** Soporte completo para Español.
