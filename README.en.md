[Русский](README.md) | **English**

# Textor Fatorum

**An app for writers, worldbuilders and tabletop game masters.** Your notes, world map and manuscript live in one place and link to each other.

### [Download for Windows](https://github.com/Hvidahorn/textor-fatorum-releases/releases/latest)

Also on itch.io: [Textor Fatorum page](https://hvidahorn.itch.io/textor-fatorum).

![World map with pins, with a city's card open on the right](images/en/map.png)

## What it does

### A map that knows your notes

Load an image of your map and drag notes onto it. Click a pin to open its note next to the map. Pins can be sorted into layers, and the “GM secrets” layer is left out of the image you export for players.

### Cards for characters, places, factions and events

Fields, hints and tags can be set up to suit your world. Add your own card types, such as an artifact or a spell, and give any card a portrait or a coat of arms.

![Character card with a portrait](images/en/card.png)

### Links between notes

Type `[[` and the app suggests note titles. Below each note, “Mentioned in” shows every note that links to it. Rename a character and the links to them are updated for you. Search covers all your notes.

![List of mentions below a note about a city](images/en/mentions.png)

### Manuscript

Gather chapters into a book, drag them into order and keep an eye on the word and character counts. Export the finished book to Word with a title page and page numbers.

![Manuscript: chapters in order, with a word count for each](images/en/manuscript.png)

## Your writing stays yours

- Notes are plain `.md` files in a folder on your computer. You can open them in Obsidian or any text editor.
- There is no sign-up, and your writing is never sent anywhere. The app only goes online to get updates.
- Changes are saved automatically. Before your first edit, a copy of the note is placed in the `.world/backup` folder.

## Installing

1. Open the [latest release](https://github.com/Hvidahorn/textor-fatorum-releases/releases/latest), download the `.exe` file and run it.
2. Windows may show a blue "Windows protected your PC" screen, because the installer does not have a paid digital signature yet. Click "More info", then "Run anyway".
3. In the app, click “Open folder” and choose a folder with your notes, or an empty one for a new world.

The app tells you about new versions itself: an “Update” button appears at the bottom of the window.

The app is available in English and Russian. To switch, use the button in the bottom right corner.

## Not there yet

The app is still young and runs only on Windows. For now you can't:

- delete or move a note from within the app (you can do it in File Explorer);
- see images inside note text (they do work in cards);
- keep more than one map or more than one book in a folder.

## Feedback

Found a bug, or missing something important? [Tell us here](https://github.com/Hvidahorn/textor-fatorum-releases/issues/new), in English or Russian. You need a GitHub account.

Changes in each version are listed on the [releases page](https://github.com/Hvidahorn/textor-fatorum-releases/releases), in English since version 0.14.0. This repository holds only the installers; the source code is closed.
