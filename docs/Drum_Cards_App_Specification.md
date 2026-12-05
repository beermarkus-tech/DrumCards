# Drum Cards – App Specification

A lean phone app that shows one song per full-screen card, so Markus can see the song structure while drumming and swipe instantly between songs.

## Goals

- Instant, light one-finger swipe left/right between songs, no lag.
- Whole song always visible on one screen, no scrolling.
- Impossible to edit by accident while playing.
- First delivered as a single HTML file for testing; later turned into an installable full-screen PWA.

## Display mode (default)

- Swipe anywhere on the screen to go to the previous or next song in the active setlist.
- Only two small buttons in a top corner: Edit and Dark/Light toggle. No long press needed.
- Everything else on the screen is for the card.
- Small song counter (e.g. 3/12) in a bottom corner.
- Font size fits each card automatically: as large as possible (up to a maximum), shrinking until every line fits the screen's height and width. No automatic line wrapping. Recalculated when the phone is rotated.
- Screen stays awake while the app is open.
- Light and dark mode, remembered between sessions.

## Text format (Markdown style)

- Title line: `# Song title | 120`. The pound sign makes the title large. A title line has exactly one vertical bar; the text after it is right-aligned at normal text size (used for BPM).
- Bold: `**text**`.
- Columns: a vertical bar `|` separates columns in any normal line, with as many bars as needed. Columns are sized to their longest entry across the whole card; the last column takes the remaining width. Lines without bars span the full width.
- Line colour: a colour letter and colon at the start of a line, e.g. `B: Chorus | 8 bars | ride, loud`.
- Word colour: `{R:loud}` colours just that word or phrase.
- Colours: R = red, B = blue, M = magenta, G = green. Plain text is black in light mode and white in dark mode. Each colour has a darker shade for light mode and a brighter shade for dark mode.
- No italic or underline.

## Example card

```
# Highway Song | 128
M: **Verse 1** | 8 bars | hi-hat, {G:quiet}
B: **Chorus** | 8 bars | ride, {R:loud}
R: **Solo** | 16 bars | toms
B: **Chorus** | 8 bars | crash on 1
**End** | | stop on 4
```

## Edit mode

- Opened with the Edit button.
- Toolbar buttons: Bold, R, B, M, G and Column bar.
- Bold and colour buttons wrap the selected text, or the word under the cursor if nothing is selected. Colour buttons at the start of an empty line insert the line-colour prefix.
- Preview toggle to see the rendered card without leaving the editor.
- Song delete asks for confirmation.

## Library and setlists (settings area)

- One song library holding every song once.
- Setlists point to songs in the library; editing a song updates it in every setlist.
- Create, rename and delete setlists; choose which setlist is active for display mode.
- Add songs from the library to a setlist, remove them, and reorder them.
- Duplicate a song to make a variant version (e.g. a shorter arrangement for one gig).

## Backup

- Export button saves the whole library and all setlists as one readable JSON file on the phone.
- Import button restores from that file.
- No cloud sync; Markus moves the file to Google Drive himself if wanted.

## Delivery plan

1. Single HTML file, data stored locally on the phone, tested in Chrome on Android.
2. Once it works: installable PWA with full-screen display and offline support, hosted e.g. on GitHub Pages.
