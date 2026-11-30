# Rebuild of Naruto – Subtitle Translations

This repository provides **translated subtitles** for the fan edit *Rebuild of Naruto*.

All translations are based on the revised English subtitles by **Maediem**:
👉 [Maediem/Rebuild-of-Naruto-Subtitles](https://github.com/Maediem/Rebuild-of-Naruto-Subtitles/)

Many thanks to Maediem for the improved English subtitles timed to the Rebuild cuts. This project would not be possible without them. Maediem also kindly gave permission to publish an edited version of his English subtitles with Japanese jutsu names (see [`eng/`](eng/)).

> ⚠️ **Disclaimer:** This project is **not affiliated with the *Rebuild of Naruto* fan edit itself** and is not responsible for it. It only provides subtitles for viewers of the Rebuild version.

---

## Available languages

| Language | Folder | File suffix | Episodes | Notes |
|---|---|---|---|---|
| 🇬🇧 English | [`eng/`](eng/) | `.en.srt` | 74 / 74 | Maediem's subtitles with Japanese jutsu names, with the English name in parentheses on first mention in each episode (published with Maediem's permission). Includes *The Last* (S07E01) |
| 🇩🇪 German | [`ger/`](ger/) | `.ger.srt` | 74 / 74 | Jutsu names in Japanese, with a German translation in parentheses on first mention |
| 🇳🇱 Dutch | [`dut/`](dut/) | `.dut.srt` | 74 / 74 | Jutsu names in Japanese, with a Dutch translation in parentheses on first mention in each episode. With help from **Vinstaro** |
| 🇳🇱 Dutch (alternative) | [`dut-alternative/`](dut-alternative/) | `.alt.dut.srt` | 74 / 74 | Same text, but with Dutch jutsu names (*Schaduwkloon-jutsu* instead of *Kage Bunshin no Jutsu*) |
| 🇪🇸 Spanish | [`spa/`](spa/) | `.spa.srt` | 74 / 74 | Spanish from Spain. Jutsu names in Japanese, with a Spanish translation in parentheses on first mention in each episode |
| 🇧🇷 Portuguese (Brazil) | [`por/`](por/) | `.por.srt` | 74 / 74 | Jutsu names in Japanese, with a Portuguese translation in parentheses on first mention in each episode. 24 episodes are based on a first translation by [ThiagoCalisto](https://github.com/ThiagoCalisto) |

Each language folder has its own README in that language.

**Note:** Maediem's repository has no subtitles for *The Last – Naruto the Movie* (S07E01). The [`eng/`](eng/) folder includes English subtitles for it, converted from the English subtitle track of the Rebuild release. The German, Dutch, Spanish and Portuguese translations of this episode are based on that file. The ending song is marked with ♪ in the translations and not translated. S07E01 files are named after the release: `Rebuild of Naruto - S07E01 - The Last [1080p] [BluRay] [x265] [SAMPA]`.

---

## Download

- **One language only:** download the ZIP for your language from the [Releases](https://github.com/dvkkha/Rebuild-of-Naruto-Subtitles-Translations/releases) page.
- **Everything:** *Code → Download ZIP* at the top of this page.

---

## Timing

All translations keep Maediem's **numbering and timestamps** unchanged. This means they match the **Rebuild-specific cuts**, not the original TV episodes.

For readability, lines in the Dutch version are wrapped to at most 42 characters and 2 lines, and lines in the German version to at most 47 characters and 2 lines. The Spanish version keeps Maediem's original line breaks (with a few exceptions where a line would get too long).

---

## Folder structure and file names

Every language folder uses the same season folders and file names as Maediem's English subtitles. Only the language suffix is different:

```
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].en.srt       (English, Maediem)
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].ger.srt      (German)
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].dut.srt      (Dutch)
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].alt.dut.srt  (Dutch, alternative)
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].spa.srt      (Spanish)
Rebuild of Naruto - S01E01 - Academy Days [1080p][4x3][AV1].por.srt      (Portuguese)
```

| Season folder | Episodes |
|---|---|
| `Season 01 - Naruto` | S01E01 – S01E17 |
| `Season 02 - Naruto Gaiden` | S02E01 – S02E05 |
| `Season 03 - Kakashi Gaiden` | S03E01 – S03E03 |
| `Season 04 - Naruto Shippuden` | S04E01 – S04E23 |
| `Season 05 - Naruto Senjou` | S05E01 – S05E19 |
| `Season 06 - Itachi Shiden` | S06E01 |
| `Season 07 - Naruto Hiden` | S07E01 – S07E04 |
| `Season 08 - Naruto Next Generations` | S08E01 – S08E02 |

### Getting your player to load the subtitles

Put the `.srt` file in the same folder as the video file and give it the **same name as the video**, followed by the language suffix (e.g. `.ger.srt`). Most players (VLC, mpv, Plex, Jellyfin, Kodi …) then load it automatically.

If your video files are named differently, **rename the subtitles** to match. Tools like [FileBot](https://www.filebot.net/) can help, or you can rename them by hand.

---

## Reference material

The [`docs/`](docs/) folder contains reference material for translators and for anyone curious about the terminology:

| File | Contents |
|---|---|
| [`Jutsu-List.csv`](docs/Jutsu-List.csv) / [`.xlsx`](docs/Jutsu-List.xlsx) | Nearly 600 jutsu, styles and proper names in **Japanese, English, German, Dutch, Spanish and Portuguese**, with the episode where each first appears |

---

## Adding a new language

New translations are welcome! To keep everything consistent:

1. Base the translation on **Maediem's English subtitles**. Keep the numbering and timestamps unchanged.
2. Create a folder named after the **ISO 639-2 language code** (e.g. `fre`, `ita`, `jpn`) with the same season folders and file names, using the matching suffix (`.fre.srt` …).
3. Add a short `README.md` in your language to the folder.
4. Add a row for your language to the table at the top of this README.
5. Use the [jutsu list](docs/Jutsu-List.csv) as a starting point for jutsu names. A column for your language is welcome too.

Then open a **pull request**, or get in touch via an issue or on Discord.

---

## Credits

- **Maediem** – revised English subtitles that all translations are based on ([Maediem/Rebuild-of-Naruto-Subtitles](https://github.com/Maediem/Rebuild-of-Naruto-Subtitles/))
  Many thanks to Maediem for the source subtitles and for permission to publish an edited English version with Japanese jutsu names (`eng/`).
- **Vinstaro** – help with the Dutch subtitles
- **ThiagoCalisto** – first Portuguese (Brazil) translation of 24 episodes, used as the basis for `por/`

---

## Found a mistake?

Please report typos, wrong jutsu names or timing problems as an **issue**, or fix them directly with a **pull request**. Mention the language, episode and subtitle number, e.g. *dut, S04E12, #835*.

---

## Community

For discussion and news about the Rebuild, join the Discord:
**[Rebuild of Naruto Discord](https://discord.gg/yDfYvsDKjR)**
