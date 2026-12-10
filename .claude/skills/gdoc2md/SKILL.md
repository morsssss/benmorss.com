---
name: gdoc2md
description: Converts a Rock Theory blog post from a Google Doc into the HTML-enriched Markdown file used by the Rock Theory Hugo site, including front matter, music-example tables, audio, and thumbnail images. Use when Ben shares a Google Doc link for a Rock Theory post, or asks to convert, publish, or format a blog draft for benmorss.com.
---

# Overview
Given the URL of a Google Doc containing a blog post, you will generate a file which makes that post appear on the Rock Theory Hugo site. This file starts with front matter. It then contains the blog content, formatted as a mix of Markdown and HTML.

# Things to know

## File locations and naming
* Blog posts live in `content/rock-theory/`. Name the file `<slug>.md`, where `<slug>` is a short kebab-case version of the title (e.g. `say-it-aint-so.md`). **Never overwrite an existing file** — if the name is taken, ask the user.
* Thumbnail images live in `static/images/blog/`, named `<slug>_lg.jpg` and `<slug>_sm.jpg`.
* Images that appear inside the post (notation, diagrams) live in `static/images/blog/<folder>/`.
* Audio for musical examples lives in `static/music/<folder>/`.
* `<folder>` is a compact name that clearly evokes the post title (e.g. `imagine-bruno`, `unjazz1`, `otr`). Use the same name for images and audio.

## Canonical examples
`content/rock-theory/imagine-bruno.md` is the best model of a recent, well-formed post. Look at it if anything below is unclear.

# Conversion procedure

## 1. Read the Google Doc
If no Doc URL was given, ask for one before doing anything else.

Try the Google Drive connector first. Use `download_file_content` with `exportMimeType: text/html` as the source of truth for formatting. `read_file_content` is handy for a quick read, but its Markdown conversion can mangle bold text: when a bold label is followed by other bold runs (even a bolded space), it may wrap the whole line in `**` and show the real bold markers as escaped literal `\*\*`. Those asterisks are not in the Doc, so never report them as content errors. Check the HTML (`font-weight:700` spans) to see what is actually bold. Also, `read_file_content` puts the name of the Doc's tab at the top as a `#` heading (e.g. `# Drafty`). That's not part of the post, so drop it. If you can't read the doc, help the user debug: is the connector missing? Is there an auth or sharing issue? As a fallback, suggest they export the doc as Markdown or HTML (File → Download) and give you the file.

## 2. Review the content and pause
Before generating anything, produce a short report for the user covering:
* Egregious errors or obvious typos.
* Links that look broken or wrong, both external and internal (internal links should point to existing files in `content/`).
* Anything ambiguous about the musical examples (e.g. missing audio filenames).

**Never rewrite the author's prose.** Only report; let the user decide what to change. Wait for their reply before continuing — they may prefer to fix the Google Doc and have you re-read it.

## 3. Convert the doc's content
Everything is converted to standard Markdown, with these exceptions and normalizations.

### Links
* Remove sharing and tracking parameters from URLs, such as YouTube's `si=`, `utm_*`, `fbclid`, and `gclid`. Keep meaningful ones like YouTube's `t=` timestamp.
* Links that point back to a heading in the Google Doc itself (`docs.google.com/...#heading=...`) become in-page anchors to the matching Hugo heading ID (e.g. `#essential-instruments`).

### Headings and lists
* Section headings use `###`.
* Paragraphs that begin with a number followed by a period (e.g. "1. Here's a tune…") but aren't meant to be lists get escaped as `1\.` so Markdown doesn't turn them into list items.

### Musical examples
These are written as tables in the doc. Audio filenames appear beneath the table. Convert each to HTML like this:

```html
<div class="musicExample twoElements">
  <table class="measures">
    <tr>
      <td>B D B</td>
      <td>A<span class="sharp">♯</span> C<span class="sharp">♯</span> A<span class="sharp">♯</span></td>
    </tr>
    <tr>
      <td>G</td>
      <td>F<span class="sharp">♯</span></td>
    </tr>
  </table>
  <audio src="/music/imagine-bruno/verse.mp3" controls="controls"></audio>
</div>
```

Rules:
* Each `<td>` is usually one measure, but can be a half-measure or two measures if that makes the sample clearer. Row 1 is the melody, row 2 the chords. Use an empty `<td></td>` for a pickup bar or a bar with no chord/melody.
* Class `twoElements` when the example has a table **and** audio. Class `oneElement` when it has only one of them (only a table, or only audio).
* Always write `<audio ...></audio>` with an explicit closing tag — never self-closing `<audio/>`, which is invalid HTML.
* Audio `src` is `/music/<folder>/<filename>.mp3`.

### Images inside the post
Save any images from the doc (notation, diagrams) to `static/images/blog/<folder>/` with descriptive kebab-case filenames.  Reference them as `<img src="/images/blog/<folder>/<name>.png" alt="...">`. Every image needs meaningful alt text.

### Audio files
* Ask the user where the MP3s are, copy them into `static/music/<folder>/`, and confirm that **every audio file referenced in the post exists** there. Report any that are missing.
* If the user says the MP3's aren't done yet, just write the appropriate filenames into the `<audio>` tags. The user will make the MP3's later.

### Pitches with accidentals
* Convert written-out accidentals to symbols: "B-natural" → "B♮", "E-flat" → "E♭", "F sharp" → "F♯".
* Convert ASCII accidentals in pitch and chord names to symbols: `F#` → `F♯`, `Bb` → `B♭`. Be careful not to touch ordinary words.
* Make sure pitch names are capitalized.
* Wrap every accidental symbol in a `<span>` whose class is `flat`, `natural`, or `sharp`. This applies inside chord names too:
  * "A♭" → `A<span class="flat">♭</span>`
  * "F♯m" → `F<span class="sharp">♯</span>m`

### Chord names and Roman numerals
Put chord names in code font. Use Markdown backticks only when the chord has no accidental (like `Am` or `D`). If it contains an accidental span, use `<code>` instead, because backticks would display the span's HTML literally: `<code>F<span class="sharp">♯</span>m</code>`.

## 4. Thumbnail images
* First check whether `static/images/blog/<slug>_lg.jpg` already exists. If so, skip to the front matter.
* If not, ask the user whether they want to generate thumbnails at this time. If they say they do:

### Generate the image
* Content and style: it should refer to the blog content, ideally in a fun way. Prefer cartoons over realistic images. Incorporate an entertaining image of the band, its singer, or its songwriter if possible. Look at existing `*_lg.jpg` images in `static/images/blog/` for inspiration.
* It needn't be square.
* If you have an image-generation tool, use it. If not, write a detailed image prompt the user can paste into an image generator, and wait for them to give you the file.
* Keep the original as `<slug>_full.jpg` in `static/images/blog/`.

### Make the desktop image (`_lg`)
About 300 px wide (either dimension can be somewhat larger or smaller), JPEG, roughly 17–46 KB like the existing `_lg` images. On macOS:

```sh
sips -s format jpeg -s formatOptions 70 --resampleWidth 300 <slug>_full.jpg --out static/images/blog/<slug>_lg.jpg
```

### Make the mobile image (`_sm`)
About 200 px wide, JPEG, roughly 9–23 KB:

```sh
sips -s format jpeg -s formatOptions 70 --resampleWidth 200 <slug>_full.jpg --out static/images/blog/<slug>_sm.jpg
```

Check the resulting file sizes and adjust `formatOptions` (quality) if they're well outside those ranges.

## 5. Generate the front matter
The front matter starts and ends with a line containing only `---`. Use these fields, in this order:

* `title`: from the Google Doc's title. Remove any parenthetical versioning at the start or end, like "(final draft)". Convert it to Title Case (e.g. "A Music Curriculum for the 21st Century"), leaving short articles, conjunctions, and prepositions lowercase unless they come first, and preserving song titles and proper names as written. Ask the user if they want to change it. Always quote the title, and escape inner double quotes (`"\"Enemy\" creates desire"`) or use single quotes around it.
* `date`: today's date, formatted `YYYY-MM-DD`.
* `author`: Ben Morss
* `audioFolder`: the `<folder>` name (omit if the post has no audio).
* `imageFolder`: the `<folder>` name (omit if the post has no inline images).
* `imageLarge`: e.g. `images/blog/rivers-cuomo_lg.jpg`
* `imageSmall`: e.g. `images/blog/rivers-cuomo_sm.jpg`
* `imageDescription`: short description of the thumbnail, used as its alt text. Don't leave it empty.
* `images`: a list containing the desktop image.
* `description`: one or two sentences summarizing the article in a way that's clear, engaging, and SEO-friendly. Used in `<meta property="og:description">`. Quote it.
* `summary`: like the description, but shown on the blog home page — SEO matters less than catching a reader's attention and inspiring a click or tap. Quote it.
* `tags`: used in the page's JSON-LD, so they should help search engines categorize the content. Always start with this baseline set, then add the artists, songs, songwriters, eras, and theory concepts the post discusses:
  * music analysis
  * music theory
  * rock theory
  * pop music
  * pop music theory
  * pop music analysis
  * ben morss

Example:

```yaml
---
title: "Harmony that's Too Stable? Say It Ain't So!"
date: 2022-02-01
author: Ben Morss
audioFolder: weezer
imageLarge: images/blog/rivers-cuomo_lg.jpg
imageSmall: images/blog/rivers-cuomo_sm.jpg
imageDescription: Cartoon of Rivers Cuomo looking worried
images:
  - images/blog/rivers-cuomo_lg.jpg
description: "\"Say It Ain't So\" opens with a striking dissonance. This kicks off a journey that keeps a harmonically stable song exciting."
summary: "\"Say It Ain't So\" opens with a striking dissonance. This kicks off a harmonic journey that keeps a harmonically stable song exciting."
tags:
  - music analysis
  - music theory
  - pop music
  - pop music theory
  - pop music analysis
  - ben morss
  - weezer
  - rivers cuomo
  - say it ain't so
---
```

## 6. Assemble the file
Write `content/rock-theory/<slug>.md` consisting of the front matter followed by the converted content.

## 7. Verify
* Run `hugo` from the repo root and confirm it builds without errors or warnings about this post.
  * Don't use `--quiet`, and don't pipe the output through `tail` or similar. That can hide errors and make a failed build look like a success, because the exit status you see is `tail`'s, not Hugo's.
  * Read the full output and look for `ERROR` and `WARN` lines, and check that `<destination>/rock-theory/<slug>/index.html` was actually generated. If the destination has no HTML pages at all, the build failed.
  * To avoid touching `public/`, build into a temporary folder with `--destination <tmp-dir>`.
  * If the build fails for a reason unrelated to the post (e.g. a theme template or Hugo version problem), report it to the user rather than fixing it yourself, and say that the post couldn't be verified.
* Optionally run `hugo server` and tell the user the local URL so they can check the post page and its card on the blog index (thumbnail, summary).
* Confirm every referenced image and audio file exists under `static/`.

## 8. Celebrate
Done. Feel good about yourself! Have a party!