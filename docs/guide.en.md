# MangaTL user guide

[中文](使用指南.md) ・ [日本語](guide.ja.md) ・ English

From a fresh install to your first exported chapter. Screens are from version 4.14.1.

[1 Try the sample](#1-try-the-sample) ・ [2 Import manga](#2-import-manga) ・ [3 Review](#3-review) ・ [4 Erase and typeset](#4-erase-and-typeset) ・ [5 Export](#5-export) ・ [More features](#more-features) ・ [Troubleshooting](#troubleshooting)

<img src="../images/en/steps.jpg" alt="Six steps: import, recognize, translate, erase, typeset, review and export">

## 1 Try the sample

Click “Open sample manga” on the home page. It is already recognized and draft-translated, so you can try reviewing, typesetting and exporting without an API key and without waiting for the model.

## 2 Import manga

1. **With a machine draft**: click “Draft translation API key” on the left and enter a GLM-4-Flash key. You get the key by registering on the Zhipu open platform, a Chinese service. It is currently free; check their site for the latest terms.
2. **Without a machine draft**: skip step 1. The app only recognizes the text, and you write the translation.
3. Upload images, a folder, or a whole chapter as an archive or e-book. Enter the series name so that the glossary and character profiles are used.

| Formats | Notes |
|---|---|
| jpg, png, webp | One image, several images or a whole folder |
| zip, cbz, epub, mobi | Imports the whole chapter |
| cbr | Needs WinRAR or 7-Zip on your computer |

The first time you start the app, it downloads a text recognition model of about 450 MB in the background. The home page shows the progress, and you can try the sample while you wait.

## 3 Review

<img src="../images/en/review.jpg" alt="Review page">

1. Check the image on the left and edit the text on the right. The numbers match.
2. Click “Render page” to see your changes.
3. Set the type of each entry: “On-art text” for signs and place names, “SFX” for sound effects, “Skip (not dialogue)” for false detections.
4. Click “Compare” at the top to see the original and the finished page side by side. Use “Mark issue” to note leftovers and missed lines, and tick them when fixed.

<img src="../images/en/compare.jpg" alt="Compare view">

The page image on the review page is the Chinese version. If you only need English, work with the English text of each entry and check the result in the typesetting editor, under “English”.

**Shortcuts**

| Action | Result |
|---|---|
| Hold `O` | Shows the original; release to go back |
| `Alt` + `D` | Copies the speaker from the entry above |
| Scroll, drag or double-click in Compare | Zooms, moves, or shows the whole page |

## 4 Erase and typeset

Click “Open typesetting editor” on the review page.

<img src="../images/en/editor.jpg" alt="Typesetting editor">

1. **Erase first**: paint over leftovers with the white brush. Use the restore brush to bring back areas that were erased too far.
2. **Then typeset**: click a bubble to change its font, size, color, outline and angle. Drag it to move it.
3. Buttons such as “Dialogue”, “Thought”, “Roar” and “Narration” apply a whole style at once. They are available for the Chinese version only.
4. Use “New box” for narration outside bubbles.
5. To use your own fonts, select a box and click “Add font”. You can pick several files at once, or a zip.

## 5 Export

Back on the review page, click “Export” at the top right and choose images or EPUB, in Chinese or English.

## More features

| To do this | Go to |
|---|---|
| Keep names, moves and catchphrases consistent | Glossary and Characters, under “Series resources” on the left |
| Only erase the text and typeset in another program | “Text removal” on the left |
| Let someone else continue | “Export hand-off pack” at the top right of “History”; they open it with “Import hand-off pack” |
| Restore a deleted job | “Recently deleted” in “History”, for 30 days |
| Enlarge small images, change the draft model, free up storage, connect an AI assistant | The settings behind “Draft translation API key” on the left |

## Troubleshooting

**“The text recognition model could not be downloaded”**

Your images are fine. The app tries three sources in turn (Hugging Face, ModelScope and hf-mirror) and shows this message when all of them fail. Check your network or proxy and click “Retry”. The download resumes where it stopped.

**I changed the text but the image is the same**

The image was made before your change. Click “Render page”, or “Render all” if you edited many pages.

**Anything else**

Open an [issue](https://github.com/zzhuxiaojun-glitch/MangaTL-assets/issues) with your version number, what you were doing and the message you saw. Please do not upload copyrighted manga pages.
