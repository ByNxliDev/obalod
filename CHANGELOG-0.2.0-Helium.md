# Changelog — Obalod Studio `0.2.0 (Helium)`

Cambios implementados desde la compilación y publicación de **`0.1.0`** (23 de diciembre de 2026) hasta **`0.2.0 Helium`** (28 de diciembre de 2026).

---

## Editor, UI e Interfaz

- **Ribbon con pestañas estilo Roblox Studio:** `Home`, `Model`, `UI`, `Script` y `View`, con botones **icono arriba / texto abajo** (`Qt::ToolButtonTextUnderIcon`).
- **37 iconos SVG nuevos** registrados en `resources/studio.qrc` e integrados en el Explorer y la Ribbon (`mesh-part`, `model`, `shape-sphere`, `shape-cylinder`, `shape-wedge`, `shape-corner-wedge`, `highlight`, `selection-box`, `sound`, `image`, `svg-image`, los 9 elementos UI, servicios, scripts, `pants`, `root-part` y herramientas de importación/edición).
- **Menú `Language` (internacionalización en vivo):**
  - **English** como idioma predeterminado.
  - **Español** como segundo idioma disponible.
  - Cambio instantáneo sin reiniciar Studio para menús, acciones, Ribbon tabs, docks (`Explorer`, `Properties`, `Output`), placeholders, proyección de cámara, todo el panel `Properties` y el menú de Play Test.
  - Preferencia persistida en `QSettings` (`Obalod / ObalodStudio`, clave `ui/language`).
- **Explorer mejorado:**
  - Barra de búsqueda por texto (`Search Explorer...`) y filtro por clase (`All Classes` + todas las clases del motor).
  - Atajo **`F2`** (y opción `Rename` en menú `Edit`) para enfocar y seleccionar el campo `Name`.
  - Preservación del estado expandido/contraído de cada sección al seleccionar objetos (`expandedExplorerKeys_`).
  - Indicador `[L]` y tooltip `[Locked]` en objetos bloqueados.
  - Corrección para permitir insertar **`LocalScript`**, **`ServerScript`** y **`Folder`** dentro de cualquier objeto hijo (incluyendo `MeshPart`, `Model`, `Sound`, `Image`, `SvgImage`, `ScreenUI`, `SurfaceUI`, `FrameUI`, `TextUI`, `VectorImageUI`, etc.).
- **Corrección al renombrar padres:** cambiar el nombre de un objeto padre ya no renombra automáticamente a sus descendientes.
- **Panel `Properties` mejorado:**
  - Barra de filtro (`Filter Properties...`) en la parte superior.
  - Visibilidad inteligente según tipo de objeto:
    - `Sound`, `ClickDetector`, `ProximityPrompt`, `BillboardGui`, `Image` y `SvgImage` ya no muestran `Appearance` (`Shape`, `Material`, `Reflectance`, `Shadows`).
    - `Highlight` y `SelectionBox` muestran únicamente `Color` y `Transparency`.
  - Mejora visual en `resources/styles/studio.qss` para `QGroupBox`.
- **Panel `Output` limpio:** eliminados mensajes de ruido automáticos (`Obalod Studio ready...`, `Initialized the default Players...`, `joined Players...`, `Character died...`, `Character reset to spawn.`, `Play Test stopped...`). Solo muestra errores reales y `Console.WriteLine`.
- **Menú de Play Test (`PlayMenuOverlay`) rediseñado:**
  - Botón superior derecho cuadrado (`42×42`) con **`obalod_icon.svg`** tintado en blanco en lugar del texto `"Menu"`.
  - Header del sidebar con badge `obalod_icon.svg`, título del lugar, autor y contador numérico de jugadores junto a `PLAYERS`.
  - Estética minimalista en escala de grises translúcida con `Resume` en azul (`#2563eb`), sin emojis.
  - Ajustes en tiempo real: **`Graphics Quality` (`1–12`)**, **`Camera Sensitivity` (`0.1x–2.5x`)**, **`Master Volume` (`0%–100%`)**, **`Show Hitboxes`** y **`Wireframe Mode`** (se eliminó `FOV` del menú de ajustes).
- **Instalador Windows `0.2.0 (Helium)`:**
  - Ventana sin barra superior (`Qt::FramelessWindowHint`), esquinas rectas y arrastrable.
  - Imagen `studio_render_preview.png` en proporción exacta 16:9 (`720×405`), sin recortes.
  - Barra de progreso delgada (`4 px`), footer oscuro minimalista con mini logo, versión `0.2.0 Helium`, estado en vivo y botón **`Cancel`** funcional.
  - Enlazado con `Qt6::Svg` y generado en `build-vs2026/ObalodStudio-0.2.0-Helium-Setup.zip`.

---

## 3D, Renderizado y Gizmos

- **Part Shapes con hitboxes reales en Jolt Physics:**
  - `Block` (`BoxShape`), `Sphere` (`SphereShape` / `ScaledShape`), `Cylinder` (`CylinderShape` / `ScaledShape`), `Wedge` y `CornerWedge` (`ConvexHullShape`).
  - Colisión local exacta para el personaje en `applyCharacterInput()` (permite caminar sobre la pendiente de `Wedge` / `CornerWedge`).
  - Raycast exacto por forma (`intersectShape`) en el viewport (esfera cuadrática, cilindro + tapas, triángulos Möller–Trumbore).
- **Corrección de esferas:** cerrado el orificio en los polos de `appendSmoothSphere`.
- **Materiales y `Reflectance`:** 10 materiales (`Plastic`, `SmoothPlastic`, `Metal`, `Wood`, `Concrete`, `Brick`, `Neon`, `Glass`, `Grass`, `Ice`) con respuesta visual, mezcla de brillo por `Reflectance` y presets físicos automáticos (`Friction`, `Restitution`).
- **Iluminación `Advanced` por defecto** en `GlobalLightSettings.h`.
- **`CastShadow` y `Locked`:**
  - Persistidos en `.oblp` binario (`OPAK` bits `64` y `128`) y metadatos JSON.
  - `hitTest` y selección por rectángulo ignoran objetos bloqueados (`locked = true`).
  - El pase de sombras omite objetos con `castShadow = false` usando un buffer separado solo cuando existen.
- **Gizmo `Move` mejorado:** agregado contorno oscuro real en las puntas piramidales de las flechas.
- **Orientation ViewCube:** cubo de orientación 3D en la esquina superior derecha en Edit Mode con ejes `X/Y/Z` y caras `F/B/R/L/T/D`.
- **Atajos de depuración visual:**
  - **`Ctrl+Shift+F2`**: toggle de visualización de **hitboxes reales** (verde para `Anchored`, ámbar para dinámicas).
  - **`Ctrl+Shift+F3`**: toggle de **vista wireframe / triángulos** en geometría 3D.
- **`Highlight` estilo Roblox Studio:** relleno translúcido brillante ajustado a la forma real del objeto padre más contorno exterior.
- **`SelectionBox`:** contorno coloreado dedicado alrededor de la parte padre.

---

## Físicas, Cámara, Servicios e Interacción

- **Caída al vacío real:** eliminado el piso invisible (`Y >= 0.0F`) en `shared/physics/engine.cpp`.
- **`FallenPartsDestroyHeight`** (`-500` por defecto en `Workspace`): al bajar de esa altura se ejecuta muerte y respawn.
- **`Camera` como servicio independiente** en el Explorer (separado de `Workspace`):
  - `CameraMode`: `Classic`, `LockFirstPerson`, `LockThirdPerson`.
  - `Projection`: **`Classic`** / **`Orthographic`** (con zoom ortográfico con la rueda del mouse).
  - `FieldOfView` (`15°–120°`), `NearPlaneZ` (`0.05–5.0`), `CameraOffset` (`X, Y, Z`), `ViewportSize` y `DiagonalFOV`.
  - Colisión de cámara en Play Test usando `intersectShape`.
- **Nuevos servicios base en el Explorer:** `ReplicatedStorage` y `SoundService`.
- **Muerte y Reset estilo Roblox:**
  - Eliminación permanente de los cubos legacy `CharacterPart` en pantalla siempre que exista `avatar.glb` (incluso al seleccionar el personaje o al morir).
  - División de la malla real `avatar.glb` en 6 `MeshPart` dinámicos (`AvatarHead`, `AvatarTorso`, `AvatarLeftArm`, `AvatarRightArm`, `AvatarLeftLeg`, `AvatarRightLeg`) simulados por Jolt Physics con gravedad y colisiones.
  - Sonido de muerte empaquetado (`resources/audio/dead_sound.wav`).
  - Respeto exacto de **`Players.RespawnTime`** (persistido en `services/players.json`) con control de generación (`sRespawnGeneration`) para ignorar timers obsoletos.
- **Nuevos objetos interactivos:**
  - **`BillboardGui`:** etiqueta flotante orientada siempre a cámara con `MaxDistance`.
  - **`ProximityPrompt`:** tarjeta `[E] Interact` en Play Test con tecla configurable (`KeyCode`) y detección por flanco de subida.
  - **`ClickDetector`:** cambia el cursor a **mano (`Qt::PointingHandCursor`)** al pasar sobre la parte dentro de `MaxDistance` y dispara evento sin ensuciar el Output.
- **Audio maestro:** `setMasterVolume()` en `AudioEngine` aplicado a todos los sonidos activos y espaciales.
- **Propiedades físicas avanzadas:** `CanQuery` (respetado por `hitTest` en Play Test), `Massless`, `CustomPhysicalProperties`, `Friction` y `Restitution`.

---

## Scripting C# y Multiplataforma

- **API simplificada:**
  - `Player.WalkSpeed` (en `Player` y `PlayerFacade`).
  - `Workspace.Find("...")` y `Workspace.FindFirstChild("...")` directamente en `Workspace`.
  - `OnUpdate` ahora es opcional (`virtual`) en `PlayerScript`.
  - `PlayerMovement.cs` y `PlayerHealth.cs` actualizados a la nueva API.
- **Servicio `Camera` en C#** conectado de punta a punta (`ScriptHost` → `PlayerScriptRuntime` → `StudioViewport`) y agregado al autocompletado de `ScriptEditorDock`.
- **Concatenación de texto con `+`** habilitada en `ScriptPolicy.cs`.
- **`SvgService` en Play Test:** corregido para registrar `VectorImageUI`, `ButtonVectorUI`, `ImageUI`, `ButtonImageUI`, `TextUI`, `ButtonTextUI` y `FrameUI` además de `Image` y `SvgImage`.
- **Empaquetado Fedora Linux (`0.2.2` en script/spec):**
  - `packaging/fedora/obalod-studio.spec`, `obalod-studio.desktop`, `build-rpm.sh`.
  - `.github/workflows/fedora-rpm.yml`.
  - Archivo ligero de código fuente para LiveUSB: `obalod-studio-0.2.2-src.zip` (`1.63 MB`).
