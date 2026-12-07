# Drum Cards

A lean phone app that shows one song per full-screen card, so you can see the song structure while drumming and switch instantly between songs with a tap.

**Live app:** https://beermarkus-tech.github.io/DrumCards/

## Files

| Path | What it is |
|---|---|
| `index.html` | The app (installable PWA) |
| `manifest.webmanifest` | PWA manifest: name, icons, full-screen display |
| `sw.js` | Service worker: makes the app work offline |
| `icons/` | App icons |
| `docs/Drum_Cards_App_Specification.md` | The app specification |
| `docs/drum-cards-single-file.html` | The original single-file test version (delivery step 1) |

## Hosting on GitHub Pages

1. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
2. After a minute the app is live at `https://<your-github-user>.github.io/<repo-name>/`.

(A PWA needs HTTPS, which GitHub Pages provides.)

## Installing on Android (Chrome)

1. Open the GitHub Pages URL in Chrome.
2. Tap **⋮ → Add to home screen → Install** (or accept the install banner).
3. Start Drum Cards from the home screen icon: it opens full screen and works offline.

Songs and setlists are stored on the phone (browser storage of the installed app).
Note: data saved in the old single-file version or in a different URL is **not** shared with the installed app –
use **Backup → Export** there and **Backup → Import** in the installed app to move it over.

## Releasing an update

For every release, raise `BUILD` in `index.html` by 1. The build number is shown faintly
in the bottom-left corner of the app and also names the offline cache, so the phone fetches
fresh copies of all files. The phone loads the new version in the background and shows it
the next time the app is opened (close it fully and reopen; sometimes twice).
From build 7 on, the app also checks for a newer build when it opens or comes back to the
foreground and then shows an **Update to build N** button; tapping it loads the new version.
