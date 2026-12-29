<div align="center">

[中文](README.md) ・ [日本語](README.ja.md) ・ English

<img src="images/en/banner.jpg" alt="MangaTL: from raw to ready">

**Translate, clean and typeset Japanese manga in one Windows app**

[Introduction (in Chinese)](https://www.manga-re.com/apps/mangatl) ・ [User guide](docs/guide.en.md) ・ [Questions and ideas](https://github.com/zzhuxiaojun-glitch/MangaTL-assets/issues)

</div>

> [!NOTE]
> **The new version is not available for download yet.** Version 4.14.1 is built and going through final checks. It will appear under [Releases](https://github.com/zzhuxiaojun-glitch/MangaTL-assets/releases).

MangaTL translates Japanese manga into English and Chinese. The interface is available in English, Japanese and Chinese.

## What it does

<img src="images/en/before.jpg" alt="One panel in three stages: Japanese original, text removed, English version">

## One chapter in six steps

<img src="images/en/steps.jpg" alt="Import, recognize, translate, erase, typeset, review and export">

You can stop and make changes at any step. The [user guide](docs/guide.en.md) covers each one with screenshots.

## Screens

**Review**: check the image on the left and edit the text on the right. The draft comes in both Chinese and English.

<img src="images/en/review.jpg" alt="Review page with the manga on the left and line-by-line text on the right">

**Compare**: the original and the finished page side by side, zooming and moving together. Mark leftovers and missed lines as you see them, then tick them off.

<img src="images/en/compare.jpg" alt="Compare view with an issue being marked on a bubble">

**Typesetting editor**: click a bubble to change its font, size, outline and angle.

<img src="images/en/editor.jpg" alt="Typesetting editor with the style panel open for a bubble">

## Features

| | |
|---|---|
| **Clean erasing** | Erases along the shape of the letters and keeps bubble outlines, screentone and characters where it can. Touch up the rest with a brush |
| **Automatic text fitting** | Sizes and wraps text to fit each bubble. Chinese gets vertical text and ready-made styles for dialogue, shouts and thoughts |
| **Consistent names** | A glossary for names and moves, and character profiles for speech habits, shared across the whole series |
| **Works with AI assistants** | Once you allow it in settings, an AI coding assistant on your computer can read pages, write translations back and typeset again |
| **Easy to hand off** | Export a chapter as a hand-off pack; the other person imports it and carries on |

You can also change the look. The default is Book Nest · Day.

<img src="images/en/themes.jpg" alt="The review page in six themes">

## Before you install

| Item | Requirement |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Graphics card | Not required |
| Internet | The first run downloads a text recognition model (about 450 MB). If Hugging Face cannot be reached, the app switches to another source |
| Cost | The app is free. Machine drafts need your own translation API key, billed by that service. Everything else works without a key |

**Privacy**: there is no account. Recognition, erasing and typesetting run on your computer, and your manga, translations and keys are stored there. Content leaves your computer in two cases only: machine drafts send the recognized text to the translation service you choose, and an AI assistant can see the pages you ask it to work on.

## FAQ

<details>
<summary><b>Can I read the machine draft as it is?</b></summary>

You will get the gist. It often gets wrong who is speaking, whether a line is ironic, and how to handle wordplay, so review it if you want a good read.
</details>

<details>
<summary><b>Why does Windows say “Unknown publisher”?</b></summary>

The installer has no code signature. Only download it from the Releases page of this repository, and skip the installation if you are not comfortable with that.
</details>

<details>
<summary><b>Why is the first run slow, or why does it fail?</b></summary>

The first run downloads a text recognition model of about 450 MB. The home page shows the progress. If it fails, click “Retry” and it continues where it stopped.
</details>

<details>
<summary><b>How do I read the result on my phone?</b></summary>

Export an EPUB and open it in [LightReader](https://github.com/zzhuxiaojun-glitch/LightReader-Android), an Android reader by the same author.
</details>

## About this repository

- It holds the introduction, guides, installers and files the app downloads. The source code of MangaTL itself is not here.
- `assets-v1` under Releases is for the app. You do not need to download it yourself.
- MangaTL does not provide any manga. Only work on titles you have the right to use, and check permissions before you publish a translation.
- The characters and the sample manga shown here are original to MangaTL.

**Open source used**: text detection comes from [comic-text-detector](https://github.com/dmMaze/comic-text-detector) (GPL-3.0). It ships as a separate program with its source code in `source.zip` in the same folder. Japanese text recognition uses [manga-ocr](https://github.com/kha-white/manga-ocr) (Apache-2.0). Thanks to the authors of these projects.
