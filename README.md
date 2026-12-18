# Breaking Bad Pixel Pets for Codex

Five unofficial, animated pixel-art desktop pets from **Breaking Bad** and **Better Call Saul**. Each has nine animation states. The original extended atlases also include 16 look directions.

## Which ZIP should I download?

**For most people: [download all five Codex pets](breaking-bad-pixel-pets-codex.zip?raw=true), or pick one from the [animation previews](#animation-previews).** You don't need both downloads, and you don't need the extended or GIF packs to install a pet.

| File | What's inside | When to use it |
| --- | --- | --- |
| [`breaking-bad-pixel-pets-codex.zip`](breaking-bad-pixel-pets-codex.zip?raw=true) | All five pets in the standard Codex format, with nine animation states each. | Install the entire collection in one download. These are the same pet files as in the individual ZIPs. |
| Individual character ZIPs | One standard Codex pet. Each ZIP is linked below that character's preview and lives in the same repository folder as the GIF. | Install just the character you want. |
| [`breaking-bad-pixel-pets-extended.zip`](breaking-bad-pixel-pets-extended.zip?raw=true) | Alternate versions of the same five pets with the original v2 sprite sheets: the nine animation states plus 16 look directions. | Only for a client that supports the extended v2 format, or if you want the original art assets. This is an alternative, not an add-on. Use one version per character. |
| [`breaking-bad-pixel-pets-gifs-en.zip`](breaking-bad-pixel-pets-gifs-en.zip?raw=true) | 60 English-labeled preview GIFs: 12 per character (one overview, nine state loops, one look-direction preview, and one idle-to-jump transition). | Watch or share the animations. None of these GIFs are installable pets. |

### What the files do

- `pet.json` tells the app the pet's ID, display name, description, and which sprite sheet to load. The extended version also declares sprite format version 2.
- `spritesheet.webp` is the transparent image containing the animation frames. The standard sheet is 1536 × 1872 pixels; the extended sheet is 1536 × 2288. Keep it next to `pet.json`.
- `*-all-animations-en.gif` is the animated overview embedded in this README. It's for previewing the character, not for installation.
- `README.md` is this guide. The GIF archive also has its own short README describing the previews.

## Install in Codex

1. Download the standard Codex pack above or a character ZIP below and extract it. Each pet folder contains `pet.json` and `spritesheet.webp`.
2. Copy the extracted **character folders**, not the ZIP or an extra parent folder, into your Codex home’s `pets` directory. Create `pets` if needed.

   | Platform | Default pets directory |
   | --- | --- |
   | Windows | `%USERPROFILE%\.codex\pets\` |
   | macOS / Linux | `~/.codex/pets/` |

   If you set `CODEX_HOME`, use its `pets` subdirectory instead.
3. Refresh or restart the Codex desktop app, then select the pet in **Settings → Pets** on a build that supports custom pets.

No installer, scripts, or dependencies. The regular ZIPs use the [documented Codex atlas format](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md).

## Animation previews

Each overview shows Idle, Wave, Jump, Run left, Run right, Error, Waiting, Working, and Review. In the downloadable GIF pack, each character folder also has individual loops, a 16-direction look preview, and an idle-to-jump transition.

### Saul Goodman

![Saul Goodman: animation overview](saul-goodman/saul-goodman-all-animations-en.gif)

[Download Saul Goodman (ZIP)](saul-goodman/saul-goodman.zip?raw=true)

### Walter White / Heisenberg

![Walter White / Heisenberg: animation overview](heisenberg/heisenberg-all-animations-en.gif)

[Download Walter White / Heisenberg (ZIP)](heisenberg/heisenberg.zip?raw=true)

### Jesse Pinkman

![Jesse Pinkman: animation overview](jesse-pinkman/jesse-pinkman-all-animations-en.gif)

[Download Jesse Pinkman (ZIP)](jesse-pinkman/jesse-pinkman.zip?raw=true)

### Hank Schrader

![Hank Schrader: animation overview](hank-schrader/hank-schrader-all-animations-en.gif)

[Download Hank Schrader (ZIP)](hank-schrader/hank-schrader.zip?raw=true)

### Skyler White

![Skyler White: animation overview](skyler-white/skyler-white-all-animations-en.gif)

[Download Skyler White (ZIP)](skyler-white/skyler-white.zip?raw=true)

## Credits

Concept and art direction: **Dergling**. Original pixel-art sprites and animations made for this fan project, not screenshots or sprites taken from the series. Character names and likenesses belong to their respective rights holders. This project is not affiliated with OpenAI or the creators of either series.
