# Obalod Studio — Documentación para Desarrolladores

**Versión:** `0.2.0 (Helium)`  
Bienvenido a la guía oficial para desarrolladores de **Obalod Studio**. Aquí encontrarás todo lo necesario para construir, diseñar, programar y probar experiencias 3D en Obalod Studio.

---

## 1. Primeros pasos

### Crear tu primer lugar
1. Abre **Obalod Studio**.
2. Ve a **File → New Place** (`Ctrl+N`) para iniciar con la escena base (`Baseplate`, `SpawnLocation` y los servicios principales).
3. En la pestaña **Home**, haz clic en **Add Part** para agregar geometría 3D en `Workspace`.
4. Selecciona cualquier objeto para editar su transformación, forma, material, color y físicas desde **Properties**.
5. Presiona **Play Test** (`F5`) para probar tu juego como jugador. Presiona **Stop** (`Shift+F5`) para volver a Edit Mode — los cambios de prueba se descartan automáticamente.
6. Guarda tu proyecto con **File → Save** (`Ctrl+S`) como archivo **`.oblp`**.

### Idioma del editor
Obalod Studio inicia en **English** por defecto. Puedes cambiar entre **English** y **Español** en cualquier momento desde el menú superior **Language** — tu preferencia se guarda automáticamente y se aplica al instante sin reiniciar.

---

## 2. Interfaz del editor

### Pestañas de la barra superior (Ribbon)
- **Home:** `Select (1)`, `Move (2)`, `Rotate (3)`, `Scale (4)`, `Add Part`, `Play Test`, `Stop`.
- **Model:** `Add Part`, `Import Mesh`, `Import Audio`, `Duplicate`, `Delete`, `Focus (F)`.
- **UI:** `Import Image`, `Import SVG`.
- **Script:** `Play Test`, `Stop`.
- **View:** `Reset View`, `Focus (F)`.

### Explorer
Muestra toda la jerarquía de la escena:
- **Barra de búsqueda** y **filtro por clase** (`All Classes`, `Part`, `MeshPart`, `Sound`, `LocalScript`, elementos UI, etc.).
- **Arrastrar y soltar (Drag & Drop)** para reorganizar padres e hijos.
- **Clic derecho** sobre cualquier objeto para insertar scripts (`LocalScript`, `ServerScript`), carpetas (`Folder`), efectos, contenedores UI o interacciones.
- **`F2`** para renombrar el objeto seleccionado.
- Los objetos bloqueados muestran **`[L]`** y no se pueden seleccionar en la vista 3D (selecciónalos en el Explorer para desbloquearlos).

### Properties
- **Barra de filtro** en la parte superior para encontrar cualquier propiedad por nombre.
- Muestra automáticamente solo las propiedades relevantes para el tipo de objeto seleccionado (por ejemplo, un `Sound` muestra controles de audio y no propiedades 3D de un bloque).

### Output
Muestra los mensajes de tus scripts (`Console.WriteLine`) y errores de compilación o ejecución.

### ViewCube de orientación
Ubicado en la esquina superior derecha del viewport en Edit Mode. Muestra los ejes activos del mundo (`X`, `Y`, `Z`) y la orientación de la cámara (`F`, `B`, `R`, `L`, `T`, `D`).

---

## 3. Controles y atajos de teclado

| Atajo | Acción |
|---|---|
| `1` / `2` / `3` / `4` | Herramienta Seleccionar / Mover / Rotar / Escalar |
| `Shift` *(al transformar)* | Ajuste fino (`0.1` mover/escalar, `1°` rotar) |
| `Ctrl` *(al escalar)* | Escalado simétrico desde el centro |
| `Clic derecho + W A S D` | Mover cámara en Edit Mode (`Q/E` bajar/subir, `Shift` más rápido) |
| `Rueda del mouse` | Zoom (distancia en perspectiva o zoom ortográfico) |
| `F` | Enfocar selección |
| `F2` | Renombrar objeto seleccionado |
| `Ctrl+D` | Duplicar selección |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copiar / Cortar / Pegar |
| `Ctrl+A` | Seleccionar todo |
| `Ctrl+Z` / `Ctrl+Y` | Deshacer / Rehacer |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | Nuevo / Abrir / Guardar lugar |
| `Delete` | Eliminar selección |
| `F5` / `Shift+F5` | Iniciar / Detener Play Test |
| `Esc` *(en Play Test)* | Abrir / cerrar el menú lateral |
| `Ctrl+Shift+F2` | Mostrar / ocultar **hitboxes reales** |
| `Ctrl+Shift+F3` | Activar / desactivar vista **wireframe (triángulos)** |

---

## 4. Servicios principales

| Servicio | Función | Propiedades principales |
|---|---|---|
| **Workspace** | Contiene los objetos 3D del mundo y la simulación física | `Gravity`, `FallenPartsDestroyHeight` (por defecto `-500`) |
| **Camera** | Controla la proyección y el comportamiento de la cámara | `CameraMode` (`Classic`, `LockFirstPerson`, `LockThirdPerson`), `Projection` (`Classic`, `Orthographic`), `FieldOfView` (`15°–120°`), `NearPlaneZ` (`0.05–5.0`), `CameraOffset` (`X, Y, Z`), `ViewportSize`, `DiagonalFOV` |
| **GlobalLight** | Controla iluminación, cielo, sombras, ciclo día/noche y niebla | `LightStyle` (`Advanced` por defecto / `Legacy`), `Saturation`, `Brightness`, `GlobalShadows`, `TimeOfDay`, `DayNightCycle`, `CycleDurationMinutes`, `SkyEffect` (`Clear`, `Soft`, `Hazy`, `Storm`, `Sunset`), `FogEnabled`, `FogColor`, `FogStart`, `FogEnd`, 6 URLs de `Skybox` |
| **Players** | Administra jugadores y reaparición | `CharacterAutoLoads`, `MaxPlayers` (`1–1000`), `RespawnTime` (`0–300 s`, por defecto `5.0 s`) |
| **StarterPlayer** | Plantilla por defecto del jugador | `StarterPlayerScripts` (`LocalScript`s que inician automáticamente), `StarterCharacter` (avatar base) |
| **GameUI** | Contenedor raíz de interfaces 2D | Requiere un hijo **`ScreenUI`** para renderizar elementos en pantalla |
| **ReplicatedStorage** | Contenedor compartido para objetos, recursos y scripts | Servicio estándar |
| **SoundService** | Servicio global de audio | Se controla con la API `SoundService` desde C# |

---

## 5. Construcción: objetos, formas y materiales

### Objetos 3D
- **`Part`** — Bloque primitivo con **`Shape`** configurable:
  - `Block` (colisión de caja)
  - `Sphere` (colisión exacta de esfera/elipsoide)
  - `Cylinder` (colisión exacta de cilindro)
  - `Wedge` (rampa caminable con colisión convexa)
  - `CornerWedge` (cuña de esquina caminable)
- **`MeshPart`** — Modelos 3D importados (`OBJ`, `GLB`, ASCII `FBX`).
- **`Spawn`** — Punto de aparición del jugador.
- **`Model`** / **`Folder`** — Contenedores jerárquicos para organizar la escena.

### Propiedades de un `Part`
- **Transform:** `Position (X, Y, Z)`, `Rotation° (X, Y, Z)`, `Size (X, Y, Z)`.
- **Appearance:** `Color`, `Transparency (0.0–1.0)`, `Shape`, `Material`, `Reflectance (0.0–1.0)`, `CastShadow`.
- **Interactions:**
  - `Collide` (`CanCollide`) — colisión física sólida.
  - `Touch` (`CanTouch`) — activa eventos `Touched` / `TouchEnded`.
  - `Query` (`CanQuery`) — permite que raycasts y clics durante Play Test detecten esta parte.
  - `Weld` (`WeldToParent`) — une rígidamente la parte a su objeto padre.
  - `Locked` — evita seleccionarla por accidente en la vista 3D.
- **Physics:** `Anchored`, `Massless`, `Mass`, `CustomPhys`, `Friction (0.0–2.0)`, `Restitution (0.0–1.0)`.

### Materiales
Cuando `CustomPhys` está desactivado, cada material aplica valores físicos automáticos:

| Material | Fricción | Rebote (Restitution) | Estilo visual |
|---|---|---|---|
| `Plastic` | `0.55` | `0.18` | Plástico mate estándar |
| `SmoothPlastic` | `0.35` | `0.20` | Acabado liso ligeramente brillante |
| `Metal` | `0.40` | `0.25` | Tinte metálico frío |
| `Wood` | `0.55` | `0.20` | Tinte cálido de madera |
| `Concrete` | `0.75` | `0.10` | Superficie rugosa mate |
| `Brick` | `0.75` | `0.10` | Ladrillo mate cálido |
| `Neon` | `0.55` | `0.18` | Auto-iluminado |
| `Glass` | `0.20` | `0.15` | Translúcido (`alpha ≤ 0.45`) |
| `Grass` | `0.80` | `0.10` | Verde natural |
| `Ice` | `0.05` | `0.15` | Baja fricción, tinte celeste |

---

## 6. Efectos, interacciones y multimedia

Haz clic derecho sobre un `Part`, `Spawn` o `MeshPart` en el Explorer para agregar:

- **`Highlight`** — Relleno translúcido brillante estilo Roblox que respeta la forma del objeto padre + contorno exterior (`Color`, `Transparency`).
- **`SelectionBox`** — Caja de contorno coloreada alrededor del objeto padre (`Color`, `Transparency`).
- **`BillboardGui`** — Etiqueta flotante 2D sobre el objeto padre orientada siempre a la cámara (`Visible`, `Text`, `Font Size`, `Text Color`, `MaxDistance`).
- **`ProximityPrompt`** — Tarjeta interactiva `[KeyCode] Text` visible en Play Test al estar dentro de `MaxDistance` (`Visible`, `Text`, `KeyCode`, `MaxDistance`).
- **`ClickDetector`** — Cambia el cursor a **mano** en Play Test al pasar por encima dentro de `MaxDistance` y detecta clic izquierdo (`MaxDistance`).
- **`SurfaceUI`** — Proyecta elementos UI 2D sobre cualquier cara del bloque (`Front`, `Back`, `Top`, `Bottom`, `Left`, `Right`), ocultándose detrás de paredes.

### Audio e imágenes
- **`Sound`** (`WAV`, `MP3`, `OGG`, `FLAC`): `Volume`, `Start Time (s)`, `Looped`, `AutoPlay`, atenuación espacial (`Min Distance` / `Max Distance`) y botones de vista previa `Play` / `Stop`.
- **`Image`** (`PNG`, `JPG`, `JPEG`, `WEBP`) y **`SvgImage`** (`SVG`): animables en tiempo real desde C# mediante `SvgService`.

### Interfaz 2D en pantalla (`GameUI → ScreenUI`)
Coloca cualquiera de estos elementos dentro de un **`ScreenUI`** bajo **`GameUI`** (o dentro de un **`SurfaceUI`** en un bloque):
- `FrameUI` — Contenedor rectangular básico.
- `TextUI` — Texto estático.
- `ButtonTextUI` — Botón interactivo con texto.
- `ImageUI` — Imagen estática.
- `VectorImageUI` — Imagen vectorial SVG (animable por código).
- `ButtonImageUI` — Botón interactivo con imagen.
- `ButtonVectorUI` — Botón interactivo con SVG.

---

## 7. Menú de Play Test, vacío y reaparición

- Presiona **`Esc`** o el botón del **icono de Obalod** (esquina superior derecha) durante Play Test para abrir el menú lateral translúcido:
  - Título del lugar, autor y lista en vivo de **`PLAYERS`** con contador.
  - Botones **Resume**, **Reset Character** y **Leave**.
  - Panel **Settings:** `Graphics Quality (1–12)`, `Camera Sensitivity (0.1x–2.5x)`, `Master Volume (0%–100%)`, `Show Hitboxes` y `Wireframe Mode`.
- **Vacío y reaparición:** al caer por debajo de `Workspace.FallenPartsDestroyHeight` (por defecto `-500`), el avatar se separa en piezas físicas con sonido y reaparece en `SpawnLocation` después de `Players.RespawnTime` segundos (por defecto `5.0 s`).

---

## 8. Guía de Scripting en C#

Obalod Studio usa **C# (.NET 8)** dentro de un entorno seguro con verificación de errores en vivo y autocompletado contextual en el **Script Editor** (`Ctrl+Space` autocompletar, `Ctrl+S` guardar, `Ctrl+/` comentar, `Ctrl+F` buscar).

### Estructura básica
Todo `LocalScript` hereda de `PlayerScript`:

```csharp
using System;
using Obalod.Studio.PlayerServices;
using Obalod.Studio.Scripting;

public sealed class MiScript : PlayerScript
{
    public override void OnStart(PlayerScriptContext context)
    {
        // Se ejecuta una vez al iniciar Play Test
        Console.WriteLine("Script iniciado!");
    }

    public override void OnUpdate(PlayerScriptContext context) // Opcional
    {
        // Se ejecuta cada frame
    }

    public override void OnStop(PlayerScriptContext context)
    {
        // Se ejecuta al detener Play Test
    }
}
```

- Se admite tanto **interpolación** (`$"Vida: {Player.Health}"`) como **concatenación con `+`** (`"Vida: " + Player.Health`).
- Guarda siempre tu script (`Ctrl+S`) antes de iniciar **Play Test**.

---

## 9. Referencia de API de Scripting

### `Player` (atajo al jugador local)
| Miembro | Tipo | Descripción |
|---|---|---|
| `Health` | `float` | Vida actual (`0..MaxHealth`) |
| `MaxHealth` | `float` | Vida máxima |
| `WalkSpeed` / `Speed` | `float` | Velocidad de movimiento (`0..100`) |
| `JumpPower` | `float` | Fuerza de salto (`0..100`) |
| `Name` / `DisplayName` | `string` | Nombre del jugador |
| `UserId` | `long` | Identificador único |
| `CharacterLoaded` | `bool` | Indica si el personaje está cargado |
| `IsGrounded` | `bool` | Indica si está tocando el suelo |
| `IsSprinting` | `bool` | Indica si está corriendo |
| `X`, `Y`, `Z` | `float` | Posición en el mundo |
| `Touch.IsTouching(partName)` | `bool` | `true` mientras toca la parte indicada |
| `TakeDamage(amount)` | `void` | Resta vida |
| `Heal(amount)` | `void` | Suma vida hasta `MaxHealth` |
| `Kill()` | `void` | Pone la vida en `0` |
| `Jump()` | `void` | Ejecuta un salto si está en el suelo |
| `LoadCharacter()` | `void` | Carga o recarga el personaje |
| `Kick(reason?)` | `void` | Expulsa al jugador |

### `Players`
- **Propiedades:** `LocalPlayer`, `CharacterAutoLoads`, `MaxPlayers`.
- **Métodos:** `GetPlayers()`, `GetPlayerByUserId(userId)`, `GetPlayerFromCharacter(name)`.
- **Eventos:** `PlayerAdded`, `PlayerRemoving`.

### `Workspace` y `WorkspacePart`
- **Búsqueda:** `Workspace.Find("Part1")`, `Workspace.FindFirstChild("Part1")`, `Workspace.Part.Name("Part1")`, `workspace.GetParts()`.
- **Propiedades de `WorkspacePart`:** `Id` (solo lectura), `Name`, `X`, `Y`, `Z`, `Position` (`Vector3`), `Rotation` (`Vector3`), `Size` (`Vector3`), `Color` (`Color3`), `Transparency`, `Mass`, `CanCollide`, `CanTouch`, `Anchored`, `WeldToParent`, `IsTouched`.
- **Eventos de `WorkspacePart`:** `Touched(WorkspacePart part)`, `TouchEnded(WorkspacePart part)`.

### `Camera`
| Propiedad | Tipo | Rango / Valores |
|---|---|---|
| `FieldOfView` | `float` | `15.0f` – `120.0f` |
| `NearPlaneZ` | `float` | `0.05f` – `5.0f` |
| `CameraMode` | `string` | `"Classic"`, `"LockFirstPerson"`, `"LockThirdPerson"` |
| `CameraOffset` | `Vector3` | `X, Y, Z` en `[-20, 20]` |

### `GlobalLight`
- `LightStyle` (`"Advanced"` / `"Legacy"`), `Saturation`, `Brightness`, `GlobalShadows`, `TimeOfDay`, `DayNightCycle`, `CycleDurationMinutes`, `SkyEffect` (`"Clear"`, `"Soft"`, `"Hazy"`, `"Storm"`, `"Sunset"`), `FogEnabled`, `FogColor`, `FogStart`, `FogEnd`.

### `UserInputService`
- `IsKeyDown(string keyName)` → `bool`
- `GetKeysPressed()` → `IReadOnlyList<string>`
- Eventos: `InputBegan(string keyName)`, `InputEnded(string keyName)`.

### `SoundService`
- `Play(name)`
- `Stop(name)`
- `Pause(name)`
- `SetVolume(name, volume)` *(`0.0f` – `1.0f`)*
- `SetLooped(name, looped)`
- `GetSounds()` → `IReadOnlyList<string>`

### `SvgService` y `SvgElement`
Usa `SvgService.Get("NombreDelObjeto")` para animar cualquier `SvgImage`, `Image`, `VectorImageUI`, `ButtonVectorUI`, `ImageUI`, `ButtonImageUI`, `TextUI`, `ButtonTextUI` o `FrameUI`:
- `X`, `Y` *(posición)*
- `Width`, `Height` *(tamaño)*
- `Rotation` *(grados)*
- `Scale` *(escala, `0.01f – 100.0f`)*
- `Opacity` *(`0.0f – 1.0f`)*
- `Visible` *(`bool`)*
- `SetSvgXml(string xml)` *(contenido SVG dinámico)*
- `SvgService.GetSvgs()` → `IReadOnlyList<string>`

### Tipos de valor
- `new Vector3(x, y, z)`
- `new Color3(r, g, b)` *(rango `0.0f – 1.0f`)*
- `Color3.FromRGB(r, g, b)` *(rango `0 – 255`)*
- `Color3.FromHex("#RRGGBB")`

### Seguridad del sandbox
Los scripts corren dentro de un entorno restringido: se bloquean `unsafe`, punteros, `typeof`, `sizeof`, `dynamic` y la creación arbitraria de objetos. Están disponibles `Math`, `MathF`, `Random.Shared`, `Console`, `Vector3`, `Color3` y todos los servicios de Obalod.

---

## 10. Ejemplos prácticos

### Cambiar el FOV al iniciar
```csharp
using Obalod.Studio.PlayerServices;
using Obalod.Studio.Scripting;

public sealed class WideFov : PlayerScript
{
    public override void OnStart(PlayerScriptContext context)
    {
        Camera.FieldOfView = 95.0f;
        Console.WriteLine("FOV: " + Camera.FieldOfView);
    }
}
```

### Correr con Shift y salto alto con J
```csharp
using Obalod.Studio.PlayerServices;
using Obalod.Studio.Scripting;

public sealed class MovementBoost : PlayerScript
{
    public override void OnUpdate(PlayerScriptContext context)
    {
        Player.WalkSpeed = UserInputService.IsKeyDown("Shift") ? 18.0f : 8.0f;

        if (UserInputService.IsKeyDown("J") && Player.IsGrounded)
        {
            Player.JumpPower = 14.0f;
            Player.Jump();
        }
    }
}
```

### Cambiar color y reproducir sonido al tocar una parte
```csharp
using System;
using Obalod.Studio.PlayerServices;
using Obalod.Studio.Scripting;

public sealed class TouchTrigger : PlayerScript
{
    private bool wasTouching = false;

    public override void OnUpdate(PlayerScriptContext context)
    {
        var part = Workspace.Find("Part1");
        if (part == null) return;

        bool touching = Player.Touch.IsTouching("Part1");
        if (touching && !wasTouching)
        {
            part.Color = Color3.FromRGB(
                Random.Shared.Next(256),
                Random.Shared.Next(256),
                Random.Shared.Next(256));
            SoundService.Play("HitSound");
        }
        wasTouching = touching;
    }
}
```

### Efecto bounce en un `SvgImage` / `VectorImageUI`
```csharp
using System;
using Obalod.Studio.PlayerServices;
using Obalod.Studio.Scripting;

public sealed class SvgBounce : PlayerScript
{
    private float time = 0.0f;

    public override void OnUpdate(PlayerScriptContext context)
    {
        time += context.DeltaSeconds;
        var svg = SvgService.Get("MiSvg");

        float bounce = MathF.Abs(MathF.Sin(time * 4.0f));
        svg.Y = 200.0f - bounce * 40.0f;
        svg.Scale = 1.0f + bounce * 0.18f;
    }
}
```
