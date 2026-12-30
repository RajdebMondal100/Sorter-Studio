# Sorter Studio

**A glass-styled Windows app that turns messy downloads into a clean, organized library.**

Sorter Studio sorts your files, anime, web series and movies into neat folders. It reads messy filenames, works out the real title, and shows you a preview before you sort or rename.

## Features

### File Sorter
- Sorts into Application, Archives, Documents, Executables, Audios, Images, Videos and Files
- Drag and drop, plus a watch mode that sorts new files automatically
- Finds misplaced and duplicate files
- Storage chart showing what takes up space

### Anime, Web Series and Movie Sorters
- One folder per title, with all seasons of a show together
- Fixes misspelled folder names (and turns Japanese anime names into English)
- Finds missing episodes and saves a report (anime and web series)
- Lists every title across several drives
- Finds duplicates
- Health check for broken or unfinished videos

### Smart name detection
Website names, quality tags and disguised spellings are cleaned up automatically:

| Filename | Folder |
|---|---|
| `Int3r5t3ll2r 2014 720p.mkv` | `Interstellar (2014)` |
| `Peaky Blinders-S2E5-720P.mp4` | `Peaky Blinders` |
| `Shingeki_no_Kyojin_05.mp4` | `Attack on Titan` |

### Look and feel
- Liquid glass interface with six themes, each in dark and light
- Animated buttons, gliding tabs and a moon-to-sun theme switch
- Dashboard with drive space, weekly activity and recent actions

### Safety
- Sorting and renaming can be undone, with a full history
- Files with the same name are never overwritten
- Deleting duplicates or damaged files asks first and uses the Windows Recycle Bin

## Getting started

1. Download `SorterStudio-1.5.3.exe` from **Releases**.
2. Run it. No installer is needed, and the title lists are built in, so it works offline.
3. Choose a sorter, select a folder and preview the changes.

Requires Windows 10 or later. The app is unsigned, so Windows SmartScreen may show a warning.

**Tip:** try it on copies of a few files first. Name matching can be wrong, so check the preview. Watch mode moves new files without one.

## Built with
C#, Windows Forms and GDI+ on .NET Framework.

## Data credits
- [anime-offline-database](https://github.com/manami-project/anime-offline-database) (ODbL)
- [anime-dataset](https://github.com/meesvandongen/anime-dataset)
- [imdb-dataset](https://github.com/quantavil/imdb-dataset) and [imdb-episode-dataset](https://github.com/ya0903/imdb-episode-dataset) (IMDb-derived data)
- [wikipedia-movie-data](https://github.com/prust/wikipedia-movie-data)
- [TIMDB](https://github.com/pncnmnp/TIMDB)

## Author
**Rajdeb Mondal**
