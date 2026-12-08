# Drum Cards – App Specification

A lean phone app that shows one song per full-screen card, so Markus can see the song structure while drumming and switch instantly between songs with a tap.

## Goals

- Instant, light one-finger tap on the left or right side of the screen to change songs, no lag.
- Whole song always visible on one screen, no scrolling.
- Impossible to edit by accident while playing.
- First delivered as a single HTML file for testing; later turned into an installable full-screen PWA.

## Display mode (default)

- Tap the left half of the screen for the previous song and the right half for the next song in the active setlist (except the top-left corner and the BPM, see below). The change is instant; swiping does nothing. At the first or last song, a tap past the end does nothing.
- Only two buttons, in the top-left corner: Edit and Dark/Light toggle. They are hidden by default; a tap in the top-left corner shows them for 5 seconds, a second tap there hides them. While they are shown, a tap anywhere along the top of the screen (except on the BPM) hides them at once without changing the song. When shown they are large (64 px), with a solid face and a light drop shadow so they stand out; the rest of the top line stays visible. Because they are hidden they take no space, so the BPM is always right-aligned and the card gets the full screen.
- Everything else on the screen is for the card.
- Title of the next song centred in the bottom line, 19 px, extra bold, mid grey, with an arrow in front (e.g. "→ Highway Song"); empty on the last song; long titles are shortened with "…".
- Song counter (e.g. 3/12) in the bottom-right corner, small but readable (15 px), without the setlist name; the current song number is larger (24 px), bold and in the full text colour (white in dark mode, black in light mode).
- Font size fits each card automatically: as large as possible (up to a maximum), shrinking until every line fits the screen's height and width. No automatic line wrapping. Recalculated when the phone is rotated.
- Tempo flash (tap on the BPM at the top right, with a generous hit area): takes the BPM from the current song's title (the first number after the bar) and flashes a big dot in the middle of the screen on every beat for 4 bars (16 beats), with the beat number 1–4 inside; beat 1 is red. A tap anywhere stops it early (without changing the song). If the title has no BPM, a short note says so.
- Screen stays awake while the app is open.
- Light and dark mode, remembered between sessions.
- Small build number in faint grey in the bottom-left corner.
- When a newer build is online, an "Update to build N" button appears at the bottom; tapping it loads the new version and the button disappears. The check runs when the app opens or returns to the foreground, and every 15 minutes while it is open; offline it is skipped.

## Text format (Markdown style)

- Title line: `# Song title | 120`. The pound sign makes the title large. A title line has exactly one vertical bar; the text after it is right-aligned at normal text size (used for BPM).
- Bold: `**text**`.
- Columns: a vertical bar `|` separates columns in any normal line, with as many bars as needed. Columns are sized to their longest entry across the whole card; the last column takes the remaining width. Lines without bars span the full width.
- Line colour: a colour letter and colon at the start of a line, e.g. `B: Chorus | 8 bars | ride, loud`.
- Word colour: `{R:loud}` colours just that word or phrase.
- Colours: R = red, B = blue, M = magenta, G = green, X = default colour. Plain text is black in light mode and white in dark mode. `X:` gives a line the default colour explicitly, so that every section line starts with a two-character prefix and the text lines up in the editor. Each colour has a darker shade for light mode and a brighter shade for dark mode.
- Divider: a line containing only `---` draws a thin grey horizontal line across the card to separate song sections.
- Rhythm grid: square brackets around a pattern (at least 4 characters, no spaces), e.g. `[X-X-X-X-]`, inside any column, render as a row of equal boxes, one per character; `-` is an empty box. 8 boxes = 1 bar (1 & 2 & 3 & 4 &), with a stronger line every 2 boxes marking the beats. For more bars, stack grids on separate lines or put them side by side (`[X-X-X-X-][X-X-X-X-]`, with or without a space), which keeps a small gap between the bars; a longer pattern (e.g. 16 characters) is drawn as separate sets of 8 boxes with a small gap between them. Grids on different lines line up box for box. A count row can be written as a grid too, e.g. `[1&2&3&4&]`.
- No italic or underline.

## Example card

```
# Highway Song | 128
M: **Verse 1** | 8 bars | hi-hat, {G:quiet}
B: **Chorus** | 8 bars | ride, {R:loud}
R: **Solo** | 16 bars | toms
B: **Chorus** | 8 bars | crash on 1
X: **End** | | stop on 4
```

## Edit mode

- Opened with the Edit button.
- The raw text is shown in the card colours while editing: a line-colour prefix colours the whole line, `{R:...}` colours its part (braces included), `---` is grey. Control characters stay visible; bold is not shown so the monospaced columns stay aligned.
- The top bar and both toolbar rows stay fixed at the top, also while the keyboard is open; only the text scrolls.
- Toolbar buttons: Bold, R, B, M, G, X, Column bar, Divider (―) and Rhythm grid (▦). Column bar inserts ` | ` but reuses a space that is already directly before or after the cursor, so there is never a double space; the cursor ends after the bar and its following space. Divider inserts `---` on its own line (below the cursor's line if it has text) and moves the cursor to the next line. Rhythm grid inserts one bar, `[--------]`, with the cursor on the first box; inside a grid, typing overwrites boxes and backspace empties a box, so the grid keeps its length.
- Second toolbar row with section buttons (e.g. Intro, Verse, Chorus, Bridge). Each button holds a standard text element such as `B: **Chorus** | ` and shows it the way it looks on the card (e.g. a bold blue "Chorus"). Tapping one inserts the raw text: on an empty line it fills that line, otherwise it goes on a new line below the cursor's line. The cursor ends after the text, ready for the bars and notes.
- Bold and colour buttons wrap the selected text, or the word under the cursor if nothing is selected. Colour buttons at the start of an empty line insert the line-colour prefix.
- Preview toggle to see the rendered card without leaving the editor.
- Song delete asks for confirmation.

## Library and setlists (settings area)

- One song library holding every song once.
- Setlists point to songs in the library; editing a song updates it in every setlist.
- Create, rename and delete setlists; choose which setlist is active for display mode.
- Add songs from the library to a setlist, remove them, and reorder them.
- Duplicate a song to make a variant version (e.g. a shorter arrangement for one gig).

## Section buttons and song template (settings area, Buttons tab)

- Add, edit, reorder and delete the section buttons; each shows its raw text and a live preview.
- Default buttons: Intro (`X: **Intro** | `), Verse green (`G: **Verse** | `), Pre-Chorus magenta, Chorus blue (`B: **Chorus** | `), Bridge magenta, Solo red, Outro (`X: **Outro** | `), End (`X: **End** | | `). Default buttons and template saved by older builds without the `X:` prefix are upgraded automatically if unchanged.
- Template for new songs: "New song" starts with this text instead of an empty title line. Default:

```
# New song | 120 BPM
X: **Intro** | 4 bars |
G: **Verse 1** | 8 bars |
B: **Chorus** | 8 bars |
G: **Verse 2** | 8 bars |
B: **Chorus** | 8 bars |
M: **Bridge** | 8 bars |
B: **Chorus** | 8 bars |
X: **End** | |
```

- A button restores the default buttons and template.

## Backup

- Export button saves the whole library, all setlists, the section buttons and the song template as one readable JSON file on the phone.
- Import button restores from that file.
- No cloud sync; Markus moves the file to Google Drive himself if wanted.

## Delivery plan

1. Single HTML file, data stored locally on the phone, tested in Chrome on Android.
2. Once it works: installable PWA with full-screen display and offline support, hosted e.g. on GitHub Pages.

## Offline and updates

- After the first visit the app works fully offline, also after a cold start without network.
- When a newer build is online, "Update to build N" installs the complete new version first and only then switches to it. If the connection drops or the download fails, the current version stays installed and keeps working offline; a short note says the update failed.
