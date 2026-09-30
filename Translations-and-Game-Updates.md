# Translations and Game Updates

## Fan translations

ROM Helper can put fan translations (e.g. `[T-En]` releases) **in the slot of the original game**. The game keeps its canonical DAT name, so front-ends and playlists keep working, but you play the translated version.

### 1. Mark your translation sets

Keep translation DATs in their own folder, e.g. `DAT folder\Translations\`. Right-click that folder → **⚙ Folder settings** → **DAT role: translations**. These DATs become a **pool of variants**: they are scanned and matched like any other DAT, but their games are used to replace games in your other sets.

### 2a. Automatic replacement

Enable **replace (Japan) versions with translations [T-En]** — globally, per folder or per DAT (typically on your 1G1R set). During a fix, every `(Japan)` game that has an available translation from the pool is replaced by it.

### 2b. Manual replacement

Right-click a game in the game list:
- **🌐 Replace with translation…** — pick one of the matching translations from the pool;
- **🌐 Replace file manually…** — choose any file yourself;
- **↩ Undo translation replacement** — restore the original.

### What happens on disk

- The **slot keeps the canonical name** from the DAT. Its form follows the target folder's storage format: `<game>.zip` / `.7z` / `.chd` / `.rvz` for packed formats, the loose ROM for *extracted*, the translation's own form for *keep as is*.
- The **original** (loose ROM, ZIP or 7z) is moved to **`ToSort\translated\<system>`** — never deleted, and no duplicate is left next to the translation.
- If the translation is a ZIP with a different compression method than the target folder uses, it is copied into the slot and repacked, with SHA-1 verification, instead of being linked.
- The choice is remembered in `translations.json`. Rescans do not undo it, and the game is marked **🌐** in the list. Use the **Language** filter above the game list to see translated games.

## Updating a game to a newer version

When you have a newer dump or revision of a game than your DAT describes — for example an updated MSU-1 pack — ROM Helper can **update the game and the DAT entry together**. The file is the source of truth, and the DAT is updated to match it.

1. Right-click the game → **⬆ Update from a newer version…**
2. Choose whether the newer version is **individual files** or a **whole folder** (e.g. an MSU-1 pack).
3. Check the preview and correct the game name if needed.
4. Confirm. ROM Helper then:
   - stages and verifies the new files next to the target before touching anything;
   - moves the **old version to ToSort**;
   - places the **new version** under the canonical name;
   - updates the **game's entry in the DAT** (checksums, file list), keeping a `.bak` copy of the DAT.

If any step fails, the old version stays in place and the error is reported. Nothing is lost.
