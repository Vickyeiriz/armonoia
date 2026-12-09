# Contexto Armonoia para un chat nuevo (al 09/12/2026)

## Proyecto
- Tesis "Armonoia", Unreal Engine 5.6, proyecto en `D:\tp1_unreal\armonoia`. Nivel principal: `/Game/LevelPrototyping/Armonoia`.
- Responder en español rioplatense.
- Hay más contexto en `C:\Users\santi\Downloads\CONTEXTO_ARMONOIA_claude_code.md`.

## Reglas del usuario
- Cambiar solo lo que pide.
- No hacer commits de git (los hace él).
- Hacer backup antes de tocar cinemáticas o materiales.
- Cambiar el FOV solo si él da el OK.
- Borrar la carpeta de trabajo de Claude solo si él lo confirma.
- No interrumpirlo mientras está en PIE. Si no hay mundo de editor o se ve PIE en pantalla, esperar.
- Hacer todo y avisarle cuando esté listo, sin preguntar a cada paso.

## Herramientas (carpeta `D:\tp1_unreal\Claude_Armonoia`)
- **Python remoto en el editor:** `cd D:\tp1_unreal\Claude_Armonoia\rx && python ue.py script.py`. Para salida con tildes, agregar `PYTHONIOENCODING=utf-8`.
- **Blueprints (abrir, guardar y exportar, resumir):**
  - `op.txt` (ruta del BP) + `op.py` abre el BP.
  - `sv.py` guarda y exporta a `rx/chk.t3d`.
  - `../bpsum.py archivo.t3d` resume el grafo.
  - `cnt.py nuevo.t3d` compara los nodos con `chk.t3d`.
- **Guardar nivel y assets:** `sv2.py`.
- **Editar grafos:** `t3dlib.py` (load, graph_nodes, clone, link, unlink, set_default, emit) y los scripts `gen_*.py` en `rx/` como ejemplos.
- **Pegar un grafo con computer-use** (app `UnrealEditor.exe`, marco 1456x819):
  1. Copiar el .t3d al portapapeles con PowerShell `Set-Clipboard`.
  2. Click en (700,560), ctrl+a, Delete, click, ctrl+v.
  3. Si aparece el diálogo "Fix Self Context", confirmar en (842,502).
  4. File (58,8) → Refresh All Nodes (98,212).
  5. Compile en (118,57) y revisar el resultado con zoom en (228,630,1090,720).
  6. Después correr `sv.py`.
- **Renders de control:** `rx/shots.py`, función `shot(name,eye,target,fov)`, que escribe en `rx/sh/`. Uso: `exec(open(...shots.py).read().split("L=lambda")[0])`.
- **Material base de todo lo importado:** `/Game/Importados/M_PBR_Base`, con parámetros BaseColor, Normal, Roughness y Metallic.
- **Blender 5.2:** `C:/Program Files/Blender Foundation/Blender 5.2/blender.exe -b --python ...` (se usó para separar mallas y medir colisiones).

## Sistemas del juego
- **Inspeccionables:** tag `Insp` + `N:<Nombre>` (+ opcional `IV<n>` para la vista); collision BlockAllDynamic, movable. El inspector traza hasta 230 cm.
- **Glow:** `BP_GlowMirada` hace un sphere trace de 1200 cm y pone el custom depth. Los actores con el tag `GlowCerca` solo brillan a menos de 250 cm (por ahora, solo la radio `RadioJSR`). Backup: `BP_GlowMirada_backup`.
- **Radio:** `BP_Radio`.
  - Se usa a menos de 260 cm.
  - Las canciones siguen el orden del tracklist.
  - Guarda la posición de la canción en el GI (RadioPos, RadioStamp, RadioOn), así no vuelve a empezar al entrar o salir de los cuadros ni al apagar y prender.
  - Backups: `BP_Radio_backup`, `BP_GIArmonoia_backup`.
- **Limpiavidrios:** el actor estático `LV_EnBalde` (tag LVBalde) es una copia del limpiavidrios dentro del balde.
  - `BP_EventoVidriera` lo muestra al terminar de limpiar y lo esconde en la fase 3.
  - Backup: `BP_EventoVidriera_backup7`.

## Estado de la tienda (todo guardado)
- **Skates de la pared:** 17 diseños; en el taller los 6 son distintos. Se sacó el Element viejo (MI_Skate1).
- **Vitrina del mostrador:**
  - Frente: las ruedas y los trucks `NEW_Vitrina*` (28), restaurados desde git.
  - Costado: 10 riñoneras `Rinonera_##`.
  - Se mantuvieron las ruedas de la tarea F2_*.
- **Perchero:**
  - 50 remeras `NEW_RemeraPercha*` (mesh `SM_Remera_Percha` nueva).
  - Cada remera tiene una percha `Percha_R#` attachada (mesh `/Game/Importados/Lautaro/PerchaSkatenoia/SM_PerchaSkatenoia`, MI_PerchaSkatenoia).
  - La percha va con el mismo transform que la remera y escala X 0.82, para que no atraviese los hombros (verificado en Blender).
  - La percha va SIN Nanite: con Nanite desaparecía el gancho fino.
- **Modelos high-poly reemplazados con Nanite:** SM_Remera_Percha, SM_Bodybag, SM_Hoodies_Pila, SM_Casco. Los anteriores quedaron como `*_backup3`.
- **Changuitos:**
  - El material `Carrito` es Masked y usa como opacity mask `DefaultMaterial_op` (never stream). Backup: `Carrito_backup`.
  - Pendiente: confirmar en el juego que se ven transparentes.
- **Inspeccionables nuevos:** PS2_Consola, 7 PS2_Juego_*, termo_y_mate, yerbas Playadito (se les agregó colisión box).
- **Espejos:**
  - En `Config/DefaultEngine.ini` se agregó `r.Lumen.HardwareRayTracing.LightingMode=2`. Backup del ini: `Claude_Armonoia\DefaultEngine.ini.bak`.
  - Pendiente: confirmar después de reiniciar el editor que se ven bien. Plan B: planar reflection.
- **Memoria:**
  - Se había subido `r.Streaming.PoolSize` a 3000 y se revirtió, porque agotaba la VRAM.
  - Aparecen avisos de memoria de video; los modelos high-poly pesan.
- **Otros:**
  - Racks con `SM_RackUV`.
  - PS2, juegos y tracklist en el taller y el mostrador.
  - Luces interiores con cast shadows.
  - Picaportes two-sided.

## Pendientes y cosas a tener en cuenta
- Probar en PIE: perchas de lejos, espejos, changuitos, glow de la radio e inspección de la PS2, el mate y la yerba.
- Hay que borrar `Content/LevelPrototyping/ArmonoiaGitHEAD.umap`, una copia temporal que no se pudo borrar con el editor abierto. No commitearla.
- Este archivo (`CONTEXTO_ARMONOIA_claude.md`) tampoco hace falta commitearlo.
