# 1.1.6 - Store Packaging & Dependency Alignment
* **Dual-Flavor Store Build Pipeline**:
  * Updated internalized dependency `Vapok.Valheim.Common` to `3.1032.2`.
  * Added MSBuild `StoreTarget=Hexium` configuration so Thunderstore `Release` builds link the clean public NuGet package while Hexium, Nexus Mods, and GitHub Releases link the guarded `Hexium` build.

# 1.1.5 - Valheim 1.0.32 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1032.1.
  * Updated `JotunnLib` to 2.30.3 and aligned game assembly references to Valheim 1.0.32.

# 1.1.4 - Valheim 1.0.30 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1030.1.
  * Aligned game assembly references to Valheim 1.0.30.

# 1.1.3 - Valheim 1.0.21 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Inherited `VapokModBase` to declare `[BepInIncompatibility("IAmOnTheInternetAndItIsScary.NoPopUpsInMyValheim")]`.
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1021.2.
  * Aligned game assembly references to Valheim 1.0.21 and BepInEx 5.4.2360.

# 1.1.2 - Bug Fixes & Co-op Drop Protection
* **New Character Counter Cleansing (`FejdStartupNewCharacterDonePatch`)**:
  * Added Harmony prefix on `FejdStartup.OnNewCharacterDone` calling `StorageManager.Clear()` to wipe `CharacterDrop.s_pseudoCounter` before `PlayerProfile.SavePlayerData(Player)` serializes the new profile, preventing carry-over of previewed character counters.
* **Drop Evaluation State Snapshot Ordering (`CharacterDropPatch.Prefix`)**:
  * Relocated snapshotting of `initialCounters` in `CharacterDropPatch.Prefix` to occur after missing base counters are initialized in `CharacterDrop.s_pseudoCounter`. Prevents `initialBaseCount` from defaulting to 0 in postfix and triggering premature pity on first-time 1★ and 2★ kills.
* **Co-op Counter Preservation Guard (`CharacterDropPatch.Postfix`)**:
  * Updated ally attacker check to `!isLocalPlayer && !isPlayerPet && isOtherPlayer && !didDrop`, ensuring that successful pity drops reset the unified threshold normally while still preserving the local player's counter when an ally kill does not yield a drop.

# 1.1.1 - Dependency Updates & Valheim 1.0.20 Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1020.1.
  * Aligned game assembly references to Valheim 1.0.20.

# 1.1.0 - Unified Star Pity & Game Compatibility
* **Valheim 1.0.20 Assembly Migration**:
  * Migrated from `CharacterDrop.s_pseudoCounter` type `Dictionary<string, Tuple<float, int>>` to `Dictionary<int, int>` introduced in Valheim 1.0.20.
  * Updated `DropEvaluationState` and `StorageManager` to handle integer hash keys while maintaining backwards-compatible deserialization for legacy `prefab:chance:counter` strings in `Player.m_customData`.
* **Unified Star-Level Pity Architecture**:
  * Vanilla 1.0.20 hashes `s_pseudoCounter` as `hash(prefabName) + (chance * 1000)`. Because star levels multiply drop chance, 0-star and 1-star enemies create disconnected keys, while 2-star enemies exceed the 30% cutoff and are disqualified from pseudo-drops.
  * In `CharacterDropPatch.Prefix`, the mod maps base countdown progress into vanilla's expected `starHash` for 1-star mobs.
  * In `CharacterDropPatch.Postfix`, temporary star hashes are stripped to avoid save file pollution. Base progress is updated with star-weighted decrements (1-star = 2x weight, 2-star = 4x weight).
  * 2-star enemies that fail standard RNG advance base pity and trigger guaranteed drops when the threshold is reached.
  * Any drop from any star tier resets the unified base counter, preventing unintended back-to-back pity drops.
* **Character Preview Static Leak Prevention**:
  * In `PlayerLoadPatch.Prefix`, `CharacterDrop.s_pseudoCounter.Clear()` is invoked when loading outside active gameplay or during `FejdStartup` character preview to prevent static collection merging across characters.
  * Synchronized `FejdStartupAwakePatch` on `FejdStartup.Awake` to ensure clean dictionary state on return to main menu.
* **Co-op Attacker Attribution**:
  * In `CharacterDropPatch.Postfix`, restored host's bad luck counter if the kill was delivered by an ally or the environment, preventing local player pity consumption during co-op sessions.

# 1.0.3 - Dependency Updates & Stability
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1017.1.
  * Aligned game assembly references to Valheim 1.0.17.

# 1.0.2 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

# 1.0.1 - Compatibility & Patch Sequencing
* **Harmony Patch Ordering Alignment (`FejdStartupPatches`)**:
  * Updated `FejdStartupAwakePatch` on `FejdStartup.Awake` to order `[HarmonyAfter]` `vapok.common.LocalizationManager` and `[HarmonyBefore]` `vapok.common.ItemManager` alongside legacy `org.bepinex.helpers.*` identifiers.

# 1.0.0 - Initial Release
* **Architecture & Persistence**:
  * Serializes `CharacterDrop.s_pseudoCounter` into `Player.m_customData` scoped by `ZNet.instance.GetWorldUID()`.
  * Harmony prefix on `Player.Save` serializes active countdowns to `.fch` binary storage.
  * Harmony postfix on `Player.Load` and `Player.OnSpawned` restores world-specific counters.
  * Harmony postfix on `Player.OnDestroy` clears in-memory counters to prevent cross-character contamination.
  * Real-time cache synchronization on `CharacterDrop.GenerateDropList` postfix updates memory state on creature death.
* **Multiplayer Safety**:
  * Client-side only execution model; dedicated server compatible with no server install required.
  * Non-destructive patches with zero return value modification on `GenerateDropList`.
* **Dependencies & Tooling**:
  * Compiled against Valheim 1.0.16 publicized assemblies and Unity 6 (`6000.0.75f1`).
  * Merged with `Vapok.Valheim.Common` 3.23.1016 via `ILRepack`.
  * Referenced `JotunnLib` 2.30.2.
