# Breaking Bad Pets for Codex

Ten unofficial, animated desktop pets from **Breaking Bad** and **Better Call Saul**. Five are the original pixel-art pets, and five are new vinyl-style pets. Each has nine animation states. The extended atlases also include 16 look directions.

## Which ZIP should I download?

**For most people: download the [five original pixel-art pets](breaking-bad-pixel-pets-codex.zip?raw=true), the [five vinyl-style pets](breaking-bad-vinyl-pets-codex.zip?raw=true), or pick an individual pet from the [animation previews](#animation-previews).** The two collections can be installed together. Extended ZIPs are alternatives, and GIFs are previews only.

| File | What's inside | When to use it |
| --- | --- | --- |
| [`breaking-bad-pixel-pets-codex.zip`](breaking-bad-pixel-pets-codex.zip?raw=true) | The five original pixel-art pets in the standard Codex format, with nine animation states each. | Install the original pixel-art collection. |
| [`breaking-bad-vinyl-pets-codex.zip`](breaking-bad-vinyl-pets-codex.zip?raw=true) | All five vinyl-style pets in the standard Codex format. | Install the new collection. |
| Individual character ZIPs | One standard Codex pet. Each ZIP is linked below that character's preview and lives in the same repository folder as the GIF. | Install just the character you want. |
| [`breaking-bad-pixel-pets-extended.zip`](breaking-bad-pixel-pets-extended.zip?raw=true) | Alternate versions of the original five pixel-art pets with v2 sprite sheets: the nine animation states plus 16 look directions. | Only for a client that supports the extended v2 format, or if you want the original art assets. This is an alternative, not an add-on. Use one version per character. |
| Vinyl-style character `-extended.zip` files | One vinyl-style pet in the extended v2 format, with 16 look directions. | Use instead of the standard ZIP only with clients that support v2. |
| Vinyl-style character `-sources.zip` files | Original PNG artwork, sprite sheet, and individual animation frames. | Inspect or edit the artwork; not needed to install a pet. |
| [`breaking-bad-pixel-pets-gifs-en.zip`](breaking-bad-pixel-pets-gifs-en.zip?raw=true) | 60 English-labeled preview GIFs for the original pixel-art pets: 12 per character (one overview, nine state loops, one look-direction preview, and one idle-to-jump transition). | Watch or share the animations. None of these GIFs are installable pets. |

### What the files do

- `pet.json` tells the app the pet's ID, display name, description, and which sprite sheet to load. The extended version also declares sprite format version 2.
- `spritesheet.webp` is the transparent image containing the animation frames. The standard sheet is 1536 × 1872 pixels; the extended sheet is 1536 × 2288. Keep it next to `pet.json`.
- `*-all-animations*.gif` files are the animated overviews embedded in this README. They are for previewing the characters, not for installation.
- `README.md` is this guide. The GIF archive also has its own short README describing the previews.

## Install in Codex

1. Download either standard Codex pack above or a character ZIP below and extract it. Each pet folder contains `pet.json` and `spritesheet.webp`.
2. Copy the extracted **character folders**, not the ZIP or an extra parent folder, into your Codex home’s `pets` directory. Create `pets` if needed.

   | Platform | Default pets directory |
   | --- | --- |
   | Windows | `%USERPROFILE%\.codex\pets\` |
   | macOS / Linux | `~/.codex/pets/` |

   If you set `CODEX_HOME`, use its `pets` subdirectory instead.
3. Refresh or restart the Codex desktop app, then select the pet in **Settings → Pets** on a build that supports custom pets.

No installer, scripts, or dependencies. The regular ZIPs use the [documented Codex atlas format](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md).

## Animation previews

Each overview shows Idle, Wave, Jump, Run left, Run right, Error, Waiting, Working, and Review. The original pixel-art GIF pack also includes individual loops, look previews, and jump transitions. All overview GIFs use English labels. Hector's movement states are labeled Roll Left and Roll Right.

### Saul Goodman

![Saul Goodman: animation overview](saul-goodman/saul-goodman-all-animations-en.gif)

[Download Saul Goodman (ZIP)](saul-goodman/saul-goodman.zip?raw=true)

### Hector Salamanca

![Hector Salamanca: animation overview](hector-salamanca/hector-salamanca-all-animations.gif)

[Download Hector Salamanca (ZIP)](hector-salamanca/hector-salamanca.zip?raw=true) · [Extended v2](hector-salamanca/hector-salamanca-extended.zip?raw=true) · [Source archive](hector-salamanca/hector-salamanca-sources.zip?raw=true)

### Walter White / Heisenberg

![Walter White / Heisenberg: animation overview](heisenberg/heisenberg-all-animations-en.gif)

[Download Walter White / Heisenberg (ZIP)](heisenberg/heisenberg.zip?raw=true)

### Mike Ehrmantraut

![Mike Ehrmantraut: animation overview](mike-ehrmantraut/mike-ehrmantraut-all-animations.gif)

[Download Mike Ehrmantraut (ZIP)](mike-ehrmantraut/mike-ehrmantraut.zip?raw=true) · [Extended v2](mike-ehrmantraut/mike-ehrmantraut-extended.zip?raw=true) · [Source archive](mike-ehrmantraut/mike-ehrmantraut-sources.zip?raw=true)

### Jesse Pinkman

![Jesse Pinkman: animation overview](jesse-pinkman/jesse-pinkman-all-animations-en.gif)

[Download Jesse Pinkman (ZIP)](jesse-pinkman/jesse-pinkman.zip?raw=true)

### Gustavo Fring

![Gustavo Fring: animation overview](gustavo-fring/gustavo-fring-all-animations.gif)

[Download Gustavo Fring (ZIP)](gustavo-fring/gustavo-fring.zip?raw=true) · [Extended v2](gustavo-fring/gustavo-fring-extended.zip?raw=true) · [Source archive](gustavo-fring/gustavo-fring-sources.zip?raw=true)

### Hank Schrader

![Hank Schrader: animation overview](hank-schrader/hank-schrader-all-animations-en.gif)

[Download Hank Schrader (ZIP)](hank-schrader/hank-schrader.zip?raw=true)

### Tuco Salamanca

![Tuco Salamanca: animation overview](tuco-salamanca/tuco-salamanca-all-animations.gif)

[Download Tuco Salamanca (ZIP)](tuco-salamanca/tuco-salamanca.zip?raw=true) · [Extended v2](tuco-salamanca/tuco-salamanca-extended.zip?raw=true) · [Source archive](tuco-salamanca/tuco-salamanca-sources.zip?raw=true)

### Skyler White

![Skyler White: animation overview](skyler-white/skyler-white-all-animations-en.gif)

[Download Skyler White (ZIP)](skyler-white/skyler-white.zip?raw=true)

### Jane Margolis

![Jane Margolis: animation overview](jane-margolis/jane-margolis-all-animations.gif)

[Download Jane Margolis (ZIP)](jane-margolis/jane-margolis.zip?raw=true) · [Extended v2](jane-margolis/jane-margolis-extended.zip?raw=true) · [Source archive](jane-margolis/jane-margolis-sources.zip?raw=true)

## Credits

- **Dergling**: Concept and art direction for the five original pixel-art pets.
- **MatveiSergin**: Concept and art direction for the five vinyl-style pets.

Neither collection uses screenshots from the series. Character names and likenesses belong to their respective rights holders. This project is not affiliated with OpenAI or the creators of either series.
