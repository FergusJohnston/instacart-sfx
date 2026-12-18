# InstaCart SFX (Minecraft Java 26.2, Fabric, client-side)

Plays a short digital-pop sound when **your** Insta Cart lands:
shoot arrow → place rail → place TNT minecart (arrow still in flight) → arrow detonates the cart.

## Status – read this first
| Part | State |
|---|---|
| Sound files (5 × OGG, mono, 44.1 kHz, 150–240 ms) | Generated and measured (`tools/generate_sounds.py`) |
| Detection logic (`dev.instacartsfx.core`) | Compiled and **25/25 scenario checks pass** (`src/test`) |
| Fabric/Minecraft adapter, settings screen, keybinds | **Written but NOT compiled or run in Minecraft.** The authoring sandbox could not reach Fabric/Mojang Maven or Gradle and had only Java 21. |
| `build/libs/*.jar` | **Not produced yet** – build it with one of the methods below |

Expect to possibly fix a few Mojang-name/API mismatches on first compile (see "Likely first-compile fixes").

## Versions (verified from public 26.2 mods / Fabric example repo)
Minecraft 26.2 (unobfuscated, official Mojang names) · Java 25 · Fabric Loader ≥ 0.19.3 (pinned 0.19.5) ·
Fabric API 0.159.0+26.2 · Loom 1.19-SNAPSHOT · Gradle 9.8.2 (wrapper included).
Check <https://fabricmc.net/develop> and bump `gradle.properties` if a newer 26.2 Fabric API exists.
Note: Fabric's example mod already targets 26.4; this project is pinned to 26.2 as requested.

## Build the jar
**A. GitHub (no local setup):** push this folder to a GitHub repo → Actions → *build* → download artifact `instacartsfx-jar`.
**B. Locally:** install JDK 25, then `./gradlew build` → `build/libs/instacartsfx-1.0.0.jar`
(ignore the `-sources.jar`).

## Install
Fabric Loader for 26.2 + Fabric API in `mods/`, drop `instacartsfx-1.0.0.jar` in `mods/`. No server install needed.

## Controls (all rebindable in Options → Controls → InstaCart SFX)
F8 preview sound · F9 toggle on/off · F10 settings. Keys only act in-game with no screen open (F10) / never cancel any input.

## How detection works (and its limits)
A vanilla client is **never told** "your arrow detonated that cart". So the mod infers it from what the client sees:
1. An arrow entity appears whose **owner is you** (other players' arrows ignored).
2. You right-click a rail item (rail position recorded) **after** that shot.
3. You right-click a TNT minecart onto **that** rail while the arrow is **still in flight**; the cart entity that spawns on that block is linked.
4. The linked cart is *discarded* (not chunk-unloaded) within the detection window (default 3 s) **and** your linked arrow vanishes within 3 ticks and ≤ 6 blocks of it → **HIGH confidence → sound**.
5. Cart vanished but no arrow vanished nearby (e.g. another player's explosion) → **LOW confidence → silent** unless you enable *Play if Unsure*.

Not tracked/limits: it is inference, not server confirmation; a coincidental explosion that kills your linked cart while your arrow also vanishes nearby could false-positive; very high ping (>1 s) or server-side plugins that delay/replace entity packets can cause misses; the cart must be one you placed by right-clicking a rail (dispensers/other methods are ignored). In vanilla, a TNT minecart only explodes from an arrow that is on fire, so use a flaming arrow (debug chat shows "flaming arrow"). Enable **Debug Chat** to see each step on your server and tune the window.

Critical sound = cart placed ≤ 8 ticks (0.4 s) before detonation. Combo = another success within 6 s (pitch rises up to +20%).

## Multiplayer safety
No packets sent, no registry entries added, no input/movement/combat/placement automation; events are only observed (`UseBlockCallback` returns PASS) and audio is local.

## Performance
Idle cost is a few null checks per tick; only your own arrows (≤ 8 attempts) are polled; all state expires after the window and is cleared on join/leave.

## Likely first-compile fixes (APIs I could not verify offline)
- `KeyMappingHelper` / `KeyMapping.Category.register` (key API naming moved between 1.21.9 and 26.x)
- `Identifier` / `Identifier.fromNamespaceAndPath` (renamed from ResourceLocation)
- `Projectile` package path, `Entity.getRemovalReason()`, `AbstractSliderButton` / `StringWidget` constructors
- `UseBlockCallback` lambda return type (`InteractionResult`)
Compare against Fabric's example mod: <https://github.com/FabricMC/fabric-example-mod>.

## Not yet tested in a real game
Real-world timing on Lifesteal.net / Minemen Club, audible quality (judge by ear: `src/main/resources/assets/instacartsfx/sounds`), GUI layout at all GUI scales, join/leave on live servers. Please run the checklist below.

## Manual test checklist
1 normal insta cart · 2 arrow only · 3 cart only · 4 arrow misses · 5 another player nearby · 6 other TNT-cart blasts · 7 rapid repeats/combo · 8 disable (F9) · 9 volume slider · 10 reconnect between servers.

## Regenerate sounds
`python3 tools/generate_sounds.py` (needs numpy, scipy, ffmpeg with libvorbis).
