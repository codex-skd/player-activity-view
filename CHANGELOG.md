# Changelog

## [1.0.7] - 2026-12-17

### Changed

- **Metadatos**: `homepage` apunta ahora a la ficha de CurseForge (antes a fabricmc.net) y se anade el enlace `issues` a las incidencias de GitHub en `fabric.mod.json`.
- **Documentacion**: descripcion de CurseForge y wikis alineadas con el texto de fork de WATUT.
- **Sin cambios de codigo ni de dependencias**: solo metadatos y documentacion.

## [1.0.6] - 2026-12-16

### Changed

- **Licencia**: el mod pasa de All Rights Reserved a MIT License. `LICENSE`, `mod_license` (metadatos del JAR), README, descripcion de CurseForge y wikis actualizados; refleja que el mod es un fork de WATUT de Corosus.
- **Documentacion**: tabla de versiones de la descripcion de CurseForge sincronizada en todas las lineas; WORKFLOW y grafo de conocimiento al dia.
- **Sin cambios de codigo ni de dependencias**: solo licencia y documentacion.

## [1.0.5] - 2026-11-21

### Added

- **Traducciones**: añadidos 12 idiomas (`es_es`, `es_mx`, `pt_br`, `fr_fr`, `de_de`, `it_it`, `ru_ru`, `pl_pl`, `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw`) para las 34 claves de la configuración.
- **Sin pantalla de configuración en Fabric**: las traducciones van incluidas pero no se ven en juego hasta que exista una pantalla de configuración (la configuración se edita en los ficheros).
- **Documentación**: descripción de CurseForge unificada en todas las ramas (versiones disponibles e idiomas), README con la tabla de builds disponibles.
- **`LICENSE`**: el mod declara `mod_license=All Rights Reserved` en `gradle.properties`, pero no
  habia fichero de licencia. Ahora el snapshot publico declara los terminos, en linea con el resto
  de mods de la coleccion.

### Fixed

- **CI**: `PUBLIC_OPTIONAL` vuelve a `"LICENSE NOTICE libs/"` en `.gitlab-ci.yml`. La allowlist
  había crecido `wiki/ mkdocs.yml .github/`, que podria publicar la wiki privada y los workflows
  del repositorio en el snapshot publico. Este repositorio no contiene ninguna de esas rutas, asi
  que la allowlist era inerte, pero queda corregida para que no se active por accidente si alguien
  las anade en el futuro.

## [1.0.4] - 2026-10-30

### Changed

- **Variables de CurseForge**: `docs/curseforge/project_vars.md` pasa a `docs/curseforge/project.env` (formato env: `PROJECT_ID`, `GAME_VERSIONS`, `RELEASE_TYPE`, `RELATIONS`). La documentación genérica se centraliza en `codex-docs/reference/CURSEFORGE.md` y los scripts de subida y consulta leen el nuevo fichero.
- **Sin cambios en el mod**: solo documentación y tooling. Versión **exenta de subida a CurseForge** (no hay JAR nuevo que publicar); se versiona por ser un cambio de proceso importante.

## [1.0.3] - 2026-10-29

### Changed

- **Tokens de CurseForge**: el token de subida y la clave Core ya no se guardan en `docs/curseforge/project_vars.md`; se leen de las variables de entorno de usuario `API_MOD_UPLOAD_CURSEFORGE` y `API_MOD_GET_CURSEFORGE`. Los scripts de subida y consulta se han adaptado y la documentación se ha actualizado.
- **Sin cambios en el mod**: solo documentación y tooling. Versión **exenta de subida a CurseForge** (no hay JAR nuevo que publicar); se versiona por ser un cambio de proceso importante.

## [1.0.2]

### Fixed

- Dependencias obligatorias (Fabric API) declaradas como `relations` en `docs/curseforge/project_vars.md`,
  para que el launcher de CurseForge las instale automáticamente. Sin cambios de juego.

## [1.0.1] - 2026-08-12

### Change

- **Nombre de JAR con versión del cargador**: el artefacto ahora se compila como `player_activity_view-26.2-fabric-0.19.3-1.0.1.jar` (se añade la versión de cargador/NeoForge al nombre del archivo). Empaquetado y documentación; sin cambios de funcionalidad.

## [1.0.0] - 2026-08-02

### Release
- First stable release for Minecraft 26.2 on Fabric. Promoted from beta after 3 beta iterations: typing
  indicators, GUI visualizer, live screen mirror, idle detection, inventory animations, arm animations,
  privacy controls and server-synced config are all functional and stable.
- No code changes from `0.0.0-beta.3`.

## [0.0.0-beta.3] - 2026-08-02

### Fix
- **Screen mirror / GUI visualizer not updating**: the client ticked `tickGame()` before
  `tickPlayerClient()`, so `playerGuiState` was still `NONE` when `tickGame` evaluated the capture
  condition — `canRenderNewGUI` was true but `validGui` was false on the frame the GUI opened, and by
  the next tick `lastScreen == screen` made `canRenderNewGUI` false. The screen capture therefore only
  happened once per session. Reordered the client tick so `tickPlayerClient` runs before `tickGame`
  (matching NeoForge, where `PlayerTickEvent` precedes `ClientTickEvent.Post`), restoring live screen
  mirror updates.
- **NPE on chunked screen packets**: the partial-buffer guard for multi-packet screen data could hit
  `existing == null` when the `packetIndex=1` chunk arrived before `packetIndex=0`; the receiver now
  tolerates out-of-order chunks instead of throwing.

## [0.0.0-beta.2] - 2026-08-02

### Fix
- **Kick on join / ClassCastException**: `PayloadTypeRegistry.register()` was never invoked — only the
  networking instance was constructed, so the server dispatched `nbt_client` as `DiscardedPayload` and
  kicked players on join. The payload types are now registered in `onInitialize` and the clientbound
  receiver registers directly in `PlayerActivityClient.onInitializeClient()` (the previous late-set hook
  never ran because `ModInitializer.onInitialize` executes before `ClientModInitializer.onInitializeClient`).

## [0.0.0-beta.1] - 2026-08-02

### Port
- First Fabric port of the NeoForge 26.2 build. Everything compiles against Minecraft 26.2 + Fabric API
  0.156.0 with Loom split environment source sets: server/common code lives in `src/main/java`, client-only
  code (particles, screen mirror, arm animation hooks, input mixins) in `src/client/java`.
- Networking reimplemented on Fabric `PayloadTypeRegistry` + `ClientPlayNetworking`/`ServerPlayNetworking`
  (same custom payload records as the NeoForge build; dispatch of serverbound packets stays in the server
  entrypoint, clientbound dispatch lives in the client source set).
- Config reimplemented without NeoForge `ModConfigSpec`: `config/spec/ModConfigSpec` persists the same
  keys to JSON files in the Fabric config dir (`player_activity_view-common/client/server.json`), keeping
  the `get()`/`set()` API so all consumers are unchanged.
- `SubmitCustomGeometryEvent` (NeoForge render hook) replaced with Fabric `LevelRenderEvents.COLLECT_SUBMITS`
  for the live screen mirror billboard. `RenderFrameEvent.Post`, client input and command registration
  replaced with Fabric events/mixins (`GameRenderer.render`, `MouseHandler.onButton`, `KeyboardHandler.keyPress`,
  `ClientCommandRegistrationCallback`).
- `PlayerStatus` split: the shared class is client-neutral; `PlayerStatusClient` (client source set) holds the
  particle handles and `ScreenData` of the mirror. The `accesstransformer.cfg` entries that were still needed
  are covered by existing accessor mixins.
